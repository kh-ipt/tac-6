# Feature: One-Click CSV Export for Tables and Query Results

## Metadata
issue_number: `1`
adw_id: `94b11b99`
issue_json: `{"number":1,"title":"Once click table exports","body":"Using adw_plan_build_review add once click table exports and one click result export feature to get results as csv files.\n\nCrate two new endpoints to support these features. One exporting tables, one exporting query results.\n\nPlace a download button directly to the left of the 'x' icon for available tables.\nPlace a download button directly to the left of the 'hide' button for query results.\n\nUse the appropriate download icon."}`

## Feature Description
This feature adds one-click CSV export functionality to the Natural Language SQL Interface application. Users will be able to export any loaded database table or the current query results as a downloadable CSV file with a single click. Two new backend endpoints will serve CSV data — one for exporting an entire table by name and one for exporting the current query results. On the frontend, download buttons with an inline SVG download icon will be placed directly to the left of the '×' (remove) button on each table card and directly to the left of the 'Hide' toggle button in the Query Results header.

## User Story
As a data analyst using the Natural Language SQL Interface
I want to download table data and query results as CSV files with one click
So that I can export data for use in spreadsheet tools, sharing, or further analysis without manually copying results from the browser

## Problem Statement
Currently, there is no way to export data out of the application. Users can upload data, run natural language queries, and view results in the browser, but they cannot download data for external use. This creates friction for common workflows where analysts want to share query outputs or further process data in tools like Excel or Google Sheets.

## Solution Statement
Add two new FastAPI endpoints (`GET /api/table/{table_name}/export` for full table export and `POST /api/query/export` for query result export) that generate and return CSV files via `StreamingResponse`. On the frontend, add a download button (using an inline SVG download icon from the Feather icon set) to the left of the '×' button on each table card in Available Tables and to the left of the 'Hide' button in the Query Results header. Clicking each button fetches the CSV as a Blob and triggers a browser file download using a programmatic `<a>` element.

## Relevant Files
Use these files to implement the feature:

- `app/server/server.py` — Add two new export endpoints; add imports for `StreamingResponse` from `fastapi.responses`, `io`, and `csv` modules. Follow existing endpoint patterns (lines 70–305).
- `app/server/core/data_models.py` — Add `ExportResultsRequest` Pydantic model for the results export POST body. Follows pattern of existing request models (lines 1–87).
- `app/server/core/sql_security.py` — Already provides `validate_identifier()` and `check_table_exists()` — use these in the table export endpoint for security validation.
- `app/server/core/sql_processor.py` — Already provides `execute_sql_safely()` — use this to fetch all rows for table export.
- `app/client/src/main.ts` — Modify `displayTables()` (line 254) to add a download button to the left of the '×' button at line 288–295; modify `displayResults()` (line 184) to add a download button to the left of the 'Hide' button at line 214; add module-level `lastQueryResponse` state at line 4; add `downloadBlob()` helper function.
- `app/client/src/api/client.ts` — Add `exportTable(tableName)` and `exportQueryResults(request)` methods to the `api` object (after line 83) that return a `Blob` instead of JSON.
- `app/client/src/types.d.ts` — Add `ExportResultsRequest` TypeScript interface to match the backend Pydantic model.
- `app/client/index.html` — Modify the results-header div (lines 33-35) to add a results-actions wrapper and the export-results button to the left of the toggle-results button.
- `app/client/src/style.css` — Add `.download-table-button` CSS style (mirror `.remove-table-button` at lines 316–334 with primary-color hover) and `.download-results-button` style and `.table-actions` and `.results-actions` flex container styles.
- `README.md` — Update the API Endpoints section (around line 125) with the two new export endpoints.
- Read `.claude/commands/test_e2e.md` and `.claude/commands/e2e/test_basic_query.md` to understand how to create E2E test files.

### New Files
- `app/server/tests/test_export.py` — Backend unit tests for both export endpoints using `TestClient`.
- `.claude/commands/e2e/test_csv_export.md` — E2E test to validate the one-click CSV download feature end-to-end.

## Implementation Plan
### Phase 1: Foundation
Add the `ExportResultsRequest` Pydantic model to `core/data_models.py` and the matching TypeScript interface to `types.d.ts` so both the backend and frontend share a contract for the results export body. Import `io`, `csv`, and `StreamingResponse` in `server.py`. These are foundational changes that unblock both endpoint and frontend work.

