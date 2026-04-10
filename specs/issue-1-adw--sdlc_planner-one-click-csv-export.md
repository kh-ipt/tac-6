# Feature: One-Click CSV Export for Tables and Query Results

## Metadata
issue_number: `1`
adw_id: ``
issue_json: `{"number":1,"title":"Once click table exports","body":"Using adw_plan_build_review add once click table exports and one click result export feature to get results as csv files.\n\nCrate two new endpoints to support these features. One exporting tables, one exporting query results.\n\nPlace a download button directly to the left of the 'x' icon for available tables.\nPlace a download button directly to the left of the 'hide' button for query results.\n\nUse the appropriate download icon."}`

## Feature Description
This feature adds one-click CSV export functionality to the Natural Language SQL Interface. Users can export any loaded table or the current query results as a CSV file with a single click. Two new backend endpoints provide the data as downloadable CSV responses. On the frontend, a download button is placed directly to the left of the '×' (remove) button on each table card in the Available Tables section, and directly to the left of the 'Hide' button in the Query Results section.

## User Story
As a data analyst using the Natural Language SQL Interface  
I want to download table data and query results as CSV files with a single click  
So that I can export data for use in spreadsheet tools or further analysis without manually copying results

## Problem Statement
Currently there is no way to export data from the application. Users can query and view data in the browser but cannot download it for use outside the application. This creates friction for common workflows where users want to share or further analyze their query results.

## Solution Statement
Add two new FastAPI endpoints (`GET /api/export-table/{table_name}` and `POST /api/export-results`) that generate and return CSV files. On the frontend, add a download button (using a download SVG icon) to the left of each relevant action button (the '×' for tables, the 'Hide' for results). Clicking the button fetches the CSV blob and triggers a browser file download.

## Relevant Files
Use these files to implement the feature:

- `app/server/server.py` - Add two new export endpoints; import `StreamingResponse`, `io`, `csv` modules
- `app/server/core/data_models.py` - Add `ExportResultsRequest` Pydantic model for the results export endpoint
- `app/server/core/sql_security.py` - Already provides `validate_identifier()` and `check_table_exists()` — use these in the export-table endpoint for security
- `app/server/core/sql_processor.py` - Already provides `execute_sql_safely()` — use this to fetch all rows for table export
- `app/client/index.html` - No changes needed; download buttons are created dynamically in JS
- `app/client/src/main.ts` - Modify `displayTables()` to add a download button left of '×'; modify `displayResults()` to add a download button left of 'Hide'; add module-level `currentResults` state; add `downloadBlob()` helper
- `app/client/src/api/client.ts` - Add `exportTable(tableName)` and `exportResults(results, columns, filename)` methods that return a `Blob`
- `app/client/src/types.d.ts` - Add `ExportResultsRequest` TypeScript interface
- `app/client/src/style.css` - Add `.download-table-button` CSS style (mirrors `.remove-table-button` with a download-specific hover color) and `.download-results-button` style
- Read `.claude/commands/test_e2e.md` and `.claude/commands/e2e/test_basic_query.md` to understand how to create E2E test files

### New Files
- `app/server/tests/test_export.py` - Backend unit tests for both export endpoints
- `.claude/commands/e2e/test_one_click_csv_export.md` - E2E test to validate the one-click download feature end-to-end

## Implementation Plan
### Phase 1: Foundation
Add the `ExportResultsRequest` Pydantic model to `core/data_models.py` and the matching TypeScript interface to `types.d.ts` so both sides share a contract. Import `io`, `csv`, and `StreamingResponse` in `server.py`.

### Phase 2: Core Implementation
Implement the two new backend endpoints in `server.py`. The table export endpoint validates the table name, fetches all rows, and streams them as CSV. The results export endpoint accepts a JSON body with results and columns and streams them as CSV. Add corresponding API client methods in `client.ts` that fetch and return the response as a `Blob`.

### Phase 3: Integration
Wire up the download buttons in the frontend. In `displayTables()` add a download button immediately before the remove button in each table card header. In `displayResults()` store the current results in a module-level variable and add a download button immediately before the 'Hide' toggle button. Add a shared `downloadBlob()` helper that creates a temporary `<a>` element to trigger the browser download. Style both buttons in `style.css`.

## Step by Step Tasks
IMPORTANT: Execute every step in order, top to bottom.

