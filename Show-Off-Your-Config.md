A document inspired by [Powerlevel9k/Show-Off-Your-Config](https://github.com/Powerlevel9k/powerlevel9k/wiki/Show-Off-Your-Config).

If you have a special configuration show it here!   
When you entered the editing mode, I prepared the template and `video`-> `gif` sample code using `ffmpeg`.

## Rules

1. Provide an awesome screenshot.
2. Provide your configuration.
3. Share your theme & addon.

<!-- Share Template

### Your Config Name

![Your Screenshot](screenshot_link)

- **Repo:** 
- **Theme:**

<details><summary><b>user.js</b></summary>

```javascript
// Your user.js
```

</details>
<details><summary><b>userChrome.css</b></summary>

```css
/*  Your css */
```

</details>

-->

<!-- Do you want to change the video to gif?
Please refer to the following commands:

ffmpeg -i "<INPUT_FILE>" -y "<OUTPUT_FILE>" -v warning  -filter_complex "[0:v] fps=15,split [1:v] [2:v]; [1:v] palettegen [p]; [2:v] fifo [3:v]; [3:v] [p] paletteuse" -loop 0

-->

## Configurations

### One Liner with Tabs on bottom

![image](https://user-images.githubusercontent.com/25581533/186069081-e6e0d8d1-d214-415e-8f31-632aee57cde9.gif)

- **Theme:** [Dracula Dark Theme](https://addons.mozilla.org/en-US/firefox/addon/dracula-dark-colorscheme/)
<details><summary><b>Configs</b></summary>

- `userChrome.tabbar.one_liner` to `true`
- `userChrome.tabbar.one_liner.responsive` to `true`
- `userChrome.tabbar.on_bottom` to `true`
- `userChrome.autohide.forward_button` to `true` (Option)
- `userChrome.hidden.urlbar_iconbox` to `true` (Option)

</details>

### Vertical Tab

![image](https://user-images.githubusercontent.com/25581533/186072125-e0eb64e9-d9f0-4843-8ca8-ec4033d1ed2f.gif)

- **Addon:** [Tree Style Tab](https://addons.mozilla.org/en-US/firefox/addon/tree-style-tab/)
  - Or [Tab Center Reborn](https://addons.mozilla.org/en-US/firefox/addon/tabcenter-reborn/), [Sidebar Tabs](https://addons.mozilla.org/en-US/firefox/addon/sidebartabs/)
<details><summary><b>Configs</b></summary>

- `userChrome.tabbar.as_titlebar` to `true`
  - Or `userChrome.hidden.tabbar` to `true`
- `userChrome.centered.tab` to `true`
- `userChrome.autohide.sidebar` to `true`
- `userChrome.sidebar.overlap` to `true`
- `userChrome.hidden.sidebar_header` to `true` (Option)
  - `userChrome.hidden.sidebar_header.vertical_tab_only` to `true` (Option)
- `widget.gtk.ignore-bogus-leave-notify` to `1` (Only linux, show [#742](https://github.com/black7375/Firefox-UI-Fix/issues/742))

</details>

### Autohide Toolbar

![Autohide Toolbar](https://user-images.githubusercontent.com/25581533/186075283-dbdf4512-efe2-4067-9c9e-fcb86d31248f.gif)

<details><summary><b>Configs</b></summary>

- `userChrome.autohide.tab` to `true`
-  `userChrome.autohide.tab.blur` to `true`
- `userChrome.autohide.navbar` to `true`
- `userChrome.autohide.toolbar_overlap` to `true`
- `userChrome.centered.tab` to `true`
- `userChrome.centered.tab.label` to `true`
- `userChrome.centered.urlbar` to `true`
- `userChrome.centered.bookmarkbar` to `true`

</details>

### Keyboard browsing

Inspired by [qutebrowser](https://www.qutebrowser.org/).

You can browse only with the keyboard using the [Vim](https://www.vim.org/) shortcut and [Caret Browsing](https://www.online-tech-tips.com/computer-tips/what-is-caret-browsing-and-how-to-use-it/).

![keyboard_browsing](https://user-images.githubusercontent.com/25581533/210135782-998f0344-7328-4793-88d8-acacbe451977.gif)

If you want `Status Bar`, use [Waterfox](https://www.waterfox.net/)

- **Theme:** [Matte Black (Green)](https://addons.mozilla.org/en-US/firefox/addon/matte-black-green/)
- **Addon:** [Vim Vixen](https://addons.mozilla.org/en-US/firefox/addon/vim-vixen/)
  - Or [Tridactyl](https://addons.mozilla.org/en-US/firefox/addon/tridactyl-vim/), [Vimium-FF](https://addons.mozilla.org/en-US/firefox/addon/vimium-ff/), [Saka Key](https://addons.mozilla.org/en-US/firefox/addon/saka-key/), [Surfingkeys](https://addons.mozilla.org/en-US/firefox/addon/surfingkeys_ff/)

<details><summary><b>user.js</b></summary>

```javascript
// ** Browser Options **********************************************************
user_pref("browser.uidensity",                            1); // and urlbar spacing. The possible values are 0=normal, 1=compact, 2=touch.
user_pref("browser.tabs.inTitlebar",                      0); // no (0), yes (1), or default (2), which is true everywhere except Linux.
user_pref("accessibility.browsewithcaret",             true);

// Waterfox only
user_pref("browser.statusbar.enabled",                 true);
user_pref("browser.statusbar.appendStatusText",        true);

// == Theme Distribution Settings ==============================================
user_pref("userChrome.tab.connect_to_window",          true); // Original, Photon
user_pref("userChrome.tab.color_like_toolbar",         true); // Original, Photon

user_pref("userChrome.tab.lepton_like_padding",        true); // Original
user_pref("userChrome.tab.photon_like_padding",       false); // Photon

user_pref("userChrome.tab.dynamic_separator",         false); // Original, Proton
user_pref("userChrome.tab.static_separator",          false); // Photon
user_pref("userChrome.tab.static_separator.selected_accent", false); // Just option
user_pref("userChrome.tab.bar_separator",              true); // Just option

user_pref("userChrome.tab.newtab_button_like_tab",    false); // Original
user_pref("userChrome.tab.newtab_button_smaller",      true); // Photon
user_pref("userChrome.tab.newtab_button_proton",      false); // Proton

user_pref("userChrome.icon.panel_full",                true); // Original, Proton
user_pref("userChrome.icon.panel_photon",             false); // Photon
user_pref("userChrome.icon.panel_sparse",             false); // Just option

// Original Only
user_pref("userChrome.tab.box_shadow",                false);
user_pref("userChrome.tab.bottom_rounded_corner",     false);

// Photon Only
user_pref("userChrome.tab.photon_like_contextline",   false);
user_pref("userChrome.rounding.square_tab",            true);

// == Theme Custom Settings ====================================================
// -- User Chrome --------------------------------------------------------------
user_pref("userChrome.theme.monospace",                     true);

user_pref("userChrome.hidden.navbar",                       true);

user_pref("userChrome.counter.tab",                         true);
user_pref("userChrome.counter.bookmark_menu",               true);

user_pref("userChrome.tabbar.fill_width",                   true);

// -- User Content -------------------------------------------------------------
user_pref("userContent.page.monospace",                     true);
```

</details>

### Photon with multirow

Photon style to support multirow.

![photon_with_multirow](https://user-images.githubusercontent.com/25581533/210135769-4bf53a0e-cd1d-44e4-88b6-ac89f3e5dfa1.gif)

<details><summary><b>user.js</b></summary>

```javascript
// ** Browser Options **********************************************************
user_pref("browser.search.widget.inNavBar",            true);

// == Theme Distribution Settings ==============================================
user_pref("userChrome.tab.connect_to_window",          true); // Original, Photon
user_pref("userChrome.tab.color_like_toolbar",         true); // Original, Photon

user_pref("userChrome.tab.lepton_like_padding",       false); // Original
user_pref("userChrome.tab.photon_like_padding",        true); // Photon

user_pref("userChrome.tab.dynamic_separator",         false); // Original, Proton
user_pref("userChrome.tab.static_separator",           true); // Photon
user_pref("userChrome.tab.static_separator.selected_accent", false); // Just option

user_pref("userChrome.tab.newtab_button_like_tab",    false); // Original
user_pref("userChrome.tab.newtab_button_smaller",      true); // Photon
user_pref("userChrome.tab.newtab_button_proton",      false); // Proton

user_pref("userChrome.icon.panel_full",               false); // Original, Proton
user_pref("userChrome.icon.panel_photon",              true); // Photon

// Original Only
user_pref("userChrome.tab.box_shadow",                false);
user_pref("userChrome.tab.bottom_rounded_corner",     false);

// Photon Only
user_pref("userChrome.tab.photon_like_contextline",    true);
user_pref("userChrome.rounding.square_tab",            true);

// == Theme Custom Settings ====================================================
// -- User Chrome --------------------------------------------------------------
user_pref("userChrome.decoration.panel_button_separator",   true);
user_pref("userChrome.decoration.panel_arrow",              true);

user_pref("userChrome.combined.nav_button",                 true);
user_pref("userChrome.combined.sub_button.as_normal",       true);

user_pref("userChrome.padding.urlView_expanding",           true);
user_pref("userChrome.padding.urlView_result",              true);
user_pref("userChrome.padding.toolbar_button.compact",      true);

user_pref("userChrome.urlView.always_show_page_actions",    true);
user_pref("userChrome.urlView.move_icon_to_left",           true);

user_pref("userChrome.rounding.square_panel",               true);
user_pref("userChrome.rounding.square_panelitem",           true);

user_pref("userChrome.panel.full_width_separator",          true);
user_pref("userChrome.panel.full_width_padding",            true);

user_pref("userChrome.tabbar.multi_row",                    true);
user_pref("userChrome.bookmarkbar.multi_row",               true);

```

</details>

### Australis like theme

Set up combined UI like [Australis](https://wiki.mozilla.org/Firefox/Features/Theme_Refinement_and_Evolution_(Australis)).  
At the same time, it applies a gaming feeling like [Opera GX](https://www.opera.com/gx).

![australis_like_theme](https://user-images.githubusercontent.com/25581533/210135756-57df1738-17af-4d05-85bf-2d51dbc8eb57.gif)

- **Theme:** [Beautiful Opera GX Fucsia](https://addons.mozilla.org/en-US/firefox/addon/beautiful-opera-gx-fucsia/)

<details><summary><b>user.js</b></summary>

```javascript
// ** Browser Options **********************************************************
user_pref("browser.tabs.inTitlebar",                      1); // no (0), yes (1), or default (2), which is true everywhere except Linux.
user_pref("browser.search.widget.inNavBar",            true);

// == Theme Distribution Settings ==============================================
user_pref("userChrome.tab.connect_to_window",          true); // Original, Photon
user_pref("userChrome.tab.color_like_toolbar",         true); // Original, Photon

user_pref("userChrome.tab.lepton_like_padding",        true); // Original
user_pref("userChrome.tab.photon_like_padding",       false); // Photon

user_pref("userChrome.tab.dynamic_separator",          true); // Original, Proton
user_pref("userChrome.tab.static_separator",          false); // Photon
user_pref("userChrome.tab.static_separator.selected_accent", false); // Just option
user_pref("userChrome.tab.bar_separator",             false); // Just option

user_pref("userChrome.tab.newtab_button_like_tab",     true); // Original
user_pref("userChrome.tab.newtab_button_smaller",     false); // Photon
user_pref("userChrome.tab.newtab_button_proton",      false); // Proton

user_pref("userChrome.icon.panel_full",                true); // Original, Proton
user_pref("userChrome.icon.panel_photon",             false); // Photon
user_pref("userChrome.icon.panel_sparse",             false); // Just option

// Original Only
user_pref("userChrome.tab.box_shadow",                 true);
user_pref("userChrome.tab.bottom_rounded_corner",      true);

// Photon Only
user_pref("userChrome.tab.photon_like_contextline",   false);
user_pref("userChrome.rounding.square_tab",           false);

// == Theme Custom Settings ====================================================
// -- User Chrome --------------------------------------------------------------
user_pref("userChrome.autohide.forward_button",             true);

user_pref("userChrome.combined.urlbar.nav_button",          true);
user_pref("userChrome.combined.urlbar.reload_button",       true);

user_pref("userChrome.tab.bottom_rounded_corner.all",       true);
user_pref("userChrome.tab.bottom_rounded_corner.australis", true);

user_pref("userChrome.urlbar.iconbox_with_separator",       true);

// Option
// user_pref("userChrome.combined.urlbar.home_button",         true);

```

</details>

<details><summary><b>userChrome.css</b></summary>

```css
/* Original:
At :root
  --toolbar-field-focus-border-color: rgba(0, 0, 0, 0);
  --buttons-destructive-active-bgcolor: #810220;
  --toolbar-field-background-color: rgba(0, 0, 0, 0);
  --arrowpanel-background: rgba(28, 23, 38, 0.9959999918937683);

At #navigator-toolbox
  --lwt-tabs-border-color: rgba(208, 26, 67, 0.6669999957084656);

At #TabsToolbar, Need hardcoded
  --lwt-tab-line-color: rgb(208, 26, 67);
  */

#nav-bar {
  --toolbar-field-focus-border-color: var(--buttons-destructive-active-bgcolor);
  --toolbar-field-background-color: var(--arrowpanel-background);
  --lwt-tabs-border-color: rgb(208, 26, 67);
}
```

</details>

### Chrome like theme

Minimal settings to get a look and fill for [Chrome](https://www.google.com/intl/en_US/chrome/).

![chrome_like_theme](https://user-images.githubusercontent.com/25581533/210135686-e6f46f07-2c91-49ee-8e86-212436fe27ad.gif)

- **Theme:** [Google Chrome Dark](https://addons.mozilla.org/en-US/firefox/addon/google-chrome-dark/)
  - Or [Google Chrome Light](https://addons.mozilla.org/en-US/firefox/addon/google-chrome-light/), [Chrome Just Black](https://addons.mozilla.org/en-US/firefox/addon/chrome-just-black/)

<details><summary><b>user.js</b></summary>

```javascript
// ** Browser Options **********************************************************
user_pref("browser.tabs.inTitlebar",                      1); // no (0), yes (1), or default (2), which is true everywhere except Linux.

// Experimental settings for `userChrome.tabbar.unscroll`
user_pref("layout.css.container-queries.enabled",      true);
user_pref("layout.css.overflow-moz-hidden-unscrollable.enabled", true);
user_pref("browser.tabs.tabMinWidth",                     0);

// == Theme Distribution Settings ==============================================
user_pref("userChrome.tab.connect_to_window",          true); // Original, Photon
user_pref("userChrome.tab.color_like_toolbar",         true); // Original, Photon

user_pref("userChrome.tab.lepton_like_padding",        true); // Original
user_pref("userChrome.tab.photon_like_padding",       false); // Photon

user_pref("userChrome.tab.dynamic_separator",          true); // Original, Proton
user_pref("userChrome.tab.static_separator",          false); // Photon
user_pref("userChrome.tab.static_separator.selected_accent", false); // Just option
user_pref("userChrome.tab.bar_separator",             false); // Just option

user_pref("userChrome.tab.newtab_button_like_tab",    false); // Original
user_pref("userChrome.tab.newtab_button_smaller",      true); // Photon
user_pref("userChrome.tab.newtab_button_proton",      false); // Proton

user_pref("userChrome.icon.panel_full",                true); // Original, Proton
user_pref("userChrome.icon.panel_photon",             false); // Photon
user_pref("userChrome.icon.panel_sparse",             false); // Just option

// Original Only
user_pref("userChrome.tab.box_shadow",                 true);
user_pref("userChrome.tab.bottom_rounded_corner",      true);

// Photon Only
user_pref("userChrome.tab.photon_like_contextline",   false);
user_pref("userChrome.rounding.square_tab",           false);

// == Theme Custom Settings ====================================================
// -- User Chrome --------------------------------------------------------------
user_pref("userChrome.rounding.square_urlView_item",        true);

user_pref("userChrome.urlView.full_width_padding",          true);
user_pref("userChrome.urlView.focus_item_border",           true);

user_pref("userChrome.tab.bottom_rounded_corner.all",       true);
user_pref("userChrome.tab.bottom_rounded_corner.chrome",    true);

user_pref("userChrome.tabbar.unscroll",                     true);

user_pref("userChrome.urlbar.iconbox_with_separator",       true);

user_pref("userChrome.findbar.floating_on_top",             true);

```

</details>

### Arc Browser like theme

Concept of proof for UI similar to [Arc Browser](https://thebrowser.company/).

It can be experimental and buggy.

![arc_browser_like_theme](https://user-images.githubusercontent.com/25581533/210135659-8a947ea0-717a-480d-b68b-b7ca612ba8c2.gif)

First, Open `Customize toolbar`, then activate `Title Bar` or `Menu Bar`.

- **Addon:** [Sidebar Tabs](https://addons.mozilla.org/en-US/firefox/addon/sidebartabs/)
  - Or [Tree Style Tab](https://addons.mozilla.org/en-US/firefox/addon/tree-style-tab/), [Tab Center Reborn](https://addons.mozilla.org/en-US/firefox/addon/tabcenter-reborn/)
<details><summary><b>Configs</b></summary>

- `userChrome.hidden.tabbar` to `true`
- `userChrome.hidden.urlbar_iconbox` to `true`
- `userChrome.hidden.urlbar_iconbox.label_only` to `true`
- `userChrome.navbar.as_sidebar` to `true`
- `userChrome.urlView.as_commandbar` to `true`

</details>

### te6-in / lepton-custom 

![image](https://user-images.githubusercontent.com/25581533/186067265-0396dd5d-1e64-49c1-bf17-fb1acfafb28e.png)

- **Repo:**  https://github.com/te6-in/lepton-custom
- **Limit:** Only the Mac works as intended.
