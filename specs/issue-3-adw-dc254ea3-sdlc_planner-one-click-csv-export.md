# Feature: One-Click CSV Export

## Metadata
issue_number: `3`
adw_id: `dc254ea3`
issue_json: `{"number":3,"title":"One click exports again","body":"Using adw_plan_build_review add once click table exports and one click result export feature to get results as csv files.\n\nCrate two new endpoints to support these features. One exporting tables, one exporting query results.\n\nPlace a download button directly to the left of the 'x' icon for available tables.\nPlace a download button directly to the left of the 'hide' button for query results.\n\nUse the appropriate download icon."}`

## Feature Description
Add one-click CSV export capabilities to the Natural Language SQL Interface application. Users will be able to export entire database tables as CSV files with a single click, as well as export query results as CSV files. Two new backend API endpoints will be created to support these features: one for exporting tables (`GET /api/export/table/{table_name}`) and one for exporting query results (`POST /api/export/results`). On the frontend, download buttons with appropriate download icons will be placed directly to the left of the existing 'x' icon on each table item, and directly to the left of the 'Hide' button in the query results header.

## User Story
As a data analyst using the Natural Language SQL Interface
I want to download tables and query results as CSV files with a single click
So that I can quickly export data for use in spreadsheets, reports, or further analysis without manual copy-pasting

## Problem Statement
Currently, users can view query results and table data within the application but have no way to export this data. Users who need to share results, import data into other tools, or keep records of query outputs must manually copy data, which is tedious, error-prone, and impractical for large datasets.

## Solution Statement
Implement two new server endpoints that generate CSV content from SQLite data and return it as downloadable files. On the client, add download buttons (using an SVG download icon) adjacent to existing UI controls: to the left of the '×' button for each table, and to the left of the 'Hide' button for query results. The table export endpoint reads all rows from a validated table and streams CSV. The results export endpoint accepts columns and results data from the last query and converts it to CSV on the server. Both return proper `Content-Disposition` headers to trigger browser downloads.

## Relevant Files
Use these files to implement the feature:

- `README.md` — Project overview, API endpoints list (update with new endpoints), project structure reference
- `app/server/server.py` — FastAPI application with all endpoint definitions. Add two new export endpoints here following the existing pattern (e.g., `delete_table`, `get_database_schema_endpoint`)
- `app/server/core/data_models.py` — Pydantic request/response models. Add `ExportResultsRequest` model here
- `app/server/core/sql_security.py` — Security utilities for identifier validation and safe query execution. Use `validate_identifier`, `check_table_exists`, and `execute_query_safely` for the table export endpoint
- `app/server/core/sql_processor.py` — SQL execution utilities. Reference for database connection patterns (`sqlite3.connect("db/database.db")`)
- `app/server/tests/` — Test directory. Add new test file for export endpoints here
- `app/client/index.html` — Main HTML template. Add download button next to the 'Hide' button in the results header (line 35)
- `app/client/src/main.ts` — Main application logic. Add download button creation in `displayTables()` (line 288 area) and `displayResults()` (line 214 area), plus download handler functions
- `app/client/src/style.css` — All CSS styles. Add styles for the new download buttons (`.download-table-button`, `.download-results-button`)
- `app/client/src/api/client.ts` — API client module. No changes needed since exports use direct `window.open()` / `fetch` + blob download rather than JSON API calls
- `app/client/src/types.d.ts` — TypeScript type definitions. No changes needed unless adding typed request helpers
- `.claude/commands/test_e2e.md` — Read this to understand how to create E2E test files
- `.claude/commands/e2e/test_basic_query.md` — Read this as an example of E2E test file format

### New Files
- `app/server/tests/test_export.py` — Unit tests for the two new export endpoints
- `.claude/commands/e2e/test_csv_export.md` — E2E test file to validate the CSV export feature works end-to-end

## Implementation Plan
### Phase 1: Foundation
Set up the backend export infrastructure. Create the Pydantic request model for results export. Implement the two new FastAPI endpoints: `GET /api/export/table/{table_name}` (reads all rows from a table and returns CSV) and `POST /api/export/results` (accepts query results data and converts to CSV). Both endpoints return `StreamingResponse` with `text/csv` content type and `Content-Disposition: attachment` headers. Use existing security patterns (`validate_identifier`, `check_table_exists`, `execute_query_safely`) for the table export endpoint.

