# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a custom Cosmos marketplace repository. It provides a collection of self-hosted applications that can be deployed through Cosmos Server. The marketplace uses GitHub Pages to serve application metadata and configurations.

## Architecture

### Directory Structure

- `servapps/` - Contains all application definitions
  - Each app has its own directory (e.g., `servapps/InfluxDB/`)
  - Required files per app:
    - `description.json` - App metadata (name, description, tags, repository, etc.)
    - `cosmos-compose.json` or `docker-compose.yml` - Container configuration
    - `icon.png` - App icon image
    - `screenshots/` - Directory for app screenshots (optional)
    - `artefacts/` - Additional files needed by the app (optional)

### Build Process

The `index.js` script automatically generates marketplace JSON files:
- Scans all directories in `servapps/`
- Reads each app's `description.json`
- Adds metadata like screenshots, icon URLs, and compose file locations
- Outputs `servapps.json` and `index.json` for consumption by Cosmos

### Configuration

`config.json` defines:
- `pageUrl` - GitHub Pages URL where the marketplace is hosted
- `marketIndexUrl` - Direct URL to the generated `servapps.json`
- `servappsFolder` - Directory containing app definitions (default: "servapps")

## Common Commands

### Build the marketplace JSON files
```bash
node index.js
```

### Add a new app
1. Create directory: `servapps/[AppName]/`
2. Add `description.json` with app metadata
3. Add `cosmos-compose.json` or `docker-compose.yml`
4. Add `icon.png` (app icon)
5. Optionally add screenshots to `screenshots/` directory

### Deploy
The repository uses GitHub Actions and GitHub Pages. Push to the main branch triggers automatic deployment.

## App Configuration Format

### description.json
```json
{
  "name": "AppName",
  "description": "Short description",
  "longDescription": "<p>Detailed HTML description</p>",
  "tags": ["tag1", "tag2"],
  "repository": "https://github.com/...",
  "image": "https://hub.docker.com/...",
  "supported_architectures": ["amd64", "arm64"]
}
```

### cosmos-compose.json
Uses Cosmos-specific docker-compose format with variables like `{ServiceName}` and `{Context.*}` for dynamic configuration. Includes routing, labels, volumes, and environment variables.
