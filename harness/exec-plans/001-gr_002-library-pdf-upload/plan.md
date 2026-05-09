# Coding Plan: GR-002 Library PDF Upload

**Ticket:** `jira-tickets/todo/gr_002_library_pdf_upload.md`  
**Epic:** Scholastic AI — Foundations  
**Priority:** P0  
**Estimate:** M

## Overview

Implement the `/library` screen where authenticated users can upload PDFs, view their document library, and delete documents. Files are stored in MongoDB GridFS. This implements the `library` bounded context as defined in the harness domain model.

## Key Decisions from Planning Session

1. **Auto-provision strategy:** Eager creation on first `/library` page load (not lazy on upload)
2. **GridFS integration:** Create `platform/infrastructure/mongo/gridfs.ts` helper module
3. **Processing strategy:** Synchronous processing (SHA-256 + page count extraction) in upload endpoint
4. **Duplicate detection:** Buffer entire file, compute SHA-256, check before GridFS write
5. **Error handling:** Proper HTTP status codes (400/413/415/409) with JSON error responses
6. **Tests:** Include integration tests for repository, unit tests for application service, thin controller tests

## Architecture Alignment

- **Domain model:** Follows `harness/knowledge/domain/library/domain-model.md` exactly
  - `Library` aggregate root with `userId` tenant scope
  - `Artifact` internal entity (not a separate aggregate)
  - Value objects: `LibraryName`, `ArtifactTitle`, `ArtifactKind`, `UploadStatus`, `SourceFile`
- **Data model:** Follows `harness/knowledge/domain/library/data-model.md`
  - Two collections: `libraries`, `artifacts`
  - Indexes: `(userId, nameLower)` unique on libraries, `(libraryId, sourceFile.sha256Hash)` unique on artifacts
  - Tenancy: `libraries` carries `userId` directly; `artifacts` derives via `libraryId`
- **Backend architecture:** Onion + ports/adapters per `harness/knowledge/repo-architecture/backend/`
  - Domain entities (pure, no infrastructure)
  - Repository port in domain layer
  - Mongo models + adapter in infrastructure layer
  - Application service orchestrates use cases
  - Controller (driving adapter) calls application service only

## Implementation Phases

### Phase 1: Platform Layer — GridFS Utilities

**Purpose:** Encapsulate GridFS operations so repositories can use them without knowing GridFS internals.

**Files to create:**
- `app/backend.server/platform/infrastructure/mongo/gridfs.ts`

**Interface:**
```typescript
export interface GridFSUploadOptions {
  filename: string;
  contentType: string;
  metadata?: Record<string, unknown>;
}

export class GridFSClient {
  constructor(mongoClient: MongoClient);
  
  async upload(buffer: Buffer, options: GridFSUploadOptions): Promise<string>;
  // Returns: "gridfs://<ObjectId>"
  
  async download(uri: string): Promise<Buffer>;
  // Parses "gridfs://<ObjectId>", streams from GridFS
  
  async delete(uri: string): Promise<void>;
  // Removes file and chunks
}
```

**Implementation notes:**
- Use `mongodb.GridFSBucket` from the existing `MongoClient`
- Parse/generate `gridfs://` URIs (format: `gridfs://<ObjectId>`)
- Handle errors: file not found, invalid URI format
- Stream from GridFS bucket, buffer in memory for return

---

### Phase 2: Domain Layer — Entities and Repository Port

**Files to create:**
- `app/backend.server/domain/library/library.ts`
- `app/backend.server/domain/library/artifact.ts`
- `app/backend.server/domain/library/library.repo.ts`

#### 2.1 Library Entity

```typescript
// domain/library/library.ts
import { z } from 'zod';

export const librarySchema = z.object({
  id: z.string().uuid(),
  userId: z.string().uuid(),
  name: z.string().min(1).transform(s => s.trim()),
  description: z.string().optional(),
  isActive: z.boolean().default(true),
  createdAt: z.date(),
  updatedAt: z.date(),
});

export type Library = z.infer<typeof librarySchema>;
```

