# Mobile redesign v1 — ONDA (working name)

Status: concept for review. Not a release or a change to the playback engine.

## Design direction
An editorial, audio-first interface. Dark charcoal #101211, surface #1C201F, warm neutral #F4F2ED, secondary #A7ACA7, coral orange #FF784F for selected/primary states. Light theme later with equivalent semantic colors. Device-native sans typography, display 34sp/40sp semibold, titles 22sp/28sp semibold, station names 16sp/22sp medium, supporting text 13sp/18sp. Use a 4/8dp spacing scale, 20dp outer padding, minimum 48dp touch targets, 14–18dp corners and no excessive visual effects. Respect system font scaling and validate contrast, keyboard/D-pad focus and TalkBack.

## Information architecture
- Explore: search, country/genre filters, curated stations, concise station rows with logo and title. Keep all existing filters and sorting accessible.
- Library: saved stations, recently played, recordings and schedules remain available.
- Player: a persistent compact player that opens to a larger, clear listening screen. Station artwork, name, actual playback state, track metadata where available, play/pause, volume, favorites; timer, equalizer, history and recording in secondary controls. Live streams have no fake seek bar or duration.
- Settings: keep existing theme, language, sync, import/export and advanced settings available.

## Native implementation map (audited against current main)
- ui/mobile/screens/home/layout/CompactHomeLayout.kt: replace crowded scrollable tabs with simpler hierarchy; preserve pager state and recordings indicator.
- ui/mobile/screens/home/tabs/browse/BrowseTab.kt: retain BrowseViewModel, paging, filters, library state and playback callback; redesign visual framing.
- ui/mobile/screens/home/components/StationCard.kt and StationListCard.kt: avoid cropping station logos; improve readable titles and consistent metadata; preserve contextual actions and recording state.
- ui/mobile/screens/player/StationPlayerContent.kt: retain session, mini-player, grid engine, customizable layouts and callbacks; design a calm default layout before changing advanced widgets.
- ui/shared/theme/Theme.kt and Type.kt: introduce mobile-specific semantic tokens without breaking user palette preferences or TV theme. TvTheme also uses shared Typography, so keep mobile changes scoped.
- Preserve Radio Browser, playback services, background media controls, database, sync and all licensed attribution. Android TV and Auto UI remain unchanged during mobile v1.

## Test checklist
Build the FOSS debug APK; verify fresh install alongside the original with distinct application ID; validate search, library, streaming and error/reconnect states, background playback, font scaling, small screens and landscape; run existing tests. No music or actual live streams are included in the visual concept.
