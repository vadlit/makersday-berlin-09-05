# Conversation Summaries: GR-002 Library PDF Upload

This document captures key decisions, tradeoffs, and rationale from the planning session that led to the final plan.

## Planning Session Overview

**Date:** May 9, 2026  
**Participants:** Planning Agent, Human  
**Ticket:** `gr_002_library_pdf_upload.md`  
**Outcome:** Approved plan with all critique fixes incorporated

---

## Key Decisions

### 1. Auto-Provisioning Strategy

**Options considered:**
- **Option A (Lazy):** Create default library on first upload
- **Option B (Eager):** Create default library on first `/library` page load

**Decision:** Option B (Eager)  
**Rationale:** Human preference. Ensures the library exists before any upload attempt, providing more predictable state. The loader calls `ensureDefaultLibrary(userId)` which creates "My Library" if the user has no libraries.

---

### 2. GridFS Integration Approach

**Decision:** Create `platform/infrastructure/mongo/gridfs.ts` helper module  
**Rationale:** Encapsulates GridFS operations in the platform layer so repositories can use them without knowing GridFS internals. Provides clean abstraction with `upload()`, `download()`, `delete()` methods that handle `gridfs://<ObjectId>` URI format.

**Interface:**
```typescript
export class GridFSClient {
  async upload(buffer: Buffer, options: GridFSUploadOptions): Promise<string>;
  async download(uri: string): Promise<Buffer>;
  async delete(uri: string): Promise<void>;
}
```

---

### 3. PDF Processing Strategy

**Options considered:**
- **Option A (Synchronous):** Process in upload request (SHA-256 + page count)
- **Option B (Async):** Background worker with status transitions

**Decision:** Option A (Synchronous)  
**Rationale:** Human preference. The ticket explicitly states "page count is extracted synchronously via `pdf-parse`". 25MB PDFs should process in < 5 seconds. Simpler implementation, no job queue needed. Can add async processing later if performance becomes an issue.

---

### 4. Duplicate Detection Timing

**Options considered:**
- **Option A (Streaming):** Check before buffering entire file
- **Option B (Buffer-first):** Buffer, hash, then check

**Decision:** Option B (Buffer-first)  
**Rationale:** Human preference. The ticket says "SHA-256 is computed once on the buffered upload before the artifact is persisted." Simpler logic, easier to test. The 25MB max size makes buffering acceptable.

---

### 5. Error Handling Strategy

**Options considered:**
- **Option A (HTTP status codes):** 400/413/415/409 with JSON error responses
- **Option B (Always 200):** Success response with error field

**Decision:** Option A (HTTP status codes)  
**Rationale:** Human preference. More RESTful, aligns with harness conventions. Clear semantic meaning for each error type.

**Error mapping:**
- `FILE_TOO_SMALL` → 400
- `FILE_TOO_LARGE` → 413
- `INVALID_MIME_TYPE` → 415
- `INVALID_PDF_SIGNATURE` → 415
- `DUPLICATE_ARTIFACT` → 409
- `PDF_PARSE_FAILED` → 400

---

### 6. Test Coverage

**Decision:** Include tests in the plan  
**Rationale:** Human requirement. Tests ensure robustness and align with harness TDD emphasis.

**Test strategy:**
- Repository: Integration test with real MongoDB
- Application Service: Unit test with fake repository
- Controller: Thin integration test with mocked service
- UI: Manual testing for MVP (E2E tests deferred)

---

## Critique Feedback and Resolutions

### Issue 1: Concurrent Upload Race Condition

**Problem:** Duplicate check + save is not atomic. Two concurrent uploads of the same file could both pass the duplicate check.

**Resolution:** Rely on the unique index `(libraryId, sourceFile.sha256Hash)` to catch the race. Wrap `saveArtifact` in try-catch to convert MongoDB duplicate key errors (code 11000) into `DUPLICATE_ARTIFACT` error.

**Impact:** Handles rare race condition gracefully without complex locking.

---

### Issue 2: Orphaned GridFS Files

**Problem:** If GridFS upload succeeds but artifact save fails, the file remains orphaned in GridFS.

**Resolution:** Wrap `saveArtifact` in try-catch. On failure, call `gridfs.delete(storageUri)` to clean up the orphaned file before re-throwing the error.

**Impact:** Prevents storage leaks, maintains data consistency.

---

### Issue 3: Streaming Upload Size Enforcement

**Problem:** The original plan buffered the entire file before checking size, which could cause memory issues with files > 25 MB.

