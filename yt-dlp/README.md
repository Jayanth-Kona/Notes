# yt-dlp — YouTube Video Downloader

[yt-dlp](https://github.com/yt-dlp/yt-dlp) is a command-line tool that allows you to download YouTube videos and playlists directly to your PC.

## Installation

### Windows

Install `yt-dlp` and FFmpeg using [WinGet](https://learn.microsoft.com/en-us/windows/package-manager/winget/):

```bash
winget install --id yt-dlp.yt-dlp -e
winget install --id Gyan.FFmpeg.Shared -e
```

### macOS

Install `yt-dlp` and FFmpeg using [Homebrew](https://brew.sh/):

```bash
brew install yt-dlp ffmpeg
```

## Usage

### 1. Download a Single Video

Download a YouTube video in up to 1080p resolution:

```bash
yt-dlp -S "res:1080" --no-playlist "VIDEO_URL"
```

Replace `VIDEO_URL` with the actual YouTube video URL.

### 2. Download an Entire Playlist

Download all videos from a YouTube playlist:

```bash
yt-dlp -S "res:1080" "PLAYLIST_URL"
```

Replace `PLAYLIST_URL` with the actual YouTube playlist URL.

## Handling Blocked Requests

If YouTube blocks your download requests, you can use browser cookies to authenticate your requests.

### Step 1: Install a Cookies Extension

Install a browser extension that can export cookies in the `cookies.txt` format.

### Step 2: Export YouTube Cookies

1. Open YouTube in your browser.
2. Make sure you are logged in if authentication is required.
3. Click the cookies extension.
4. Export or download the cookies as `cookies.txt`.

### Step 3: Use Cookies with yt-dlp

Pass the path to your exported cookies file using the `--cookies` option:

```bash
yt-dlp --cookies "PATH_TO_COOKIES.txt" -S "res:1080" "PLAYLIST_URL"
```

Replace `PATH_TO_COOKIES.txt` with the actual path to your cookies file.

**Example (Windows):**

```bash
yt-dlp --cookies "C:\Users\YourName\Downloads\cookies.txt" -S "res:1080" "PLAYLIST_URL"
```

**Example (macOS):**

```bash
yt-dlp --cookies "/Users/YourName/Downloads/cookies.txt" -S "res:1080" "PLAYLIST_URL"
```

## Important Notes

- Make sure FFmpeg is installed and available in your system PATH.
- Keep `yt-dlp` updated to avoid compatibility issues with YouTube.
- Treat your `cookies.txt` file like a password. It may contain active login session credentials. Never share it or upload it to GitHub.
- Use downloaded content in accordance with applicable copyright laws and YouTube's terms.

## Updating yt-dlp

To update yt-dlp to the latest version:

**Windows:**

```bash
winget upgrade --id yt-dlp.yt-dlp -e
```

**macOS (Homebrew):**

```bash
brew upgrade yt-dlp
```

---

**Repository:** [yt-dlp on GitHub](https://github.com/yt-dlp/yt-dlp)