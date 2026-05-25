# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A single-file Python CLI tool that manages a restaurant knowledge base stored as JSON. It is intended to use **IBM WatsonX AI** to parse free-text restaurant descriptions into structured records, though the current `new_data_entry_process` function is a stub (it truncates the input rather than calling the LLM).

## Commands

```bash
# Install dependencies
pip install -r requirements.txt

# Run the interactive CLI
python restaurant_data_management.py
```

There is no test suite, linter configuration, or build step.

## Architecture

Everything lives in `restaurant_data_management.py`. The entry point calls `manage_restaurants()`, which runs a `while True` menu loop that reloads the full dataset from disk on every iteration.

**Data flow:**
- `load_data(file_path)` → reads `structured_restaurant_data.json` into a Python list
- Menu actions mutate the list in memory
- `save_data(file_path, backup_path, data)` → copies the current JSON to `.bak`, then overwrites the JSON

**WatsonX integration gap:** `new_data_entry_process(paragraph, itemId)` is a placeholder. The full intent is for this function to call `ibm_watsonx_ai` to extract `name`, `location`, `cuisine`, `rating`, and `description` from a free-text paragraph. The dependencies are installed but the API call is not implemented.

## Data Schema

`structured_restaurant_data.json` is a JSON array of objects:

```json
{
  "name": "string",
  "location": "string",
  "cuisine": "string",
  "rating": 4.2,
  "description": "string",
  "id": 1
}
```

**Known data issues to be aware of:**
- New record IDs are assigned as `100000 + len(data)`, which produces duplicate IDs if records were previously deleted.
- The Edit flow takes raw `input()` strings for all fields, so editing `rating` saves it as a string instead of a float.

## IBM WatsonX Credentials

The app requires credentials to use the LLM. These must be configured before calling any WatsonX API:

```python
from ibm_watsonx_ai import Credentials
credentials = Credentials(url="https://us-south.ml.cloud.ibm.com", api_key="YOUR_IBM_API_KEY")
```

Do not hard-code credentials; use environment variables or a config file excluded from git.