**Key points:**
- `userId` for direct tenant scoping (per harness convention)
- `name` is trimmed on parse
- `isActive` for soft delete
- No infrastructure imports

#### 2.2 Artifact Entity

```typescript
// domain/library/artifact.ts
import { z } from 'zod';

export const artifactKindSchema = z.enum(['pdf', 'research', 'article', 'dataset', 'book']);
export type ArtifactKind = z.infer<typeof artifactKindSchema>;

export const uploadStatusSchema = z.enum(['uploading', 'processing', 'ready', 'failed', 'removed']);
export type UploadStatus = z.infer<typeof uploadStatusSchema>;

export const sourceFileSchema = z.object({
  storageUri: z.string().startsWith('gridfs://'),
  byteSize: z.number().int().positive(),
  mimeType: z.string(),
  sha256Hash: z.string().regex(/^[a-f0-9]{64}$/), // lowercase hex
});
export type SourceFile = z.infer<typeof sourceFileSchema>;

export const artifactSchema = z.object({
  id: z.string().uuid(),
  libraryId: z.string().uuid(),
  title: z.string().min(1).transform(s => s.trim()),
  kind: artifactKindSchema.default('pdf'),
  uploadStatus: uploadStatusSchema,
  sourceFile: sourceFileSchema,
  pageCount: z.number().int().min(1).optional(),
  uploadedAt: z.date(),
  processedAt: z.date().optional(),
  createdAt: z.date(),
  updatedAt: z.date(),
});

export type Artifact = z.infer<typeof artifactSchema>;
```

**Key points:**
- `libraryId` for derived tenant scoping (via parent library)
- `sourceFile` is a value object (embedded)
- `pageCount` and `processedAt` are conditional (only when `uploadStatus === 'ready'`)
- SHA-256 hash is lowercase hex (64 chars)

#### 2.3 Repository Port

```typescript
// domain/library/library.repo.ts
import type { Library } from './library';
import type { Artifact, UploadStatus } from './artifact';

export interface LibraryRepo {
  // Library operations
  getById(userId: string, libraryId: string): Promise<Library | null>;
  findByUserId(userId: string): Promise<Library[]>;
  findByUserIdAndName(userId: string, name: string): Promise<Library | null>;
  save(library: Library): Promise<Library>;
  
  // Artifact operations (tenant-scoped via libraryId → userId)
  getArtifactById(userId: string, libraryId: string, artifactId: string): Promise<Artifact | null>;
  listArtifacts(userId: string, libraryId: string): Promise<Artifact[]>;
  findArtifactByHash(userId: string, libraryId: string, sha256Hash: string): Promise<Artifact | null>;
  saveArtifact(artifact: Artifact): Promise<Artifact>;
  updateArtifactStatus(
    userId: string,
    libraryId: string,
    artifactId: string,
    status: UploadStatus,
    updates?: { pageCount?: number; processedAt?: Date }
  ): Promise<void>;
  deleteArtifact(userId: string, libraryId: string, artifactId: string): Promise<void>;
}
```

**Key points:**
- Single port for both Library and Artifact (Artifact is internal entity)
- All methods are tenant-scoped (take `userId`)
- Artifact methods verify library ownership internally
- Domain language method names (not database operations)

---

### Phase 3: Infrastructure Layer — Mongo Models and Repository Adapter

**Files to create:**
- `app/backend.server/infrastructure/repositories/library/library-mongo.model.ts`
- `app/backend.server/infrastructure/repositories/library/artifact-mongo.model.ts`
- `app/backend.server/infrastructure/repositories/library/library-mongo.repo.ts`

#### 3.1 Library Mongo Model

Key features:
- `implements Library` for compile-time sync
- Shadow field `nameLower` for case-insensitive unique index
- Compound unique index: `(userId, nameLower)`
- Collection name: `libraries`

#### 3.2 Artifact Mongo Model