### Step 1: Create E2E test file
- Read `.claude/commands/test_e2e.md` and `.claude/commands/e2e/test_basic_query.md` to understand the E2E test format
- Create `.claude/commands/e2e/test_one_click_csv_export.md` with the following test steps:
  1. Navigate to the Application URL
  2. Take a screenshot of the initial state
  3. Click "Upload Data" and select the "Users Data" sample to load test data
  4. Wait for the Available Tables section to show the `users` table
  5. **Verify** a download button (⬇ icon) appears to the left of the '×' button on the `users` table card
  6. Take a screenshot showing the download button on the table card
  7. Click the download button on the `users` table card
  8. **Verify** a CSV file named `users.csv` was downloaded (check browser downloads or file system)
  9. Enter the query "Show me all users" and click Query
  10. Wait for query results to appear
  11. **Verify** a download button (⬇ icon) appears to the left of the 'Hide' button in the Query Results header
  12. Take a screenshot showing the download button in the results header
  13. Click the download button in the Query Results header
  14. **Verify** a CSV file named `query_results.csv` was downloaded
  15. Take a screenshot of the final state
  - Success Criteria: Both download buttons are visible, both CSV downloads are triggered without errors

### Step 2: Add `ExportResultsRequest` to backend data models
- In `app/server/core/data_models.py`, add the following Pydantic model after the `QueryResponse` class:
  ```python
  class ExportResultsRequest(BaseModel):
      results: List[Dict[str, Any]]
      columns: List[str]
      filename: str = "query_results"
  ```

### Step 3: Add TypeScript interface for export request
- In `app/client/src/types.d.ts`, add the `ExportResultsRequest` interface after the `QueryResponse` interface:
  ```typescript
  interface ExportResultsRequest {
    results: Record<string, any>[];
    columns: string[];
    filename?: string;
  }
  ```

### Step 4: Implement the two export endpoints in `server.py`
- Add `import io` and `import csv` to the top-level imports in `app/server/server.py`
- Add `from fastapi.responses import StreamingResponse` to imports
- Add `ExportResultsRequest` to the `from core.data_models import (...)` block
- Implement `GET /api/export-table/{table_name}` endpoint:
  ```python
  @app.get("/api/export-table/{table_name}")
  async def export_table(table_name: str):
      """Export all rows of a table as a CSV file"""
      try:
          try:
              validate_identifier(table_name, "table")
          except SQLSecurityError as e:
              raise HTTPException(400, str(e))

          conn = sqlite3.connect("db/database.db")
          if not check_table_exists(conn, table_name):
              conn.close()
              raise HTTPException(404, f"Table '{table_name}' not found")
          conn.close()

          result = execute_sql_safely(f"SELECT * FROM [{table_name}]")
          if result['error']:
              raise HTTPException(500, result['error'])

          output = io.StringIO()
          writer = csv.DictWriter(output, fieldnames=result['columns'])
          writer.writeheader()
          writer.writerows(result['results'])
          output.seek(0)

          logger.info(f"[SUCCESS] Table export: {table_name}, rows={len(result['results'])}")
          return StreamingResponse(
              iter([output.getvalue()]),
              media_type="text/csv",
              headers={"Content-Disposition": f"attachment; filename={table_name}.csv"}
          )
      except HTTPException:
          raise
      except Exception as e:
          logger.error(f"[ERROR] Table export failed: {str(e)}")
          logger.error(f"[ERROR] Full traceback:\n{traceback.format_exc()}")
          raise HTTPException(500, f"Error exporting table: {str(e)}")
  ```
- Implement `POST /api/export-results` endpoint:
  ```python
  @app.post("/api/export-results")
  async def export_results(request: ExportResultsRequest):
      """Export query results as a CSV file"""
      try:
          output = io.StringIO()
          writer = csv.DictWriter(output, fieldnames=request.columns, extrasaction='ignore')
          writer.writeheader()
          writer.writerows(request.results)
          output.seek(0)

          safe_filename = request.filename.replace(" ", "_") or "query_results"
          logger.info(f"[SUCCESS] Results export: rows={len(request.results)}, filename={safe_filename}")
          return StreamingResponse(
              iter([output.getvalue()]),
              media_type="text/csv",
              headers={"Content-Disposition": f"attachment; filename={safe_filename}.csv"}
          )
      except Exception as e:
          logger.error(f"[ERROR] Results export failed: {str(e)}")
          logger.error(f"[ERROR] Full traceback:\n{traceback.format_exc()}")
          raise HTTPException(500, f"Error exporting results: {str(e)}")
  ```

