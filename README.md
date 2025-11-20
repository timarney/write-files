# File Lock Test - CSV Writer

A demonstration of file locking behavior using the File System Access API. This tool writes CSV data with configurable row counts and random delays to test file lock detection.

## Features

- 📁 Select any directory using the File System Access API
- 📝 Create and write CSV files with customizable row counts
- ⏱️ Random delays (0-3 seconds) between row writes to simulate real-world operations
- 🔒 Test file locking behavior when files are open in other applications
- 📊 Real-time logging of all operations

## Demo

[Live Demo](https://file-lock-test.pages.dev)

## Requirements

- Chrome, Edge, or another Chromium-based browser (desktop only)
- Must be served over HTTPS or localhost
- File System Access API support

## Local Development

```bash
# Install dependencies
npm install

# Start local server with live reload
npm start
```

The app will open automatically at `http://localhost:8080`

## Usage

1. Click "Select Directory" to choose a folder
2. Click "Create & Write Test File" to create a CSV file with a header row
3. Adjust the "Number of rows to write" input (default: 209)
4. Click "Try Writing" to write CSV data with random delays
5. **Test file locking**: Open the CSV file in Excel or another application, then try writing again

## How It Works

The application uses the [File System Access API](https://developer.mozilla.org/en-US/docs/Web/API/File_System_Access_API) to:
- Request permission to read/write to a directory
- Create writable file streams
- Detect when files are locked by other applications
- Handle `NoModificationAllowedError` when writes fail

## CSV Format

```csv
ID,Name,Email,Timestamp,Random Value
1,User1,user1@example.com,2025-11-20T12:00:00.000Z,0.1234
2,User2,user2@example.com,2025-11-20T12:00:03.000Z,0.5678
...
```

## Deployment

Deploy to Cloudflare Pages:

```bash
npm run deploy
```

## License

MIT
