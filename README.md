# Face Recognition Attendance System (Client-Side)

Pure client-side face recognition attendance system using Google Gemini AI.

## Features

- 👥 **Student Management**: Add up to 80 students with photos
- 📸 **Face Recognition**: Upload classroom photos for automatic attendance
- 🤖 **AI-Powered**: Uses Google Gemini API directly from browser
- 💾 **Local Storage**: All data stored in browser (no server needed)
- 🔒 **Privacy**: No data sent to external servers except AI analysis

## Quick Start

1. **Download Files**: Save `index.html` and `style.css` to a folder
2. **Open in Browser**: Double-click `index.html` or serve with any web server
3. **Start Using**: Add students and take attendance immediately

## Usage

1. **Add Students**: Click "Manage Students" → Upload student photos with names and IDs
2. **Take Attendance**: Click "Take Attendance" → Upload classroom photo
3. **View Results**: AI analyzes faces and shows present/absent students

## Technical Details

- **Frontend Only**: No server or backend required
- **Local Storage**: Student data stored in browser localStorage
- **Direct API**: Calls Google Gemini API directly from browser
- **Base64 Images**: Photos stored as base64 strings locally

## Requirements

- Modern web browser with JavaScript enabled
- Internet connection for AI analysis
- Google Gemini API key (already included)

## File Structure

```
attendance-system/
├── index.html    # Main application
├── style.css     # Styling
└── README.md     # Documentation
```

## Browser Compatibility

- Chrome 60+
- Firefox 55+
- Safari 11+
- Edge 79+

## Data Storage

All student data is stored locally in your browser using localStorage. Data persists between sessions but is specific to each browser/device.

## Privacy & Security

- Student photos stored locally in browser only
- Only classroom photos and reference photos sent to Gemini AI for analysis
- No personal data stored on external servers
- API key included for demo purposes (consider using your own for production)

## Limitations

- Data tied to specific browser/device
- Requires internet for AI analysis
- Limited by browser storage capacity
- API rate limits may apply

## Live Demo

Simply open `index.html` in any modern web browser to start using the system immediately."# ebsilen" 