Key features:
- `implements Artifact` for compile-time sync
- Embedded `SourceFileMongoModel` for `sourceFile` value object
- Indexes:
  - `id` unique
  - `libraryId` non-unique
  - `(libraryId, sourceFile.sha256Hash)` compound unique (deduplication)
  - `(libraryId, uploadStatus, kind)` compound non-unique (listing queries)
- Collection name: `artifacts`

#### 3.3 Repository Adapter

Key features:
- Extends `Repository<TDocument, TEntity>` from platform
- Implements `LibraryRepo` port
- Manages both `LibraryModel` and `ArtifactModel` internally
- Private `_verifyLibraryOwnership(userId, libraryId)` method enforces tenancy on artifact operations
- Integrates `GridFSClient` for file operations
- `deleteArtifact` removes from GridFS and soft-deletes (sets `uploadStatus: 'removed'`)

**Note on maintainability:** This repo manages both Library and Artifact operations (justified by the aggregate boundary). If artifact operations grow beyond ~10 methods, consider extracting a private `ArtifactRepoHelper` class to keep the main repo focused on library operations.

**Tenancy enforcement pattern:**
```typescript
private async _verifyLibraryOwnership(userId: string, libraryId: string): Promise<void> {
  const library = await this.getById(userId, libraryId);
  if (!library) {
    throw new Error(`Library ${libraryId} not found for user ${userId}`);
  }
}
```

All artifact methods call this first to ensure the requesting user owns the parent library.

---

### Phase 4: Application Layer — DTOs and Service

**Files to create:**
- `app/backend.server/application/library/library.dto.ts`
- `app/backend.server/application/library/library.service.ts`
- `app/backend.server/application/library/pdf-parser.gateway.ts`
- `app/backend.server/application/library/config.ts`

#### 4.1 DTOs

```typescript
// application/library/library.dto.ts

export interface LibraryDto {
  id: string;
  name: string;
  description?: string;
  createdAt: string; // ISO 8601
}

export interface ArtifactDto {
  id: string;
  libraryId: string;
  title: string;
  kind: string;
  uploadStatus: string;
  byteSize: number;
  pageCount?: number;
  uploadedAt: string; // ISO 8601
  processedAt?: string; // ISO 8601
}

export interface UploadArtifactRequest {
  file: Buffer;
  filename: string;
  mimeType: string;
  byteSize: number;
}
```

Plus mapper functions: `toLibraryDto(library)`, `toArtifactDto(artifact)`

#### 4.1b PDF Parser Gateway Port

```typescript
// application/library/pdf-parser.gateway.ts

export interface PdfParserGateway {
  extractPageCount(buffer: Buffer): Promise<number>;
}
```

This port improves testability by allowing easy mocking without real PDFs. The adapter implementation lives in Phase 5b.

#### 4.2 Config

```typescript
// application/library/config.ts

export interface LibraryConfig {
  maxUploadBytes: number;    // default: 25 * 1024 * 1024 (25 MB)
  minUploadBytes: number;    // default: 10 * 1024 (10 KB)
  defaultLibraryName: string; // default: "My Library"
}

export class LibraryConfigLoader {
  static fromEnv(): LibraryConfig;
}
```

Reads from env vars:
- `LIBRARY_MAX_UPLOAD_BYTES`
- `LIBRARY_MIN_UPLOAD_BYTES`
- `LIBRARY_DEFAULT_NAME`

#### 4.3 Application Service

Key methods:
- `ensureDefaultLibrary(userId)` — creates "My Library" if user has no libraries (eager provisioning)
- `listLibrariesForUser(userId)` — returns LibraryDto[]
- `listArtifacts(userId, libraryId)` — returns ArtifactDto[]
- `uploadArtifact(userId, libraryId, request)` — validates, hashes, checks duplicates, extracts page count, uploads to GridFS, saves artifact
- `getArtifactFile(userId, libraryId, artifactId)` — downloads from GridFS
- `deleteArtifact(userId, libraryId, artifactId)` — soft-deletes artifact, removes from GridFS

