# P1

This repository demonstrates a self-growing n8n workflow that modifies itself through the n8n REST API. The workflow definition lives in `self_modifying_workflow.json`.

## Usage

1. Import `self_modifying_workflow.json` into an n8n instance.
2. Generate an API key in n8n with permission to edit workflows.
3. Send a POST request to the workflow's **Receive Task** webhook containing JSON:
   ```json
   {
     "workflowId": "1",
     "apiKey": "YOUR_N8N_API_KEY",
     "taskCode": "return items;",
     "apiUrl": "http://localhost:5678"
   }
   ```
   - `workflowId` is the ID of the workflow to extend (usually the one imported).
   - `taskCode` is JavaScript for the new `Function` node.
   - `apiUrl` is optional and defaults to `http://localhost:5678`.
4. When invoked, the workflow retrieves the latest definition via the API, appends a new `Function` node containing `taskCode`, and updates itself using the n8n API.

Each run causes the workflow to grow by one additional node.
