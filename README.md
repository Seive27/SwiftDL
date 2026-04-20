# SwiftDL - Fast Download Manager

A desktop download manager built with Electron, React, and Node.js that accelerates downloads by splitting files into multiple chunks and downloading them in parallel.

## Features

- **Multi-threaded Downloads**: Split files into chunks and download simultaneously using HTTP Range requests
- **Free Tier**: 8 parallel connections per download
- **Premium Tier**: 32 parallel connections per download
- **Pause/Resume**: Save progress and resume downloads from where they left off
- **Download History**: SQLite database tracks all downloads
- **Real-time Progress**: Live progress bars, speed indicators, and time estimates
- **Graceful Fallback**: Automatically falls back to single-connection download for servers that don't support Range requests

## Installation

```bash
npm install
```

## Running the App

Development mode:
```bash
npm start
```

This will start the Vite dev server and launch Electron automatically.

## Building for Production

Create a distributable package:
```bash
npm run dist
```

This will create an installer in the `dist` folder using Electron Builder.

## Project Structure

```
swiftdl/
├── electron/
│   ├── main.js              # Electron main process
│   ├── preload.js           # Preload script for IPC
│   ├── database.js          # SQLite database manager
│   ├── downloadManager.js   # Download orchestration
│   └── downloadWorker.js    # Worker thread for chunk downloads
├── src/
│   ├── components/          # React components
│   │   ├── TopBar.jsx
│   │   ├── DownloadList.jsx
│   │   ├── DownloadRow.jsx
│   │   ├── DownloadDetails.jsx
│   │   ├── StatusBar.jsx
│   │   ├── PremiumBanner.jsx
│   │   └── AddDownloadDialog.jsx
│   ├── utils/
│   │   └── formatters.js    # Utility functions
│   ├── App.jsx              # Main React app
│   ├── main.jsx             # React entry point
│   └── index.css            # Tailwind CSS
├── package.json
└── README.md
```

## How It Works

1. **URL Check**: When adding a download, the app sends a HEAD request to check file size and Range support
2. **Chunk Splitting**: If the server supports Range requests, the file is split into N equal chunks
3. **Parallel Download**: Each chunk is downloaded in a separate worker thread using HTTP Range headers
4. **Progress Tracking**: Workers report progress back to the main process via IPC
5. **Chunk Merging**: Once all chunks complete, they're merged into the final file
6. **Database Sync**: Download status and progress are saved to SQLite in real-time

## Premium Mode

To enable premium mode (32 connections), the app creates a `config.json` file in the user data directory:

```json
{
  "isPremium": true
}
```

You can toggle this manually or implement a payment system to set this flag.

## Technologies Used

- **Electron**: Desktop application framework
- **React**: UI library
- **Tailwind CSS**: Styling
- **Vite**: Build tool and dev server
- **better-sqlite3**: SQLite database
- **Node.js worker_threads**: Parallel chunk downloads
- **Electron Builder**: Application packaging

## License

MIT