**Constructor dependencies:**
```typescript
constructor(
  private readonly libraryRepo: LibraryRepo,
  private readonly gridfs: GridFSClient,
  private readonly pdfParser: PdfParserGateway,
  private readonly config: LibraryConfig,
) {}
```

**Upload validation sequence:**
1. Check size: `< minUploadBytes` → throw `FILE_TOO_SMALL`
2. Check size: `> maxUploadBytes` → throw `FILE_TOO_LARGE`
3. Check mime type: `!== 'application/pdf'` → throw `INVALID_MIME_TYPE`
4. Check PDF magic bytes: `!startsWith('%PDF-')` → throw `INVALID_PDF_SIGNATURE`
5. Compute SHA-256 hash
6. Check duplicate: `findArtifactByHash` → throw `DUPLICATE_ARTIFACT`
7. Extract page count with `pdfParser.extractPageCount(buffer)` → throw `PDF_PARSE_FAILED` on error
8. Upload to GridFS → store `storageUri`
9. Try to save artifact with `uploadStatus: 'ready'`, `pageCount`, `processedAt`
   - On MongoDB duplicate key error (code 11000): throw `DUPLICATE_ARTIFACT` (race condition)
   - On any other save error: call `gridfs.delete(storageUri)` to clean up orphaned file, then re-throw

**Dependencies:**
- `LibraryRepo` (port)
- `GridFSClient` (platform)
- `PdfParserGateway` (port, see below)
- `LibraryConfig`
- `crypto` (Node.js built-in for SHA-256)

**Error handling for robustness:**
1. **Concurrent upload race condition:** The duplicate check + save is not atomic. Wrap `saveArtifact` in try-catch to convert MongoDB duplicate key errors (code 11000) into `DUPLICATE_ARTIFACT` error.
2. **Orphaned GridFS files:** If `saveArtifact` fails after GridFS upload succeeds, wrap in try-catch and call `gridfs.delete(storageUri)` to clean up before re-throwing.

**PdfParserGateway port:**
To improve testability, extract PDF parsing into a gateway port:

```typescript
// application/library/pdf-parser.gateway.ts
export interface PdfParserGateway {
  extractPageCount(buffer: Buffer): Promise<number>;
}
```

The adapter lives in `infrastructure/gateways/library/pdf-parser.adapter.ts` and uses `pdf-parse` internally. This allows easy mocking in tests without real PDFs.

---

### Phase 5: Infrastructure API Layer — Controller

**Files to create:**
- `app/backend.server/infrastructure/api/library.controller.ts`

Thin driving adapter that delegates to `LibraryService`:

```typescript
export class LibraryController {
  constructor(private readonly libraryService: LibraryService) {}

  async ensureDefaultLibrary(userId: string);
  async listLibraries(userId: string);
  async listArtifacts(userId: string, libraryId: string);
  async uploadArtifact(userId: string, libraryId: string, request: UploadArtifactRequest);
  async getArtifactFile(userId: string, libraryId: string, artifactId: string);
  async deleteArtifact(userId: string, libraryId: string, artifactId: string);
}
```

All methods are simple pass-throughs to the service.

---

### Phase 5b: Infrastructure Gateway Layer — PDF Parser Adapter

**Files to create:**
- `app/backend.server/infrastructure/gateways/library/pdf-parser.adapter.ts`

Implements `PdfParserGateway` port using `pdf-parse`:

```typescript
import pdfParse from 'pdf-parse';
import type { PdfParserGateway } from '@backend-application/library/pdf-parser.gateway';

export class PdfParserAdapter implements PdfParserGateway {
  async extractPageCount(buffer: Buffer): Promise<number> {
    try {
      const data = await pdfParse(buffer);
      return data.numpages;
    } catch (err) {
      throw new Error('PDF_PARSE_FAILED');
    }
  }
}
```

This adapter isolates the `pdf-parse` dependency, making the application service easier to test.

---

### Phase 6: Composition Root — Wire Everything

**Files to modify:**
- `app/backend.server/main/run-config.ts`
- `app/backend.server/main/application.instances.ts`
- `app/backend.server/main/controller.instances.ts`

