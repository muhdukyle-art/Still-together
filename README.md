# Still — Photo Booth
Original single-person photobooth. No Firebase, database or npm packages are required.

## Open in Visual Studio Code
1. Extract this ZIP file.
2. In VS Code, select File > Open Folder and choose the still-photobooth folder.
3. Right-click index.html and choose Open with Live Server (install the Live Server extension first if necessary).
4. Allow camera access when prompted.

You can also run `python -m http.server 5500` in this folder and open http://localhost:5500.

The complete HTML, CSS and JavaScript are contained in index.html. You can edit the code directly.
For hosting, upload index.html to a static HTTPS host such as GitHub Pages. Camera access requires a secure context (HTTPS or localhost). 

Choose a layout, timer and filter, enable your camera, or add existing photographs. Customize the frame and caption, then download the PNG strip. All image processing occurs on your device.

## Stop camera
Click **Stop camera** beside the photo counter to release the webcam. Any active countdown is cancelled, but captured photos remain available to download. Use Enable camera to restart.