### Step 5: Add export API methods to the frontend API client
- In `app/client/src/api/client.ts`, add two new methods to the `api` object after `generateRandomQuery`:
  ```typescript
  // Export table as CSV blob
  async exportTable(tableName: string): Promise<Blob> {
    const url = `${API_BASE_URL}/export-table/${encodeURIComponent(tableName)}`;
    const response = await fetch(url);
    if (!response.ok) throw new Error(`HTTP error! status: ${response.status}`);
    return response.blob();
  },

  // Export query results as CSV blob
  async exportResults(request: ExportResultsRequest): Promise<Blob> {
    const url = `${API_BASE_URL}/export-results`;
    const response = await fetch(url, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(request)
    });
    if (!response.ok) throw new Error(`HTTP error! status: ${response.status}`);
    return response.blob();
  }
  ```

### Step 6: Add module-level results state and download helper to `main.ts`
- In `app/client/src/main.ts`, add a module-level variable after the `// Global state` comment:
  ```typescript
  let currentQueryResults: { results: Record<string, any>[], columns: string[], filename: string } | null = null;
  ```
- Add a `downloadBlob()` helper function (add near the top utility functions):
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

### Step 7: Add download button to each table card in `displayTables()`
- In `app/client/src/main.ts`, inside `displayTables()`, add a download button immediately before `removeButton` is appended to `tableHeader`:
  ```typescript
  const downloadButton = document.createElement('button');
  downloadButton.className = 'download-table-button';
  downloadButton.title = 'Download as CSV';
  downloadButton.innerHTML = '<svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>';
  downloadButton.onclick = async () => {
    try {
      const blob = await api.exportTable(table.name);
      downloadBlob(blob, `${table.name}.csv`);
    } catch (error) {
      displayError(error instanceof Error ? error.message : 'Export failed');
    }
  };

  const buttonsContainer = document.createElement('div');
  buttonsContainer.style.display = 'flex';
  buttonsContainer.style.alignItems = 'center';
  buttonsContainer.style.gap = '0.25rem';
  buttonsContainer.appendChild(downloadButton);
  buttonsContainer.appendChild(removeButton);

  tableHeader.appendChild(tableLeft);
  tableHeader.appendChild(buttonsContainer);
  ```
  - Remove the existing `tableHeader.appendChild(tableLeft)` and `tableHeader.appendChild(removeButton)` lines and replace with the above block

### Step 8: Add download button to the results header in `displayResults()`
- In `app/client/src/main.ts`, inside `displayResults()`:
  - Store current results in the module-level variable before rendering:
    ```typescript
    currentQueryResults = { results: response.results, columns: response.columns, filename: 'query_results' };
    ```
  - In the `results-header` area, add a download button to the left of the toggle button. Replace the `toggleButton.addEventListener` block with code that also creates and inserts a download button:
    ```typescript
    const resultsHeader = document.querySelector('.results-header') as HTMLElement;
    
    // Remove existing download button if any
    const existingDownload = document.getElementById('download-results');
    if (existingDownload) existingDownload.remove();

    const downloadResultsButton = document.createElement('button');
    downloadResultsButton.id = 'download-results';
    downloadResultsButton.className = 'download-results-button';
    downloadResultsButton.title = 'Download as CSV';
    downloadResultsButton.innerHTML = '<svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg> CSV';
    downloadResultsButton.onclick = async () => {
      if (!currentQueryResults) return;
      try {
        const blob = await api.exportResults(currentQueryResults);
        downloadBlob(blob, `${currentQueryResults.filename}.csv`);
      } catch (error) {
        displayError(error instanceof Error ? error.message : 'Export failed');
      }
    };
    resultsHeader.insertBefore(downloadResultsButton, toggleButton);
    ```

### Step 9: Add CSS styles for download buttons
- In `app/client/src/style.css`, add after the `.remove-table-button:hover` rule:
  ```css
  .download-table-button {
    background: none;
    border: none;
    color: var(--text-secondary);
    cursor: pointer;
    width: 2rem;
    height: 2rem;
    display: flex;
    align-items: center;
    justify-content: center;
    border-radius: 4px;
    transition: all 0.2s;
    padding: 0;
  }

  .download-table-button:hover {
    background: rgba(102, 126, 234, 0.1);
    color: var(--primary-color);
  }

  .download-results-button {
    display: flex;
    align-items: center;
    gap: 0.375rem;
    padding: 0.5rem 1rem;
    font-size: 0.875rem;
    font-weight: 500;
    background: white;
    color: var(--primary-color);
    border: 2px solid var(--primary-color);
    border-radius: 8px;
    cursor: pointer;
    transition: all 0.3s;
  }

  .download-results-button:hover {
    background: var(--primary-color);
    color: white;
  }
  ```

