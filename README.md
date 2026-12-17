# Capy for T3 Code

Two themes for T3 Code with a dithered fjord on the start page, a compact chat composer, and an animated capybara in the empty side panel.

## Previews

| Capy Dark | Capy Light |
| :---: | :---: |
| [![Capy Dark start page with the dithered fjord and project picker](screenshots/dark-start.png)](screenshots/dark-start.png?raw=1) | [![Capy Light start page with the dithered fjord and project picker](screenshots/light-start.png)](screenshots/light-start.png?raw=1) |
| [![Capy Dark chat with the compact composer and capybara side panel](screenshots/dark-chat.png)](screenshots/dark-chat.png?raw=1) | [![Capy Light chat with the compact composer and capybara side panel](screenshots/light-chat.png)](screenshots/light-chat.png?raw=1) |

These previews use the published themes in a sample layout with fictional projects and messages. Select an image to open it at full size.

## Install

| Theme | Theme file | Matching background |
| --- | --- | --- |
| Capy Dark | [capy-dark.json](themes/capy-dark.json) | [capy-dark.png](themes/capy-dark.png) |
| Capy Light | [capy-light.json](themes/capy-light.json) | [capy-light.png](themes/capy-light.png) |

1. Download the repository ZIP and extract it.
2. Copy one or both pairs of files from `themes/` into `~/.t3/userdata/themes/`. Create the directory if needed. Back up any files with matching names first.
3. Reopen T3 Code and select **Capy Dark** or **Capy Light** in **Settings → Appearance**.

Keep each PNG next to its JSON with the same base name. The lower part of the PNG contains the animation frames. Install Inter locally for the intended typography.

## What changes

The sidebar uses folder icons for projects and agent icons for threads. The composer groups the machine, checkout, and branch controls when available. Choose **+** in the side panel to open a surface.

The themes hide the thread details panel, bottom terminal drawer, and **Full access** indicator. Permissions stay unchanged. Some warnings and errors appear as icons with details on hover. The **Local** label is a visual fallback when no machine picker is shown.

The themes use T3 Code’s desktop UI selectors. App updates and language settings can affect the layout. To restore the original controls, switch to a built-in theme.

## Credits

The icons embedded in the themes come from [Lunicons](https://lunicons.app). They are excluded from any project license. You can use them within this project and its forks. For other uses, see the [Lunicons license](https://lunicons.app/license).

The embedded Seconds Dial timer font is a modified subset of [Inter](https://rsms.me/inter/), copyright 2016 The Inter Project Authors. The font includes its [SIL Open Font License 1.1](https://openfontlicense.org/).