**Resolution:** Track cumulative chunk size in the busboy `file.on('data')` handler. Abort the stream and return 413 immediately if size exceeds `config.maxUploadBytes`, without buffering the full file.

**Impact:** Prevents memory exhaustion, faster rejection of oversized files.

---

### Issue 4: PDF Parser Testability

**Problem:** Direct dependency on `pdf-parse` in `LibraryService` makes testing harder without real PDFs.

**Resolution:** Extract page count extraction into a gateway port `PdfParserGateway` with method `extractPageCount(buffer: Buffer): Promise<number>`. Implement adapter in `infrastructure/gateways/library/pdf-parser.adapter.ts`.

**Impact:** Easier mocking in tests, cleaner separation of concerns, follows ports/adapters pattern.

---

### Issue 5: Repository Maintainability

**Problem:** `LibraryMongoRepo` manages both Library and Artifact operations, which could grow large.

**Resolution:** Keep current design (justified by aggregate boundary). Add comment noting that if artifact operations exceed ~10 methods, consider extracting a private `ArtifactRepoHelper` class.

**Impact:** Acknowledges future refactoring path without premature optimization.

---

### Issue 6: Route Consolidation

**Problem:** Original plan split list/upload and get/delete into separate route files, fragmenting related operations.

**Resolution:** Consolidate into single route file `api.library.artifacts.ts` that handles both collection-level (list, upload) and item-level (get, delete) operations using conditional logic based on `params.artifactId` presence.

**Impact:** Better cohesion, easier to understand the full artifact API surface.

---

## Architecture Alignment

### Domain Model Adherence

The plan strictly follows `harness/knowledge/domain/library/domain-model.md`:
- `Library` as aggregate root with `userId` tenant scope
- `Artifact` as internal entity (not separate aggregate)
- Value objects: `LibraryName`, `ArtifactTitle`, `ArtifactKind`, `UploadStatus`, `SourceFile`
- Single repository port for both Library and Artifact (aggregate boundary preserved)

### Data Model Adherence

The plan strictly follows `harness/knowledge/domain/library/data-model.md`:
- Two collections: `libraries`, `artifacts`
- Indexes as specified (including compound unique indexes)
- Tenancy: `libraries` carries `userId` directly; `artifacts` derives via `libraryId`
- Shadow field `nameLower` for case-insensitive unique constraint

### Backend Architecture Adherence

The plan follows onion + ports/adapters per `harness/knowledge/repo-architecture/backend/`:
- Domain entities are pure (no infrastructure imports)
- Repository port in domain layer
- Mongo models + adapter in infrastructure layer
- Application service orchestrates use cases
- Controller (driving adapter) calls application service only
- Gateway port + adapter for PDF parsing

---

## Field Naming Convention

**Decision:** Use camelCase for all field names  
**Verification:** Checked existing `User` entity — uses `createdAt`, `updatedAt`, `isActive`, `displayName`, `authSubject` (all camelCase)  
**Impact:** Consistent with established codebase patterns

---

## Out of Scope (Deferred)

The following items are explicitly out of scope for this ticket:
- Multiple libraries per user (UI for creating/renaming/archiving)
- Full-text search, OCR, semantic indexing
- Cover-image extraction (generic PDF icon used for MVP)
- Document categories beyond "PDF" tag
- Multi-file batch upload progress UI
- Sharing, permissions, folders
- Async processing with background workers

These may be addressed in future tickets.

---

## Dependencies

**NPM packages to add:**
- `pdf-parse` — for page count extraction
- `busboy` — for multipart form parsing (verify if already present)

**External services:**
- MongoDB with GridFS support (already in use)

---

## Acceptance Criteria Verification

All 10 acceptance criteria from the ticket are mapped to specific implementation details in the plan:

1. ✅ Visual fidelity → Design system tokens + LibraryLayout
2. ✅ Drag & drop → LibraryUploadZone with drag handlers
3. ✅ Browse files → File input with PDF filter
4. ✅ Persistence → MongoDB + GridFS storage
5. ✅ Validation: too small → 400 error
6. ✅ Validation: too large → 413 error (enforced during streaming)
7. ✅ Validation: wrong type → 415 error (magic byte check)
8. ✅ Validation: duplicate → 409 error (SHA-256 + unique index)
9. ✅ Authorisation → requireAuth + userId scoping
10. ✅ Storage → GridFS with cleanup on delete

---

## Next Steps

1. ✅ Plan drafted
2. ✅ Critique applied
3. ✅ All fixes incorporated
4. **→ Create branch, commit plan, push, open draft PR**