### Step 10: Write backend tests
- Create `app/server/tests/test_export.py` with tests for both export endpoints:
  - Use `TestClient` from `fastapi.testclient`
  - Use a `pytest` fixture to set up a temporary SQLite database with sample data (similar to the pattern in `tests/test_sql_injection.py`)
  - `test_export_table_success` — verify response is 200, content-type is `text/csv`, CSV headers match table columns
  - `test_export_table_not_found` — verify 404 when table does not exist
  - `test_export_table_invalid_name` — verify 400 for table name containing SQL injection characters
  - `test_export_results_success` — POST with valid results/columns, verify 200, CSV content matches input
  - `test_export_results_empty` — POST with empty results list, verify only CSV header row is returned

### Step 11: Run Validation Commands
- Execute all validation commands listed in the Validation Commands section below

## Testing Strategy
### Unit Tests
- `test_export_table_success`: Create a table in a test DB, call the endpoint, assert `text/csv` response with correct headers and row data
- `test_export_table_not_found`: Call the endpoint with a non-existent table name, assert HTTP 404
- `test_export_table_invalid_name`: Call the endpoint with a name like `users; DROP TABLE`, assert HTTP 400
- `test_export_results_success`: POST `{"results": [{"id": 1, "name": "Alice"}], "columns": ["id", "name"]}`, assert CSV output is `id,name\r\n1,Alice\r\n`
- `test_export_results_empty`: POST `{"results": [], "columns": ["id", "name"]}`, assert CSV output is `id,name\r\n`

### Edge Cases
- Empty results export: returns only header row, no error
- Table with special characters in column names: CSV correctly quotes them
- Very large tables: `StreamingResponse` handles memory efficiently
- Table name with valid underscores/numbers: passes `validate_identifier()` check
- `filename` field in `ExportResultsRequest` with spaces: spaces are replaced with underscores

## Acceptance Criteria
- `GET /api/export-table/{table_name}` returns a valid CSV with all rows for the given table
- `POST /api/export-results` returns a valid CSV matching the provided results and columns
- Both endpoints return `Content-Disposition: attachment; filename=*.csv` header
- Both endpoints return HTTP 400 for invalid table names (injection protection)
- `GET /api/export-table/{table_name}` returns HTTP 404 for non-existent tables
- A download button (SVG download icon) appears directly to the left of the '×' button on each table card in the Available Tables section
- A download button ("⬇ CSV") appears directly to the left of the 'Hide' button in the Query Results header when results are shown
- Clicking the table download button triggers a browser file download named `{table_name}.csv`
- Clicking the results download button triggers a browser file download named `query_results.csv`
- All existing server tests pass with zero regressions
- TypeScript compiles with zero errors (`bun tsc --noEmit`)
- Frontend builds successfully (`bun run build`)

## Validation Commands
Execute every command to validate the feature works correctly with zero regressions.

- Read `.claude/commands/test_e2e.md`, then read and execute `.claude/commands/e2e/test_one_click_csv_export.md` to validate this functionality works end-to-end
- `cd app/server && uv run pytest` - Run server tests to validate the feature works with zero regressions
- `cd app/client && bun tsc --noEmit` - Run frontend TypeScript check to validate the feature works with zero regressions
- `cd app/client && bun run build` - Run frontend build to validate the feature works with zero regressions

## Notes
- The `execute_sql_safely()` function already handles `SELECT *` queries securely via `validate_sql_query()`. For the export-table endpoint, the table name is already validated by `validate_identifier()` before being used in the query string, which is consistent with how `delete_table` works in `server.py`.
- Using the built-in `csv` + `io.StringIO` modules (rather than pandas) for CSV generation keeps the export endpoints lightweight and avoids creating a DataFrame just to write a CSV.
- The `StreamingResponse` with `iter([...])` pattern is appropriate for small-to-medium tables. For very large tables a future improvement could use a generator to stream rows incrementally.
- The frontend `downloadBlob()` pattern (create `<a>`, set `href` to Object URL, click, revoke) is the standard cross-browser approach for programmatic file downloads and requires no additional libraries.
- The SVG download icon used is the standard "arrow-down-to-line" icon from the Feather icon set — no icon library import required since it is inlined as SVG.