### Phase 2: Core Implementation
On the client side, add a download SVG icon button to two locations:
1. In `displayTables()` — create a download button element and insert it directly to the left of the existing `removeButton` (the '×' icon) within each table item's header. Clicking triggers a `window.open('/api/export/table/{table_name}')` or fetch-based blob download.
2. In the results section — add a download button in the HTML directly to the left of the `#toggle-results` (Hide) button. The click handler will POST the current query results to `/api/export/results` and trigger a file download.

Add corresponding CSS styles for the download buttons that match the existing button patterns (`.remove-table-button` styling for the table download, `.toggle-button` styling for the results download).

### Phase 3: Integration
Write unit tests for both export endpoints covering success cases, empty data, invalid table names, and security validation. Create an E2E test specification to validate the full flow. Update `README.md` to document the new API endpoints. Run all validation commands to ensure zero regressions.

## Step by Step Tasks
IMPORTANT: Execute every step in order, top to bottom.

### Task 1: Create E2E test specification file
- Read `.claude/commands/test_e2e.md` and `.claude/commands/e2e/test_basic_query.md` to understand the E2E test format
- Create `.claude/commands/e2e/test_csv_export.md` with test steps that validate:
  - A download button (with download icon) appears to the left of the '×' icon for each table in the Available Tables section
  - A download button (with download icon) appears to the left of the 'Hide' button in Query Results
  - Clicking the table download button triggers a CSV file download
  - Clicking the results download button triggers a CSV file download
  - Downloaded files contain valid CSV content
- Include screenshots for each verification step

### Task 2: Add Pydantic request model for results export
- Edit `app/server/core/data_models.py`
- Add `ExportResultsRequest` model with fields:
  - `columns: List[str]` — column names for CSV header
  - `results: List[Dict[str, Any]]` — row data to export
  - `filename: Optional[str] = "query_results"` — optional custom filename

### Task 3: Implement table export endpoint
- Edit `app/server/server.py`
- Add `from fastapi.responses import StreamingResponse` to imports
- Add `import csv` and `import io` to imports
- Add `GET /api/export/table/{table_name}` endpoint:
  - Validate `table_name` using `validate_identifier(table_name, "table")`
  - Check table exists using `check_table_exists(conn, table_name)`
  - Query all rows using `execute_query_safely(conn, "SELECT * FROM {table}", identifier_params={'table': table_name})`
  - Convert results to CSV using `csv.writer` writing to a `StringIO` buffer
  - Return `StreamingResponse` with `media_type="text/csv"` and `Content-Disposition: attachment; filename="{table_name}.csv"` header
  - Handle errors (invalid table name → 400, table not found → 404, other → 500)

### Task 4: Implement query results export endpoint
- Edit `app/server/server.py`
- Import `ExportResultsRequest` from `core.data_models`
- Add `POST /api/export/results` endpoint:
  - Accept `ExportResultsRequest` body
  - Validate that `columns` and `results` are non-empty
  - Write CSV header from `columns`, then each row from `results`
  - Return `StreamingResponse` with `media_type="text/csv"` and `Content-Disposition: attachment; filename="{request.filename}.csv"` header
  - Handle errors gracefully

### Task 5: Write backend unit tests
- Create `app/server/tests/test_export.py`
- Test `GET /api/export/table/{table_name}`:
  - Success case: create a test table, export it, verify CSV content matches
  - Invalid table name: verify 400 response
  - Non-existent table: verify 404 response
  - Empty table: verify CSV with only headers
- Test `POST /api/export/results`:
  - Success case: send columns + results, verify CSV output
  - Empty results: verify CSV with only headers
  - Custom filename: verify Content-Disposition header
- Use `TestClient` from `fastapi.testclient` following existing test patterns

### Task 6: Add download button to table items in the client
- Edit `app/client/src/main.ts`
- In the `displayTables()` function, after creating the `removeButton` (around line 288):
  - Create a new `downloadButton` element with class `download-table-button`
  - Set its `innerHTML` to an SVG download icon (a downward arrow with a tray/line at bottom)
  - Set its `title` to `'Download as CSV'`
  - Set its `onclick` to trigger a download: `window.open('/api/export/table/' + encodeURIComponent(table.name))`
  - Insert the `downloadButton` into `tableHeader` before the `removeButton` (so it appears to the left of ×)
- The SVG icon should be a simple, standard download icon (arrow pointing down into a tray) sized to match the × button

