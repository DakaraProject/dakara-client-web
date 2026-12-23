# Changelog

<!---
## 0.0.1 - 1970-01-01

### Added

- New stuff.

### Changed

- Changed stuff.

### Deprecated

- Deprecated stuff.

### Removed

- Removed stuff.

### Fixed

- Fixed stuff.

### Security

- Security related fix.
-->

## Unreleased

### Fixed

- Fixed missing estimated date of play of queuing entries.

## 1.10.0 - 2026-08-13

### Update notes

This release introduces a new visual style which is more more tuned, more coherent and more accessible.

### Added

- Allow to display full lyrics of a song.
- Add a return button in user edit page.
- Fonts are now bundled with the release archive.
- More versions of the Roboto fonts are now integrated, allowing to display more non-Latin characters.

### Changed

- Allow any clickable element to focus.
- Rework all colors. The client is now more accessible: it is compiliant with WCAG on almost all elements with a rating of AA.
  A better color logic is now used: any element with a clear background can be interacted with.
- The playlist info bar is now replaced by a carousel that shows the current song, the next song, and stats about the playlist.
  The carousel is automatic and can be interacted with the mouse, the mouse wheel, by swiping, and by using dedicated buttons.
  Two buttons allow to move the carousel manually.
  This makes the player box smaller.

### Fixed

- Fixed empty player token dialog if no player token exists.
- Fixed incorrect form when creating a player token.
- Fixed player token box not displayed on page refresh.

## 1.9.2 - 2025-03-22

### Fixed

- Fixed incorrect smartphone styling.

## 1.9.1 - 2025-03-15

### Fixed

- Fixed tabs padding for smartphones.
- Fixed notification control font size.
- Fixed padding/margin problems for smartphones.

## 1.9.0 - 2025-03-06

### Added

- Player errors are now displayed in a library fashion (using pagination).
- Theme marked as dark.

### Changed

- Played and queuing playlist entries can be accessed in a library fashion (using pagination).
- Allow to reorder a queing playlist entry to the top or to the bottom of the playlist.
- Do not highlight rows on focus (only on hover).

### Removed

- Songs that have a disabled tag (i.e., that are masked) are not colored in blue anymore for a playlist manager.

### Fixed

- Fix a crash when opening the page on certain work libraries.

## 1.8.1 - 2023-12-17

### Fixed

- Fixed incorrect build parameters.

## 1.8.0 - 2022-11-23

### Added

- Songs can be restarted, rewound, and fast forwarded during playback.

### Changed

- A beter icon font is used (especially with a singer-style microphone).

### Fixed

- Various minor interface bugs were fixed.

## 1.7.0 - 2021-06-20

### Added

- Add email support.

## 1.6.0 - 2020-09-05

### Added

- Add instrumental track support.

## 1.5.0 - 2019-12-05

### Security

- Update dependencies

## 1.4.0 - 2019-05-03

### Changed

- Support for new kara status composed of 3 Booleans.

## 1.3.0 - 2018-10-07

### Added

- Playlist entry can be re-ordered from the playlist page.
- Setting page to set kara date stop.
- Feedback on library when a song is too long to be added to playlist.

### Changed

- Playlist info bar now displays karaoke end or playlist end depending on what is set.
- Playlist info bar does not display next song anymore.

## 1.2.0 - 2018-06-03

### Added

- Highlight query terms in artists and works libraries.
- Songs with disabled tags have a visual indicator.
- Disabled tags are grayed out.
- Kara status setting.
- Display in library when a song was previoulsy played.
- New page to display songs played during current sessions (Past playlist).
- Song tags and users settings pages are overlayed if the fetching takes too long.
- Design adapts to smartphones and tablets.

### Changed

- Users and song tags page moved to settings page.
- Selection color for tags has a correct hue.
- Playlist moved to a separate page.
- Player stays on the top border of the screen.
- Notifications on forms are displayed on the line of the submit button.
- A global error notification is displayed on forms if there are only field errors.

### Fixed

- Animation of the play/pause and skip icons on the player.

## 1.1.0 - 2018-01-25

### Added

- Page to edit tag visibility and color.

### Changed

- Tags now use hue instead of color id and can be changed by user.

## 1.0.0 - 2017-11-05

### Added

- First version.