### Phase 2: Core Implementation
Implement the two new backend endpoints in `server.py`:
- `GET /api/table/{table_name}/export` — Validates the table name with `validate_identifier()`, confirms the table exists with `check_table_exists()`, fetches all rows via `execute_sql_safely()`, writes them to a `csv.DictWriter` backed by `io.StringIO`, and returns a `StreamingResponse` with `Content-Disposition: attachment`.
- `POST /api/query/export` — Accepts an `ExportResultsRequest` body containing results, columns, and optional filename, writes them to CSV, and returns a `StreamingResponse`.

Add corresponding API client methods in `client.ts` that call these endpoints and return the response as a `Blob` (not JSON).

### Phase 3: Integration
Wire up the download buttons in the frontend:
- In `displayTables()`, create a download button with an inline SVG icon and insert it immediately before the '×' remove button inside a flex container in each table card's header.
- In `index.html` and `displayResults()`, add a download button to the left of the 'Hide' toggle button in the results header, and store the current query response in a module-level variable so the export handler can access the data.
- Add a shared `downloadBlob()` helper that creates a temporary `<a>` element with an Object URL to trigger the browser download.
- Style both button variants in `style.css`.

## Step by Step Tasks
IMPORTANT: Execute every step in order, top to bottom.

### Step 1: Create E2E test file
- Read `.claude/commands/test_e2e.md` and `.claude/commands/e2e/test_basic_query.md` to understand the E2E test format
- Create `.claude/commands/e2e/test_csv_export.md` with the following test steps:
  1. Navigate to the Application URL
  2. Take a screenshot of the initial state
  3. Click "Upload Data" and select the "Users Data" sample button to load test data
  4. Wait for the Available Tables section to show the `users` table
  5. **Verify** a download button (SVG download icon) appears to the left of the '×' button on the `users` table card
  6. Take a screenshot showing the download button on the table card
  7. Click the download button on the `users` table card
  8. **Verify** a CSV file download was triggered (check the download event or file system for `users.csv`)
  9. Enter the query "Show me all users" and click the Query button
  10. Wait for query results to appear
  11. **Verify** a download button appears to the left of the 'Hide' button in the Query Results header
  12. Take a screenshot showing the download button in the results header
  13. Click the download button in the Query Results header
  14. **Verify** a CSV file download was triggered for `query_results.csv`
  15. Take a screenshot of the final state
  - Success Criteria: Both download buttons are visible and positioned correctly, both CSV downloads are triggered without errors, 4 screenshots taken

### Step 2: Add `ExportResultsRequest` to backend data models
- In `app/server/core/data_models.py`, add the following Pydantic model after the `QueryResponse` class (after line 29):
  ```python
  class ExportResultsRequest(BaseModel):
      results: List[Dict[str, Any]]
      columns: List[str]
      filename: str = "query_results"
  ```

### Step 3: Add TypeScript interface for export request
- In `app/client/src/types.d.ts`, add the `ExportResultsRequest` interface after the `QueryResponse` interface (after line 26):
  ```typescript
  interface ExportResultsRequest {
    results: Record<string, any>[];
    columns: string[];
    filename?: string;
  }
  ```

### Step 4: Implement the table export endpoint in `server.py`
- Add `import io` and `import csv` to the top-level imports
- Add `from fastapi.responses import StreamingResponse` to imports
- Add `ExportResultsRequest` to the `from core.data_models import (...)` block
- Implement `GET /api/table/{table_name}/export` endpoint:
  - Validate table name with `validate_identifier(table_name, "table")` — raise `HTTPException(400)` on `SQLSecurityError`
  - Open SQLite connection to `db/database.db`
  - Check table exists with `check_table_exists(conn, table_name)` — raise `HTTPException(404)` if not
  - Fetch all rows with `execute_sql_safely(f"SELECT * FROM [{table_name}]")` (bracket escaping for safety, consistent with existing patterns)
  - If result has an error, raise `HTTPException(500)`
  - Write to CSV using `csv.DictWriter` + `io.StringIO` with `result['columns']` as fieldnames
  - Return `StreamingResponse` with `media_type="text/csv"` and header `Content-Disposition: attachment; filename={table_name}.csv`
  - Log success/failure following existing logging patterns

### Step 5: Implement the query results export endpoint in `server.py`
- Implement `POST /api/query/export` endpoint:
  - Accept `ExportResultsRequest` body
  - Write `request.columns` as the CSV header row and `request.results` as data rows using `csv.DictWriter` + `io.StringIO`
  - Sanitize `request.filename` (replace non-alphanumeric/underscore characters)
  - Return `StreamingResponse` with `media_type="text/csv"` and header `Content-Disposition: attachment; filename={sanitized_filename}.csv`
  - Log success/failure

