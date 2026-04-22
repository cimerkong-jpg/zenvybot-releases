# ZenvyBot Desktop

Desktop application for ZenvyDesk - Facebook automation platform built with Electron + React + TypeScript.

## Features

- ✅ Same UI/UX as web version
- ✅ Multi-page Facebook management
- ✅ localStorage persistence
- ✅ Scheduled posting
- ✅ Real-time status updates
- ✅ Offline-capable desktop app

## Tech Stack

- **Electron** - Desktop app framework
- **React 18** - UI framework
- **TypeScript** - Type safety
- **Vite** - Build tool
- **Same API** - Uses https://api.zenvydesk.site

## Development

```bash
# Install dependencies
npm install

# Run in development mode
npm run dev

# Build for production
npm run electron:build
```

## Project Structure

```
ZenvyBot/
├── electron/           # Electron main process
│   ├── main.ts        # Main process entry
│   └── preload.ts     # Preload script
├── src/               # React app (copied from web)
│   ├── App.tsx
│   ├── components/
│   ├── pages/
│   ├── hooks/
│   └── lib/
├── dist/              # Built web assets
├── dist-electron/     # Built electron files
└── release/           # Final executables
```

## Build Output

- Windows: `release/ZenvyBot Setup 1.0.0.exe`
- Portable: `release/ZenvyBot 1.0.0.exe`

## Differences from Web Version

1. **Desktop Window** - Native window controls
2. **System Tray** - Minimize to tray (future)
3. **Auto-start** - Start with Windows (future)
4. **Offline Mode** - Works without internet for UI (future)

## API Connection

Desktop app connects to the same backend as web version:
- Production: `https://api.zenvydesk.site`
- Can be changed in `src/config.ts`
