{% set github_link = "https://unraid.net" %}

{% include-markdown "../themes/title.md" %}

{% include-markdown "../themes/installation.md" %}

#### User Scripts

This setup needs Unraid 7.0 or later. If you use the Theme Engine plugin, uninstall it first.

1. In `Settings` -> `Display Settings`, set `Dynamix color theme` to `Black`.
2. In `Apps`, search for `User Scripts` and install it.
3. Open `Settings` -> `User Scripts` and select `Add New Script`. Name it `theme-park`.
4. Select the gear icon next to the script, then select `Edit Script`.
5. Replace the contents with [custom_theme.sh](https://github.com/themepark-dev/theme.park/blob/master/css/addons/unraid/custom_theme.sh).
6. Set `THEME` to the theme name in lowercase, then save the script.
7. Set the schedule to `At Startup of Array` and select `Apply`.
8. Select `Run Script`, then reload the page with `Ctrl+Shift+R`.

```bash
THEME="nord"
DOMAIN="theme-park.dev"
SCHEME="https"
LOCAL_SOURCE=""
DISABLE_THEME="false"
```

To change the theme, edit `THEME` and run the script again. To remove it, set `DISABLE_THEME` to `true` and run the script.

The script downloads the CSS files from `theme-park.dev` and installs them on your server. Your browser does not load anything from `theme-park.dev`. Each run gets the latest version of the theme. If the download fails, the script uses the copy that it saved on the boot drive.

Unraid loads its web interface into RAM at every boot, so the script must run after each reboot. Until the array starts, you see the standard Unraid theme.

**Optional:** In `Settings` -> `Display Settings`, set `Header custom text color` to `FFF` and `Header custom background color` to `000`.

##### Use your own CSS files

If you host theme.park yourself, set `DOMAIN` and `SCHEME` to your own address.

The script can also copy the files from a folder on your server and download nothing:

1. Download the [live branch](https://github.com/themepark-dev/theme.park/archive/refs/heads/live.zip) and extract it on your server. The other branches and the releases do not contain the theme files.
2. Set `LOCAL_SOURCE` to its `css` folder, such as `/mnt/user/appdata/theme.park-live/css`.
3. Run the script again. Also run it each time you update the files.

#### Unraid Themer

You can also load the theme with the [Unraid Themer](https://github.com/benjaminmue/unraid-themer) plugin. Use it if you want to add your own CSS or change the icons. Do not use it together with the script.

1. Install `Unraid Themer` from `Apps`, then open `Settings` -> `Unraid Themer`.
2. Set `Enable Unraid Themer` to `Yes`.
3. Set `Theme preset` to `None (custom CSS only)`.
4. Paste the line below into `Custom CSS overrides`. Replace `<THEME>` with the theme name in lowercase.
5. Select `Apply`, then reload the page with `Ctrl+Shift+R`.

```css
@import url("https://theme-park.dev/css/base/unraid/<THEME>.css");
```

Put your own CSS below the `@import` line. Browsers ignore an `@import` that comes after other rules.

{% include-markdown "../themes/addons/addons.md" %}

{% include-markdown "../themes/screenshots.md" %}