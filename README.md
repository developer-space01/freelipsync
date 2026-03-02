# FreeLipSync AI 🎭

**100% Free, Browser-Based Lip Syncing**
No registration. No API keys. No payments. Your files never leave your device.

## 🚀 Live Demo
[Add your deployed URL here after deployment]

## ✨ Features

- **Completely Free**: No hidden costs, no watermarks, no limits
- **Privacy First**: All processing happens locally in your browser
- **No Registration**: Use immediately without creating accounts
- **Fast Processing**: Uses your device's GPU via TensorFlow.js
- **High Quality**: MediaPipe Face Mesh detects 468 facial landmarks
- **Multiple Formats**: Supports JPG, PNG images and MP3, WAV audio

## 🛠️ Technology Stack

- **MediaPipe Face Mesh**: Google's ML solution for face tracking (468 landmarks)
- **TensorFlow.js**: Machine learning in the browser
- **WebGL**: GPU acceleration for real-time processing
- **Web Audio API**: Audio analysis and processing
- **MediaRecorder API**: Video generation and encoding

## 📱 How to Use

1. **Upload Photo**: Select a clear image with a visible face (front-facing works best)
2. **Upload Audio**: Choose an audio file with speech (MP3 or WAV)
3. **Adjust Settings**: 
   - Lip Sync Strength: Control how much the mouth moves
   - Video Quality: Choose between speed and resolution
   - Smoothing: Adjust mouth movement smoothness
4. **Generate**: Click the button and wait for processing
5. **Download**: Save your video as MP4

## 🚀 Deployment Options

### Option 1: Netlify (Recommended - Easiest)

1. Create a GitHub account at [github.com](https://github.com) (if you don't have one)
2. Create a new repository named `freelipsync`
3. Upload the `index.html` file to your repository
4. Go to [netlify.com](https://netlify.com) and sign up with GitHub
5. Click "Add new site" → "Import an existing project"
6. Select your `freelipsync` repository
7. Click "Deploy site"
8. Your site will be live in seconds!

**Alternative**: You can also drag and drop the `index.html` directly to Netlify's dashboard without using GitHub.

### Option 2: Render (Free Tier)

1. Create a GitHub repository and upload `index.html`
2. Go to [render.com](https://render.com) and sign up
3. Click "New +" → "Static Site"
4. Connect your GitHub repository
5. Build Command: Leave empty (or enter `echo "No build needed"`)
6. Publish Directory: Enter `/` (root)
7. Click "Create Static Site"
8. Wait 2-3 minutes for deployment

### Option 3: GitHub Pages (Simplest if you already use GitHub)

1. Create a repository and upload `index.html`
2. Go to Settings → Pages
3. Source: Select "Deploy from a branch"
4. Branch: Select "main" and "/ (root)"
5. Click Save
6. Your site will be live at `https://yourusername.github.io/freelipsync`

## ⚙️ Technical Details

### How It Works

1. **Face Detection**: MediaPipe detects 468 facial landmarks including detailed lip contours
2. **Audio Analysis**: Web Audio API analyzes audio frequency and amplitude in real-time
3. **Lip Generation**: TensorFlow.js processes audio data to generate corresponding mouth shapes
4. **Video Rendering**: Canvas API composites frames with manipulated lip regions
5. **Encoding**: MediaRecorder captures canvas stream and encodes to WebM/MP4

### Browser Compatibility

- Chrome/Edge: ✅ Full support (WebGL 2.0)
- Firefox: ✅ Full support
- Safari: ✅ Supported (iOS 14+)
- Opera: ✅ Supported

### Performance Tips

- Use Chrome or Edge for best GPU acceleration
- Close other heavy applications while processing
- For faster processing, select "Fast (360p)" quality
- Use shorter audio clips (under 1 minute) for best stability

## 📝 Important Notes

- **File Size Limits**: Images max 10MB, Audio max 20MB
- **Processing Time**: Depends on audio length and quality setting
- **Output Format**: WebM (plays in all modern browsers, convert to MP4 if needed)
- **Best Results**: Use front-facing photos with good lighting and clear mouth visibility

## 🔒 Privacy

This application is completely client-side:
- No data is sent to any server
- No tracking or analytics
- No cookies or local storage
- Images and audio are processed in memory only

## 🐛 Troubleshooting

**Issue**: "Processing failed" error
- **Solution**: Refresh page and try with smaller files or lower quality

**Issue**: Video won't download
- **Solution**: Check browser download permissions, try right-clicking video and "Save video as"

**Issue**: Lips not moving realistically
- **Solution**: Ensure face is clearly visible in photo, try adjusting "Lip Sync Strength" slider

## 📄 License

MIT License - Feel free to use, modify, and distribute!

## 🙏 Credits

- MediaPipe by Google
- TensorFlow.js by Google
- Tailwind CSS for styling
