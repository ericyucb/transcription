# Video Upload & Playback Application

A simple Flask backend with a modern frontend for uploading and playing videos.

## Features

- **Drag & Drop Upload**: Intuitive drag-and-drop interface for video files
- **File Validation**: Supports common video formats (MP4, AVI, MOV, WMV, FLV, WebM, MKV)
- **Progress Tracking**: Visual progress bar during upload
- **Video Playback**: Built-in HTML5 video player
- **Video Library**: List and play previously uploaded videos
- **Responsive Design**: Modern, mobile-friendly UI

## Setup

1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. Run the Flask application:
```bash
python app.py
```

3. Open your browser and navigate to `http://localhost:5001`

## Usage

1. **Upload a Video**: 
   - Drag and drop a video file onto the upload area, or
   - Click "Choose Video File" to browse and select a video

2. **Play Videos**: 
   - Once uploaded, the video will automatically start playing
   - Use the video controls to pause, seek, adjust volume, etc.
   - View and play previously uploaded videos from the list below

## File Limits

- Maximum file size: 100MB
- Supported formats: MP4, AVI, MOV, WMV, FLV, WebM, MKV

## File Structure

```
├── app.py              # Flask backend
├── templates/
│   └── index.html      # Frontend HTML
├── uploads/            # Directory for uploaded videos (created automatically)
├── requirements.txt    # Python dependencies
└── README.md          # This file
```

## API Endpoints

- `GET /` - Serves the main page
- `POST /upload` - Upload a video file
- `GET /uploads/<filename>` - Serve uploaded video files
- `GET /videos` - List all uploaded videos

## Technical Details

- **Backend**: Flask with Werkzeug for file handling
- **Frontend**: Vanilla HTML/CSS/JavaScript with modern UI
- **File Storage**: Local filesystem in `uploads/` directory
- **Security**: File type validation and secure filename handling
# transcription