#### 6.1 Update run-config.ts

Add `library: LibraryConfig` field to `AppConfig` class.

In `AppConfig.fromEnv()`, add:
```typescript
LibraryConfigLoader.fromEnv()
```

#### 6.2 Update application.instances.ts

```typescript
import { GridFSClient } from '@backend-platform/infrastructure/mongo/gridfs';
import { LibraryMongoRepo } from '@backend-infrastructure/repositories/library/library-mongo.repo';
import { PdfParserAdapter } from '@backend-infrastructure/gateways/library/pdf-parser.adapter';
import { LibraryService } from '@backend-application/library/library.service';

export function buildApplicationInstances(config: AppConfig) {
  const mongo = new MongoClient(config.mongo);
  const gridfs = new GridFSClient(mongo);
  
  // ... existing repos
  const libraryRepo = new LibraryMongoRepo(mongo);
  const pdfParser = new PdfParserAdapter();
  const libraryService = new LibraryService(libraryRepo, gridfs, pdfParser, config.library);

  return { 
    // ... existing instances
    libraryService,
    gridfs,
  };
}
```

#### 6.3 Update controller.instances.ts

```typescript
import { LibraryController } from '@backend-infrastructure/api/library.controller';

export const libraryController = new LibraryController(app.libraryService);
```

---

### Phase 7: API Routes

**Files to create:**
- `app/routes/api/api.library.artifacts.ts` (consolidated: list, upload, get, delete)
- `app/routes/api/api.library.artifacts._sdk.ts`

#### 7.1 Consolidated Artifacts Route

**File:** `api.library.artifacts.ts`

This route handles both collection-level (list, upload) and item-level (get, delete) operations in a single file for better cohesion.

**Loader (GET):**
- If `params.artifactId` exists: Download artifact file (stream PDF)
- Else: List artifacts for a library

**Action (POST/DELETE):**
- If `request.method === 'POST'`: Upload artifact
- If `request.method === 'DELETE'`: Delete artifact (requires `params.artifactId`)

**Upload implementation (POST):**
- Content-Type: `multipart/form-data`
- Query param: `libraryId` (required)
- Form field: `file` (the PDF)
- Parse with `busboy` streaming from `Readable.fromWeb(request.body)`
- **Size enforcement during streaming:** Track cumulative chunk size in `file.on('data')` handler. If it exceeds `config.maxUploadBytes`, abort the stream and return 413 immediately without buffering the full file.
- Buffer the file in memory (max 25 MB enforced during streaming)
- Call `libraryController.uploadArtifact(userId, libraryId, { file, filename, mimeType, byteSize })`
- Error mapping:
  - `FILE_TOO_SMALL` → 400 "File is too small to be a valid PDF"
  - `FILE_TOO_LARGE` → 413 "File exceeds the 25 MB limit"
  - `INVALID_MIME_TYPE` → 415 "Only PDF files are supported"
  - `INVALID_PDF_SIGNATURE` → 415 "Only PDF files are supported"
  - `DUPLICATE_ARTIFACT` → 409 "This document is already in your library"
  - `PDF_PARSE_FAILED` → 400 "Failed to parse PDF"
- Returns: `{ artifact: ArtifactDto }` with status 201

**Download implementation (GET with artifactId):**
- Params: `artifactId`
- Query param: `libraryId` (required)
- Call `libraryController.getArtifactFile(userId, libraryId, artifactId)`
- Returns: `Response` with PDF buffer, headers:
  - `Content-Type: application/pdf`
  - `Content-Disposition: inline; filename="<title>.pdf"`

**Delete implementation (DELETE):**
- Params: `artifactId`
- Query param: `libraryId` (required)
- Call `libraryController.deleteArtifact(userId, libraryId, artifactId)`
- Returns: `{ success: true }` with status 200

**Auth:** `requireAuth` middleware for all operations

#### 7.2 SDK File

**File:** `api.library.artifacts._sdk.ts`

