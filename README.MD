# Screen Recorder Application

A web-based screen recorder application that allows users to record video from their webcam and capture screenshots with filter effects.

## Features

- Live webcam video streaming
- Video recording with download capability
- Screenshot capture functionality
- Real-time filter effects (Orange, Brown, Pink, and Transparent)
- Recording timer display

## Technologies Used

- HTML5
- CSS3
- JavaScript
- MediaRecorder API
- Canvas API

## Getting Started

1. Clone the repository
2. Open `index.html` in a modern web browser
3. Grant camera permissions when prompted

## Usage

### Video Recording

- Click the red circular button to start/stop recording
- When recording, the button will pulse and a timer will appear
- After stopping, the video will automatically download as `stream.mp4`

### Screenshot Capture

- Click the white circular button to take a screenshot
- The screenshot will automatically download as `Image.jpeg`

### Filters

Select from four different filters in the left panel:
- Orange
- Brown
- Pink
- Transparent (default)

## Browser Compatibility

This application works best in modern browsers that support:
- `MediaRecorder` API
- `getUserMedia` API
- Canvas API

## Note

Make sure to allow camera permissions for the application to work properly.