### Task 7: Add download button to query results header
- Edit `app/client/index.html`
- In the `results-header` div (line 33-36), add a download button directly to the left of the `#toggle-results` button:
  ```html
  <div class="results-header-buttons">
    <button id="download-results" class="download-results-button" title="Download as CSV"><!-- SVG icon --></button>
    <button id="toggle-results" class="toggle-button">Hide</button>
  </div>
  ```
- Edit `app/client/src/main.ts`
- In the `displayResults()` function, add a click handler for `#download-results`:
  - Collect current `response.columns` and `response.results` (store in module-level variables or closure)
  - POST to `/api/export/results` with the columns and results
  - Convert the response blob to a download using `URL.createObjectURL` and a temporary anchor element
  - Use filename `query_results.csv`

### Task 8: Add CSS styles for download buttons
- Edit `app/client/src/style.css`
- Add `.download-table-button` styles matching the `.remove-table-button` pattern:
  - `background: none; border: none; cursor: pointer;`
  - Same dimensions (`width: 2rem; height: 2rem; display: flex; align-items: center; justify-content: center;`)
  - Hover effect: blue/primary tint background with primary color icon
  - SVG icon color via `color: var(--text-secondary)` and hover `color: var(--primary-color)`
- Add `.download-results-button` styles matching the `.toggle-button` pattern:
  - Similar padding, border-radius to `.toggle-button`
  - Subtle styling that fits alongside the Hide button
  - Hover effect consistent with the app's design language
- Add `.results-header-buttons` as a flex container with gap for the two buttons

### Task 9: Update README with new endpoints
- Edit `README.md`
- Add the two new endpoints to the API Endpoints section:
  - `GET /api/export/table/{table_name}` - Export table as CSV
  - `POST /api/export/results` - Export query results as CSV

### Task 10: Run validation commands
- Run all validation commands to confirm zero regressions
- Execute the E2E test to validate the feature end-to-end

## Testing Strategy
### Unit Tests
- **Table export endpoint**: Test with valid table (verify CSV headers and rows match database), invalid table name (security validation error), non-existent table (404), empty table (CSV with headers only)
- **Results export endpoint**: Test with valid columns/results (verify CSV output), empty results (headers only), custom filename (verify Content-Disposition), missing columns field (validation error)
- **Security**: Ensure table export validates identifiers and blocks SQL injection attempts in table names

### Edge Cases
- Exporting a table with special characters in column names (spaces, underscores)
- Exporting results with null values (should render as empty strings in CSV)
- Exporting results with commas, quotes, or newlines in cell values (CSV escaping)
- Exporting an empty table (should return CSV with headers only)
- Exporting with no query results displayed yet (download results button should be hidden or disabled)
- Very large tables (streaming response should handle this without memory issues)
- Table names that need URL encoding

## Acceptance Criteria
- A download button with a download icon is visible to the left of each table's '×' (remove) button in the Available Tables section
- A download button with a download icon is visible to the left of the 'Hide' button in the Query Results header
- Clicking the table download button downloads a `.csv` file named `{table_name}.csv` containing all rows from that table
- Clicking the results download button downloads a `.csv` file named `query_results.csv` containing the currently displayed query results
- CSV files have proper headers matching column names
- CSV content is properly escaped (commas, quotes, newlines in values)
- Invalid or non-existent table names return appropriate error responses (400/404)
- All existing tests pass with zero regressions
- The download buttons are styled consistently with the existing UI
- The feature works without requiring any page reload

## Validation Commands
Execute every command to validate the feature works correctly with zero regressions.

- `cd app/server && uv run pytest` - Run server tests to validate the feature works with zero regressions
- `cd app/client && bun tsc --noEmit` - Run frontend type checking to validate no TypeScript errors
- `cd app/client && bun run build` - Run frontend build to validate the feature compiles correctly
- Read `.claude/commands/test_e2e.md`, then read and execute `.claude/commands/e2e/test_csv_export.md` E2E test file to validate this functionality works

## Notes
- The table export endpoint uses `StreamingResponse` from FastAPI to efficiently handle large tables without loading everything into memory at once
- The results export endpoint receives data already in memory from the client (the same data displayed in the UI), so it converts directly to CSV without querying the database
- SVG download icons should be inline (not an icon library dependency) to keep the application lightweight and consistent with the existing approach of using HTML entities for icons
- The download for tables uses a simple `window.open()` approach since GET requests can trigger downloads natively. The results export uses `fetch` + blob approach since it requires a POST request with a JSON body
- No new dependencies are required for this feature — `csv`, `io`, and `StreamingResponse` are all available in Python/FastAPI standard library