### Step 6: Add export API methods to the frontend API client
- In `app/client/src/api/client.ts`, add two new methods to the `api` object:
  - `exportTable(tableName: string): Promise<Blob>` — GET request to `/table/${tableName}/export`, return `response.blob()`. Use `fetch()` directly with the full API_BASE_URL (not `apiRequest` since we need a Blob, not JSON).
  - `exportQueryResults(request: ExportResultsRequest): Promise<Blob>` — POST request to `/query/export` with JSON body, return `response.blob()`. Also use `fetch()` directly.
  - Both methods should throw on non-OK response status

### Step 7: Add module-level results state and download helper to `main.ts`
- Add a module-level variable after the `// Global state` comment (line 4):
  ```typescript
  let lastQueryResponse: QueryResponse | null = null;
  ```
- Add a `downloadBlob()` helper function:
  ```typescript
  function downloadBlob(blob: Blob, filename: string) {
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = filename;
    document.body.appendChild(a);
    a.click();
    document.body.removeChild(a);
    URL.revokeObjectURL(url);
  }
  ```

### Step 8: Add download button to each table card in `displayTables()`
- In `displayTables()` (around lines 288–295 of `main.ts`), before the existing `removeButton` creation:
  - Create a `downloadButton` element with class `download-table-button`
  - Set its `innerHTML` to the Feather download SVG icon: `<svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>`
  - Set its `title` to `'Export as CSV'`
  - Add `onclick` handler: call `api.exportTable(table.name)` then pass the blob to `downloadBlob(blob, table.name + '.csv')`
- Create a wrapper div with class `table-actions`, `display: flex`, `align-items: center`, `gap: 0.25rem`
- Append `downloadButton` then `removeButton` to this wrapper
- Replace the existing `tableHeader.appendChild(removeButton)` (line 295) with `tableHeader.appendChild(tableActions)`

### Step 9: Add download button to the results header
- In `app/client/index.html`, modify the results-header div (lines 33-35) to wrap the buttons in a `results-actions` container and add the export button:
  ```html
  <div class="results-header">
    <h2>Query Results</h2>
    <div class="results-actions">
      <button id="export-results" class="download-results-button" title="Export as CSV" style="display: none;">
        <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
        CSV
      </button>
      <button id="toggle-results" class="toggle-button">Hide</button>
    </div>
  </div>
  ```
- In `displayResults()` in `main.ts`:
  - Store the response: `lastQueryResponse = response;`
  - Get the `export-results` button by ID
  - Show it (`style.display = 'inline-flex'`) when results are available (no error and `response.results.length > 0`), hide it otherwise
  - Add click handler that calls `api.exportQueryResults({ results: lastQueryResponse.results, columns: lastQueryResponse.columns })` then passes the blob to `downloadBlob(blob, 'query_results.csv')`

### Step 10: Add CSS styles for download buttons
- In `app/client/src/style.css`, add after the `.remove-table-button:hover` rule (after line 334):
  ```css
  .table-actions {
    display: flex;
    align-items: center;
    gap: 0.25rem;
  }

  .download-table-button {
    background: none;
    border: none;
    font-size: 1rem;
    color: var(--text-secondary);
    cursor: pointer;
    width: 2rem;
    height: 2rem;
    display: flex;
    align-items: center;
    justify-content: center;
    border-radius: 4px;
    transition: all 0.2s;
  }

  .download-table-button:hover {
    background: rgba(102, 126, 234, 0.1);
    color: var(--primary-color);
  }

  .results-actions {
    display: flex;
    align-items: center;
    gap: 0.5rem;
  }

  .download-results-button {
    display: inline-flex;
    align-items: center;
    gap: 0.375rem;
    padding: 0.5rem 1rem;
    font-size: 0.875rem;
    font-weight: 500;
    background: white;
    color: var(--primary-color);
    border: 1px solid var(--primary-color);
    border-radius: 8px;
    cursor: pointer;
    transition: all 0.2s;
  }

  .download-results-button:hover {
    background: var(--primary-color);
    color: white;
  }
  ```

### Step 11: Update README with new endpoints
- In `README.md`, add the two new endpoints to the API Endpoints section (after line 129):
  - `GET /api/table/{table_name}/export` - Export table as CSV file
  - `POST /api/query/export` - Export query results as CSV file