Type-safe client wrappers:
- `callListArtifactsAPI(libraryId: string): Promise<ArtifactDto[]>`
- `callUploadArtifactAPI(libraryId: string, file: File): Promise<ArtifactDto>`
- `callDeleteArtifactAPI(libraryId: string, artifactId: string): Promise<void>`
- `getArtifactDownloadUrl(libraryId: string, artifactId: string): string`

Uses `requestInternalAPI` from `@ui/lib/api-client/request-internal-api` with Zod response validation.

---

### Phase 8: Page Route

**Files to create:**
- `app/routes/pages/library.tsx`

**Middleware:** `requireAuth(loginController)`

**Loader:**
1. Get session user: `context.get(sessionContext)`
2. Ensure default library: `await libraryController.ensureDefaultLibrary(ctx.user.id)`
3. List libraries: `await libraryController.listLibraries(ctx.user.id)`
4. Get first library (the default one)
5. List artifacts: `await libraryController.listArtifacts(ctx.user.id, library.id)`
6. Return: `{ library, artifacts }`

**Component:**
- Thin wrapper that delegates to `<LibraryPage />` from `ui.client/components/domain/library/`
- Uses `useLoaderData<typeof loader>()`

**Meta:**
- Title: "Library | Scholastic AI"
- Description: "Browse and manage your personal library"

---

### Phase 9: Frontend Components

**Files to create:**
- `app/ui.client/components/domain/library/LibraryPage.tsx`
- `app/ui.client/components/domain/library/LibraryLayout.tsx`
- `app/ui.client/components/domain/library/LibraryUploadZone.tsx`
- `app/ui.client/components/domain/library/LibraryDocumentGrid.tsx`
- `app/ui.client/components/domain/library/LibraryDocumentCard.tsx`
- `app/ui.client/components/domain/library/hooks/useArtifactUpload.ts`
- `app/ui.client/components/layout/AppSidebar.tsx` (if not exists)
- `app/ui.client/components/layout/AppHeader.tsx` (if not exists)

#### 9.1 LibraryPage

Main page component that composes the layout:
- Left sidebar (280px fixed width) with Library / Chat / History nav
- Top app bar (64px height) with disabled search input
- Main content area with upload zone and document grid

#### 9.2 LibraryLayout

Three-section layout matching the design:
- Sidebar (280px, `surface-container-low` background)
- Header (64px, `surface` background, bottom border)
- Main content (flex-1, `background` color)

#### 9.3 LibraryUploadZone

Drag-and-drop zone with:
- Dashed border (`border-2 border-dashed border-outline-variant`)
- Rounded corners (`rounded-xl` = 1.5rem per design system)
- Hover state: `border-primary` + `bg-surface-container`
- "Browse Files" button (secondary action style)
- In-flight spinner when uploading
- Uses `useArtifactUpload` hook

#### 9.4 LibraryDocumentGrid

Responsive grid:
- 1 column on mobile
- 2 columns on tablet
- 3 columns on desktop
- 4 columns on wide screens
- Gap: `md` (24px per design system)

#### 9.5 LibraryDocumentCard

Card component matching design:
- White background with 1px `outline-variant` border
- Rounded corners (`rounded-xl`)
- Generic PDF icon (Material Icons `picture_as_pdf`)
- Title (truncated, `title-sm` typography)
- "PDF" tag chip (neutral, `label-caps` typography)
- Upload date (formatted, `body-sm` typography, `on-surface-variant` color)
- Overflow menu (three-dot icon) with "Delete" action

#### 9.6 useArtifactUpload Hook

Custom hook for upload logic:
- Accepts `libraryId` and `onSuccess` callback
- Returns `{ upload, isUploading, error }`
- `upload(file: File)` calls SDK, handles errors, shows toast notifications
- Error messages match the backend error codes

#### 9.7 AppSidebar

Navigation sidebar with:
- Logo/app name at top
- Nav items: Library (active), Chat (disabled), History (disabled)
- Active state: `bg-primary-container`, `text-on-primary-container`
- Disabled state: `opacity-50`, `cursor-not-allowed`, `aria-disabled`

#### 9.8 AppHeader

