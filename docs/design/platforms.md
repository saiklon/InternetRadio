# ONDA platform builds

- FOSS APK: Android phone, Android TV leanback launcher, Android Auto projected media browser.
- Automotive APK: Android Automotive OS (API 28+), dedicated media-only manifest and no handset/TV launcher. Uses existing MediaLibraryService, system-provided browsing and playback controls, not a distracting custom UI. Existing favorites, recent, discovery and search provider shared. Host/OEM availability and store distribution are subject to vehicle support and approval; no assertion of installation on Volvo until tested.
- TV uses the ONDA palette and banner; remote focus/navigation remains native.

Build: `./gradlew assembleFossDebug assembleAutomotiveDebug`. Both preview builds are debug-signed; no Play publication or persistent signing key configured. Validate on a D-pad Android TV emulator, Android Auto Desktop Head Unit and AAOS emulator/vehicle before release.
