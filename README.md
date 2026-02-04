# Clarity Recording Automation

Automate downloading Microsoft Clarity session recordings using headless browser technology with Google Drive storage.

## Overview

Microsoft Clarity doesn't provide native video export for session recordings. This tool automates browser-based screen capture of Clarity recording playback.

### Architecture

```
[Trigger] → [Fetch Sessions] → [Browserless.io] → [Save/Upload]
     ↓            ↓                  ↓                 ↓
  Manual/     Clarity API      Record Video      Google Drive
  Scheduled                    Playback            or Local
```

### Stack

- **Microsoft Clarity** - Session recordings API
- **Browserless.io** - Managed headless Chrome (~$40/month)
- **Google Drive** - Cloud storage (optional)
- **Node.js** - Runtime environment

## Prerequisites

1. **Microsoft Clarity Account** with Data Export API enabled
2. **Browserless.io Account** (or self-hosted Playwright)
3. **Google Cloud Project** with Drive API enabled (for cloud upload)
4. **Node.js 18+**

## Quick Start

### 1. Clone and Install

```bash
cd "Ralph Loop"
npm install
```

### 2. Configure Environment

Copy `.env.example` to `.env` and fill in your credentials:

```bash
cp .env.example .env
```

### 3. Generate Clarity API Token

1. Go to your Clarity project
2. Navigate to **Settings** → **Data Export**
3. Click **Generate new API token**
4. Copy the token to `.env` as `CLARITY_API_TOKEN`
5. Copy your Project ID to `CLARITY_PROJECT_ID`

### 4. Get Browserless.io API Key

1. Sign up at [browserless.io](https://browserless.io)
2. Copy your API key from the dashboard
3. Add to `.env` as `BROWSERLESS_API_KEY`

### 5. Test Connections

```bash
npm run test:clarity
npm run test:browserless
```

### 6. (Optional) Setup Google Drive

```bash
npm run auth:google
```

Follow the prompts to authorize Google Drive access.

### 7. Capture Recordings

```bash
# Capture latest recording (saves locally)
npm run capture:single

# Capture with upload to Google Drive
npm run capture:single -- --upload

# Batch capture last 10 recordings
npm run capture:batch -- --count 10

# Batch capture with date range and upload
npm run capture:batch -- --start 2025-01-15 --end 2025-01-19 --upload
```

## Configuration Reference

| Variable | Required | Description |
|----------|----------|-------------|
| `CLARITY_PROJECT_ID` | Yes | Your Clarity project ID |
| `CLARITY_API_TOKEN` | Yes | Data Export API token |
| `BROWSERLESS_API_KEY` | Yes | Browserless.io API key |
| `BROWSERLESS_ENDPOINT` | No | Custom endpoint (default: production-sfo) |
| `GOOGLE_CLIENT_ID` | For upload | OAuth2 client ID |
| `GOOGLE_CLIENT_SECRET` | For upload | OAuth2 client secret |
| `GOOGLE_DRIVE_FOLDER_ID` | No | Target folder ID in Google Drive |
| `MAX_RECORDINGS_PER_BATCH` | No | Max recordings per batch (default: 100) |
| `RECORDING_TIMEOUT_MINUTES` | No | Max recording duration (default: 35) |
| `RETRY_ATTEMPTS` | No | Retry count for failed captures (default: 3) |

## API Usage

### Fetch Session Recordings

```javascript
import { fetchSessionRecordings } from './src/clarity-api.js';

const recordings = await fetchSessionRecordings({
  startDate: new Date('2025-01-15'),
  endDate: new Date('2025-01-19'),
  count: 50,
});

recordings.forEach(rec => {
  console.log(rec.playbackUrl);
  console.log(rec.sessionId);
  console.log(rec.totalDuration);
});
```

### Capture Single Recording

```javascript
import { captureSingleRecording } from './src/capture-single.js';

const result = await captureSingleRecording({
  url: 'https://clarity.microsoft.com/player/...',
  uploadToGdrive: true,
});
```

### Batch Capture

```javascript
import { captureBatch } from './src/capture-batch.js';

const results = await captureBatch({
  maxCount: 20,
  uploadToGdrive: true,
});

console.log(`Captured ${results.success}/${results.total} recordings`);
```

## n8n Integration

Export the workflow JSONs from `/workflows` to import into n8n:

- `manual-trigger.json` - Webhook-triggered batch capture
- `scheduled-trigger.json` - Daily/weekly automated capture

## Troubleshooting

### "No recordings found"

- Check your date range - recordings are only available for a limited time
- Verify your Clarity project has session recordings enabled
- Ensure your API token has the correct scope

### "Browserless connection failed"

- Verify your API key is correct
- Check if you've exceeded your tier limits
- Try the alternative endpoint: `https://chrome.browserless.io`

### "Google Drive upload failed"

- Run `npm run auth:google` to refresh authorization
- Check if the target folder exists and you have write access
- Verify OAuth credentials are correct

### Recording quality issues

- Increase the recording timeout in `.env`
- Ensure the Clarity recording fully loads before capture
- Check Browserless tier supports video recording

## Project Structure

```
/
├── src/
│   ├── index.js           # Main exports
│   ├── config.js          # Configuration loader
│   ├── clarity-api.js     # Clarity API client
│   ├── browserless.js     # Browserless.io client
│   ├── google-drive.js    # Google Drive client
│   ├── capture-single.js  # Single capture CLI
│   └── capture-batch.js   # Batch capture CLI
├── scripts/
│   ├── test-clarity-api.js
│   ├── test-browserless.js
│   └── auth-google.js
├── workflows/             # n8n workflow exports
├── config/                # Runtime config (tokens)
├── recordings/            # Local output directory
├── .env                   # Environment configuration
└── package.json
```

## License

MIT