Top app bar with:
- Search input (disabled for MVP, placeholder "Search documents...")
- User menu (future)

---

### Phase 10: Design System Tokens

**Files to create/modify:**
- `app/ui.client/design-system/tokens/colors.css`
- `app/ui.client/design-system/tokens/typography.css`
- `app/ui.client/design-system/tokens/spacing.css`
- `app/ui.client/design-system/tokens/rounded.css`

Extract tokens from `designs/library_intelligence_system/DESIGN.md`:

**Colors:** (CSS custom properties)
- `--surface`, `--surface-container`, `--surface-container-low`, etc.
- `--primary`, `--on-primary`, `--primary-container`, etc.
- `--outline`, `--outline-variant`
- `--error`, `--on-error`, `--error-container`

**Typography:** (CSS classes)
- `.display-lg`, `.headline-md`, `.title-sm`, `.body-md`, `.body-sm`, `.label-caps`
- Font: Hanken Grotesk (import from Google Fonts)

**Spacing:** (CSS custom properties)
- `--spacing-xs` (4px), `--spacing-sm` (12px), `--spacing-base` (8px), `--spacing-md` (24px), `--spacing-lg` (48px), `--spacing-xl` (64px)

**Rounded:** (CSS custom properties)
- `--rounded-sm` (0.25rem), `--rounded` (0.5rem), `--rounded-md` (0.75rem), `--rounded-lg` (1rem), `--rounded-xl` (1.5rem), `--rounded-full` (9999px)

---

### Phase 11: Tests

#### 11.1 Repository Integration Test

**File:** `tests/backend.server/infrastructure/repositories/library/library-mongo.repo.integration.test.ts`

Test with real MongoDB (test container or test database):
- Setup: create test user, test library
- Test library CRUD: save, getById, findByUserId, findByUserIdAndName
- Test artifact CRUD: saveArtifact, getArtifactById, listArtifacts
- Test duplicate detection: findArtifactByHash
- Test tenancy: verify user A cannot access user B's library/artifacts
- Test soft delete: deleteArtifact sets `uploadStatus: 'removed'`
- Teardown: clean up test data

#### 11.2 Application Service Unit Test

**File:** `tests/backend.server/application/library/library.service.test.ts`

Test with fake repository:
- Test `ensureDefaultLibrary`: creates library if none exists, returns existing if present
- Test `uploadArtifact` validation: FILE_TOO_SMALL, FILE_TOO_LARGE, INVALID_MIME_TYPE, INVALID_PDF_SIGNATURE
- Test duplicate detection: DUPLICATE_ARTIFACT
- Test successful upload: SHA-256 computed, page count extracted, artifact saved with `uploadStatus: 'ready'`
- Test `deleteArtifact`: calls repo.deleteArtifact

#### 11.3 Controller Integration Test

**File:** `tests/backend.server/infrastructure/api/library.controller.integration.test.ts`

Test with mocked service:
- Test each controller method delegates to service correctly
- Verify arguments are passed through
- Verify return values are passed back

---

## File Checklist

### Backend

**Platform:**
- [ ] `platform/infrastructure/mongo/gridfs.ts`

**Domain:**
- [ ] `domain/library/library.ts`
- [ ] `domain/library/artifact.ts`
- [ ] `domain/library/library.repo.ts`

**Infrastructure:**
- [ ] `infrastructure/repositories/library/library-mongo.model.ts`
- [ ] `infrastructure/repositories/library/artifact-mongo.model.ts`
- [ ] `infrastructure/repositories/library/library-mongo.repo.ts`
- [ ] `infrastructure/api/library.controller.ts`
- [ ] `infrastructure/gateways/library/pdf-parser.adapter.ts`

**Application:**
- [ ] `application/library/library.dto.ts`
- [ ] `application/library/library.service.ts`
- [ ] `application/library/pdf-parser.gateway.ts`
- [ ] `application/library/config.ts`

**Main:**
- [ ] `main/run-config.ts` (modify)
- [ ] `main/application.instances.ts` (modify)
- [ ] `main/controller.instances.ts` (modify)