### Step 12: Write backend tests
- Create `app/server/tests/test_export.py` with tests for both export endpoints:
  - Use `TestClient` from `fastapi.testclient` with the app from `server.py`
  - Set up a test fixture that creates a temporary SQLite database with sample data (follow the pattern in existing test files)
  - `test_export_table_success` — Verify response is 200, content-type is `text/csv`, CSV content has correct headers and row data
  - `test_export_table_not_found` — Verify 404 when table name does not exist
  - `test_export_table_invalid_name` — Verify 400 for table name containing SQL injection characters (e.g., `users; DROP TABLE`)
  - `test_export_results_success` — POST with valid results/columns body, verify 200, CSV content matches input data
  - `test_export_results_empty` — POST with empty results list, verify only CSV header row is returned

### Step 13: Run Validation Commands
- Execute all validation commands listed in the Validation Commands section below to confirm zero regressions

## Testing Strategy
### Unit Tests
- `test_export_table_success`: Create a table in a test DB, call `GET /api/table/{table_name}/export`, assert `text/csv` content-type, assert CSV headers match table columns, assert row data is correct
- `test_export_table_not_found`: Call endpoint with a non-existent table name, assert HTTP 404
- `test_export_table_invalid_name`: Call endpoint with a name like `users; DROP TABLE`, assert HTTP 400
- `test_export_results_success`: POST `{"results": [{"id": 1, "name": "Alice"}], "columns": ["id", "name"]}`, assert CSV output is `id,name\r\n1,Alice\r\n`
- `test_export_results_empty`: POST `{"results": [], "columns": ["id", "name"]}`, assert CSV output is `id,name\r\n`

### Edge Cases
- Empty results export: returns only the header row, no error
- Table with special characters in column names: CSV correctly quotes them
- Very large tables: `StreamingResponse` keeps memory usage reasonable
- Table name with valid underscores/numbers: passes `validate_identifier()` check
- `filename` field in `ExportResultsRequest` with spaces: spaces are replaced with underscores
- Missing `filename` field: defaults to `"query_results"`
- Query results with `null` values: CSV writer handles them correctly (writes empty string)
- Results download button hidden when no results or when query errors

## Acceptance Criteria
- `GET /api/table/{table_name}/export` returns a valid CSV file containing all rows for the given table
- `POST /api/query/export` returns a valid CSV file matching the provided results and columns
- Both endpoints return `Content-Disposition: attachment; filename=*.csv` header
- Both endpoints return proper HTTP error codes for invalid input (400 for invalid table names, 404 for non-existent tables)
- A download button (inline SVG download icon) appears directly to the left of the '×' button on each table card in the Available Tables section
- A download button (SVG icon + "CSV" label) appears directly to the left of the 'Hide' button in the Query Results header when results are displayed
- Clicking the table download button triggers a browser file download named `{table_name}.csv`
- Clicking the results download button triggers a browser file download named `query_results.csv`
- All existing server tests pass with zero regressions (`uv run pytest`)
- TypeScript compiles with zero errors (`bun tsc --noEmit`)
- Frontend builds successfully (`bun run build`)

## Validation Commands
Execute every command to validate the feature works correctly with zero regressions.

- `cd app/server && uv run pytest` - Run server tests to validate the feature works with zero regressions
- `cd app/client && bun tsc --noEmit` - Run frontend TypeScript check to validate the feature works with zero regressions
- `cd app/client && bun run build` - Run frontend build to validate the feature works with zero regressions
- Read `.claude/commands/test_e2e.md`, then read and execute `.claude/commands/e2e/test_csv_export.md` to validate this functionality works end-to-end

## Notes
- No new libraries need to be installed. `csv` and `io` are Python stdlib; `StreamingResponse` is already part of FastAPI (via Starlette).
- The `execute_sql_safely()` function already securely handles `SELECT *` queries via `validate_sql_query()`. For the table export endpoint, the table name is validated by `validate_identifier()` before being used, consistent with how `delete_table` works in `server.py` (lines 270–305).
- Using the built-in `csv` + `io.StringIO` modules rather than pandas for CSV generation keeps the export endpoints lightweight — no DataFrame overhead for simple serialization.
- The `StreamingResponse` with `iter([output.getvalue()])` pattern is appropriate for small-to-medium tables. For very large datasets, a future improvement could use a row-by-row generator to stream incrementally.
- The frontend `downloadBlob()` pattern (create `<a>`, set `href` to Object URL, click, revoke) is the standard cross-browser approach for programmatic file downloads and requires no additional libraries.
- The SVG download icon is the standard "download" icon from the Feather icon set — inlined as SVG in the button's `innerHTML`, so no icon library import is required. This is consistent with the existing codebase pattern of using HTML entities and inline content for icons.
- For the query results export, we send the already-fetched results from the client to the server for CSV generation rather than re-executing the query. This avoids potential inconsistencies if the database has changed between the original query and the export request.
