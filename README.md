# DW INSTA VIDEO DOWNLOADER 📥

A modern, full-featured Instagram video downloader that allows you to download Instagram Reels, IGTV, and video posts without watermarks in HD quality.

![DW Insta Video Downloader](https://img.shields.io/badge/DW-Insta%20Downloader-purple?style=for-the-badge)

## ✨ Features

- 🎬 **HD Quality Downloads** - Download videos in original quality
- 💧 **No Watermark** - Clean, watermark-free videos
- ⚡ **Fast & Free** - Lightning-fast downloads, completely free
- 🔒 **Safe & Secure** - No login required, privacy protected
- 📱 **Mobile Friendly** - Works on all devices
- 🎯 **All Content Types** - Reels, IGTV, and regular videos

## 🚀 Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd dw-insta-video-downloader
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Run the application**
   
   For development (runs both frontend and backend):
   ```bash
   npm run dev
   ```

   Or run separately:
   ```bash
   # Terminal 1 - Backend
   npm run server
   
   # Terminal 2 - Frontend
   npm run client
   ```

4. **Access the application**
   
   Open your browser and navigate to: `http://localhost:3000`

## 📖 How to Use

1. Open Instagram and find the video/reel you want to download
2. Copy the video URL from your browser or share menu
3. Paste the URL in the input field
4. Click "Download" button
5. Save your video without watermark

### Supported URL Formats

- Instagram Posts: `https://www.instagram.com/p/XXXXXXXXXX/`
- Instagram Reels: `https://www.instagram.com/reel/XXXXXXXXXX/`
- IGTV Videos: `https://www.instagram.com/tv/XXXXXXXXXX/`

## 🛠️ Tech Stack

### Frontend
- React 18
- Vite
- Axios
- CSS3 with modern animations

### Backend
- Node.js
- Express.js
- Cheerio (web scraping)
- Axios (HTTP requests)

## 📝 API Endpoints

### POST `/api/download`
Download Instagram video

**Request Body:**
```json
{
  "url": "https://www.instagram.com/reel/XXXXXXXXXX/"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "videoUrl": "https://...",
    "thumbnail": "https://...",
    "title": "Video Title"
  }
}
```

### GET `/api/health`
Health check endpoint

**Response:**
```json
{
  "status": "ok",
  "message": "Server is running"
}
```

## ⚠️ Important Notes

- This tool is for **personal use only**
- Please respect copyright and only download content you have permission to use
- Instagram may change their page structure, which could affect the scraper
- Some private or restricted content may not be downloadable
- The tool works best with public Instagram content

## 🔧 Troubleshooting

### Video not downloading?
- Make sure the Instagram post is public
- Verify the URL format is correct
- Check if Instagram has changed their page structure
- Try again after a few minutes

### Server errors?
- Ensure both frontend and backend servers are running
- Check if port 5000 is available
- Verify all dependencies are installed

## 📧 Contact

Developer: **DW Media**  
Email: [ab7.media@gmail.com](mailto:ab7.media@gmail.com)

## 📄 License

MIT License - feel free to use and modify for your needs.

## 🙏 Acknowledgments

- Instagram for their amazing platform
- Open source community for the tools and libraries
- Users who provided feedback and suggestions

---

**Disclaimer:** This tool is not affiliated with, authorized, maintained, sponsored or endorsed by Instagram or any of its affiliates or subsidiaries. This is an independent and unofficial project. Use at your own risk.
