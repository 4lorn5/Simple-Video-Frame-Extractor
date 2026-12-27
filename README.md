# Simple Video Frame Extractor
Simple Video Frame Extractor is a simple, standalone .HTML single video frame extractor. While there are already a number of similar, more extensive services online, I wanted something that focused on local usage and portability, especially after being stuck through several power outages without Internet access.

# Features

- Load .mp4 files (.m4a and .m4b also supported)
- Extract any single frame from a loaded .mp4 file - first, last or any frame in between
- Alternatively, extract any single frame from multiple .mp4 files loaded
- Show/Hide Preview of videos directly on the .HTML (Play, Pause, Volume and Full Screen controls)
- No separate files, libraries or server required
- Videos are processed in the browser and aren't uploaded anywhere
- Light and Dark Mode included
- Extracted frames retain the original .mp4 filename, appending the frame number at the end, for easy categorization (ie., [videoname]-1, [videoname]-23, etc.)
- HTML (run a lightweight, portable file without external dependencies; or use directly online)

# Running the Simple Video Frame Extractor
- HTML: Just save the page as an .HTML file and double-click from your local folder; it will open in your default browser.
- Online: The editor is live at: https://4lorn5.github.io/Simple-Video-Frame-Extractor/

# Notes
Frame numbers are counted from frames delivered to the browser during playback; browsers may skip frames, so the count may not always match the video's exact source-frame number.

# Update (19.12.2026)
- Replaced the Light and Dark Mode icons with .SVGs.

# Update (27.12.2026)
- Prevent clearing or removing of files during extraction, which could lead to files being skipped or the wrong one to be processed;
- Video preloads are now set to "none" to alleviate multiple file loading;
- Usability improvements (keyboard activation in the "Choose video" area, and progress bar updated)
