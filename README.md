# MusicHub — Native Android (Java)

Native Android music player project using Java, AndroidX and Media3/ExoPlayer. Build in GitHub Actions; Android Studio is not required on your computer.

## Included
- Media3 playback service with background playback for supported local files and direct audio-stream URLs.
- Foreground media notification and lock-screen transport controls.
- Queue playback, previous/next, play/pause, shuffle and repeat.
- Scan device music, add direct audio URLs, local library, favourites, history and playlists.
- YouTube Data API v3 catalog search; results open in the official YouTube app/site.
- Purple/black theme and custom adaptive launcher icon.
- GitHub Actions debug APK workflow.

## Build with GitHub
1. Extract this ZIP.
2. Create a GitHub repository.
3. Upload the contents of the `MusicHub-Java` folder to the repository root (not the ZIP as a nested file).
4. Open Actions → Build MusicHub APK → Run workflow.
5. Download the `MusicHub-APK` artifact and extract `app-debug.apk`.
6. Install on your Android phone and grant audio/notification permissions.

## Audio sources
Use direct accessible audio file/stream URLs (not normal webpage URLs). The server must allow access and provide a format supported by Media3. YouTube search uses a restricted YouTube Data API v3 key saved in Settings. Results open in YouTube; this app does not extract YouTube audio or bypass its playback restrictions.

## Notes
This source has not been compiled or device-tested in this environment; GitHub Actions is the compilation check. APK size varies by dependency packaging and device ABI; an exact 20 MB size is not guaranteed. This is a personal project, not an official Spotify client and does not use Spotify branding/assets.