**Routes:**
- [ ] `routes/api/api.library.artifacts.ts` (consolidated route)
- [ ] `routes/api/api.library.artifacts._sdk.ts`
- [ ] `routes/pages/library.tsx`

### Frontend

**Components:**
- [ ] `ui.client/components/domain/library/LibraryPage.tsx`
- [ ] `ui.client/components/domain/library/LibraryLayout.tsx`
- [ ] `ui.client/components/domain/library/LibraryUploadZone.tsx`
- [ ] `ui.client/components/domain/library/LibraryDocumentGrid.tsx`
- [ ] `ui.client/components/domain/library/LibraryDocumentCard.tsx`
- [ ] `ui.client/components/domain/library/hooks/useArtifactUpload.ts`
- [ ] `ui.client/components/layout/AppSidebar.tsx`
- [ ] `ui.client/components/layout/AppHeader.tsx`

**Design System:**
- [ ] `ui.client/design-system/tokens/colors.css`
- [ ] `ui.client/design-system/tokens/typography.css`
- [ ] `ui.client/design-system/tokens/spacing.css`
- [ ] `ui.client/design-system/tokens/rounded.css`

### Tests

- [ ] `tests/backend.server/infrastructure/repositories/library/library-mongo.repo.integration.test.ts`
- [ ] `tests/backend.server/application/library/library.service.test.ts`
- [ ] `tests/backend.server/infrastructure/api/library.controller.integration.test.ts`

### Dependencies

**NPM packages to add:**
- [ ] `pdf-parse` — for page count extraction
- [ ] `busboy` — for multipart form parsing (if not already present)

---

## Acceptance Criteria Mapping

| AC | Implementation |
|----|----------------|
| 1. Visual fidelity | Design system tokens + LibraryLayout (280px sidebar, 64px header, dashed upload zone, responsive grid) |
| 2. Drag & drop | LibraryUploadZone with drag handlers, hover state |
| 3. Browse files | `<input type="file" accept="application/pdf">` triggered by button |
| 4. Persistence | Artifact saved to MongoDB, appears in grid, survives reload |
| 5. Validation: too small | `< 10 KB` → 400 "File is too small to be a valid PDF" |
| 6. Validation: too large | `> 25 MB` → 413 "File exceeds the 25 MB limit" |
| 7. Validation: wrong type | Magic byte check fails → 415 "Only PDF files are supported" |
| 8. Validation: duplicate | SHA-256 match → 409 "This document is already in your library" |
| 9. Authorisation | All endpoints use `requireAuth`, all repo methods take `userId` |
| 10. Storage | GridFS via `LibraryMongoRepo`, delete removes GridFS chunks + soft-deletes artifact |

---

## Risks and Mitigations

| Risk | Mitigation |
|------|------------|
| Large PDF (25 MB) causes timeout | Synchronous processing should complete in < 5s; monitor and add async processing later if needed |
| `pdf-parse` fails on malformed PDF | Catch error in `PdfParserAdapter`, return clear error message, log for investigation |
| GridFS URI parsing breaks | Validate `gridfs://` format in `GridFSClient`, throw clear error |
| Duplicate detection race condition | Unique index `(libraryId, sourceFile.sha256Hash)` catches race; convert MongoDB error code 11000 to `DUPLICATE_ARTIFACT` |
| User uploads non-PDF with `.pdf` extension | Magic byte check (`%PDF-`) catches this, return 415 |
| GridFS upload succeeds but artifact save fails | Wrap `saveArtifact` in try-catch, call `gridfs.delete(storageUri)` on failure to clean up orphaned file |
| Memory exhaustion from buffering large files | Enforce size limit during streaming in busboy handler, abort before buffering full file if > 25 MB |

---

## Open Questions

None — all decisions made during planning session.

---

## Next Steps

1. Run critique skill: `harness/skills/planning/critique-coding-plan.md`
2. Present plan + critique to human for approval
3. Create branch, commit plan, push, open draft PR
