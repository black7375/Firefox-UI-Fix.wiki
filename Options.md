---

:bell::bell:  Various flags are exclusively for `v5.0.0`.

Previous versions must edit the code directly by referring to Legacy tips.

---

## IMPORTANT

Since `v5.0.0`, it has become easier than modifying CSS directly, but there are still caveats.

### Common

*Restart* is required after setting up.

The option system is built using [`CSS -moz-bool-pref() @supports function`](https://udn.realityripple.com/docs/Mozilla/Gecko/Chrome/CSS/-moz-bool-pref) as a base.  
 `@supports` change in CSS is not detected in real time. (Only start time)

For more information, see [Doc: Restrictions](https://github.com/black7375/Firefox-UI-Fix/blob/dev/docs/Restrictions.md#supports).

### Using scripts

Scripts such as 
[`install.sh`](https://github.com/black7375/Firefox-UI-Fix/blob/master/install.sh) and [`install.ps1`](https://github.com/black7375/Firefox-UI-Fix/blob/master/install.ps1) can easily override styles and settings.

userChrome overrides
- `./userChrome-overrides.css` (Will be copied `<FIREFOX_PROFILE>/chrome/`)
- `<FIREFOX_PROFILE>/chrome/`

userContent overrides
- `./userContent-overrides.css` (Will be copied `<FIREFOX_PROFILE>/chrome/`)
- `<FIREFOX_PROFILE>/chrome/userContent-overrides.css`

user.js overrides
- `<FIREFOX_PROFILE>/user-overrides.js`
- `./user-overrides.js` (Will be copied `<FIREFOX_PROFILE>/chrome/`)
- `<FIREFOX_PROFILE>/chrome/user-overrides.js`

from [Doc: Project Structure](https://github.com/black7375/Firefox-UI-Fix/blob/dev/docs/Project_Structure.md#overriding)

### Using user.js

File `user.js` must modify the file located in `<FIREFOX_PROFILE>/user.js`, not `<FIREFOX_PROFILE>/chrome/user.js`.

Turn off settings that cause conflicts explicitly.   
If you want to change the new tab button to a small square shape?
```js
user_pref("userChrome.tab.newtab_button_like_tab",     true); // Original
// user_pref("userChrome.tab.newtab_button_smaller",   true); // Photon
```

Replace the existing settings to `false` and add a new setting.
```js
user_pref("userChrome.tab.newtab_button_like_tab",  false); // Original
user_pref("userChrome.tab.newtab_button_smaller",   true);  // Photon
```

### Using about:configs

It is recommended to erase `<FIREFOX_PROFILE>/user.js` after first run.  
If not, [firefox will overwrite](https://github.com/black7375/Firefox-UI-Fix/blob/dev/docs/Preference.md#userjs) it back to `user.js`'s value every time it restarts.

As with `user.js`, conflicting settings must be explicitly set.  
In the case of the above example.
- `userChrome.tab.newtab_button_like_tab` to `false`
- `userChrome.tab.newtab_button_smaller` to `true`

## Etcs..

- [Wiki:Compatibility Issues Solution](https://github.com/black7375/Firefox-UI-Fix/wiki/Compatibility-Issues-Solution): Compatibility related options, tips
- [Wiki:Tips](https://github.com/black7375/Firefox-UI-Fix/wiki/Tips): Tips except for options

## Distribution Settings

This is the difference between the default value of [`photon-style`](https://github.com/black7375/Firefox-UI-Fix/tree/photon-style) and [`proton-style`](https://github.com/black7375/Firefox-UI-Fix/tree/proton-style)

<details><summary><b>Original (Click)</b></summary>

```javascript
user_pref("userChrome.tab.connect_to_window",          true); // Original, Photon
user_pref("userChrome.tab.color_like_toolbar",         true); // Original, Photon

user_pref("userChrome.tab.lepton_like_padding",        true); // Original
user_pref("userChrome.tab.photon_like_padding",       false); // Photon

user_pref("userChrome.tab.dynamic_separtor",           true); // Original, Proton
user_pref("userChrome.tab.static_separator",          false); // Photon
user_pref("userChrome.tab.static_separator.selected_accent", false); // Just option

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
```

</details>

<details><summary><b>Photon Style (Click)</b></summary>

```javascript
user_pref("userChrome.tab.connect_to_window",          true); // Original, Photon
user_pref("userChrome.tab.color_like_toolbar",         true); // Original, Photon

user_pref("userChrome.tab.lepton_like_padding",       false); // Original
user_pref("userChrome.tab.photon_like_padding",        true); // Photon

user_pref("userChrome.tab.dynamic_separtor",          false); // Original, Proton
user_pref("userChrome.tab.static_separator",           true); // Photon
user_pref("userChrome.tab.static_separator.selected_accent", false); // Just option

user_pref("userChrome.tab.newtab_button_like_tab",    false); // Original
user_pref("userChrome.tab.newtab_button_smaller",      true); // Photon
user_pref("userChrome.tab.newtab_button_proton",      false); // Proton

user_pref("userChrome.icon.panel_full",               false); // Original, Proton
user_pref("userChrome.icon.panel_photon",              true); // Photon
user_pref("userChrome.icon.panel_sparse",             false); // Just option

// Original Only
user_pref("userChrome.tab.box_shadow",                false);
user_pref("userChrome.tab.bottom_rounded_corner",     false);

// Photon Only
user_pref("userChrome.tab.photon_like_contextline",    true);
user_pref("userChrome.rounding.square_tab",            true);
```

</details>

<details><summary><b>Proton Style (Click)</b></summary>

```javascript
user_pref("userChrome.tab.connect_to_window",         false); // Original, Photon
user_pref("userChrome.tab.color_like_toolbar",        false); // Original, Photon

user_pref("userChrome.tab.lepton_like_padding",       false); // Original
user_pref("userChrome.tab.photon_like_padding",       false); // Photon

user_pref("userChrome.tab.dynamic_separtor",           true); // Original, Proton
user_pref("userChrome.tab.static_separator",          false); // Photon
user_pref("userChrome.tab.static_separator.selected_accent", false); // Just option

user_pref("userChrome.tab.newtab_button_like_tab",    false); // Original
user_pref("userChrome.tab.newtab_button_smaller",     false); // Photon
user_pref("userChrome.tab.newtab_button_proton",       true); // Proton

user_pref("userChrome.icon.panel_full",                true); // Original, Proton
user_pref("userChrome.icon.panel_photon",             false); // Photon
user_pref("userChrome.icon.panel_sparse",             false); // Just option

// Original Only
user_pref("userChrome.tab.box_shadow",                false);
user_pref("userChrome.tab.bottom_rounded_corner",     false);

// Photon Only
user_pref("userChrome.tab.photon_like_contextline",   false);
user_pref("userChrome.rounding.square_tab",           false);
```

</details>

## Theme
### Defaults
- `userChrome.theme.built_in_contrast`
- `userChrome.theme.system_default`
- `userChrome.theme.proton_color`
- `userChrome.theme.proton_chrome`
  - Need `userChrome.theme.proton_color`
- `userChrome.theme.fully_color`
  - Need `userChrome.theme.proton_color`
- `userChrome.theme.fully_dark`
  - Need `userChrome.theme.proton_color`

### Blue accent color

Change the accent color of the built-in dark theme to blue.

**Before - After**

![Original Accent Color](https://user-images.githubusercontent.com/25581533/185070995-1d25ff20-2e26-4c61-877f-03cca4843141.png)
![Blue Accent Color](https://user-images.githubusercontent.com/25581533/185070669-a692b7bb-1654-4cf7-a975-609c5c019ce9.png)

**Apply**

- `userChrome.theme.proton_color.dark_blue_accent` to `true`

## Decoration
### Defaults
- `userChrome.decoration.cursor`
- `userChrome.decoration.field_border`
- `userChrome.decoration.download_panel`
- `userChrome.decoration.animate`

### Remove Panel Animation

**Before - After**

![Panel Animation](https://user-images.githubusercontent.com/25581533/120108041-ef3a8180-c152-11eb-8bb4-358f3b63f8be.gif)
![Panel Animation Removed](https://user-images.githubusercontent.com/25581533/120108042-f06bae80-c152-11eb-9b1d-94f1355b5571.gif)

**Apply**

- `userChrome.decoration.disable_panel_animate` to `true`

<details><summary><b>Legacy</b></summary>

Add Follow code
```css
:root {
  --panelui-subview-transition-duration: 1ms !important; /* Disable top right corner menu sliding animation (0ms will not work!) */
}
```

</details>

### Remove Sidebar Animation

**Before - After**

![Sidebar Animation](https://user-images.githubusercontent.com/25581533/185017937-c6597430-81ec-4cf1-abb3-c91c157b735c.gif)
![Sidebar Animation Removed](https://user-images.githubusercontent.com/25581533/185017935-cb20eed6-c255-4258-889d-9f92610e1433.gif)

**Apply**

- `userChrome.decoration.disable_sidebar_animate` to `true`

## Rounding

### Square Button

**Before - After**

![Original Button](https://user-images.githubusercontent.com/25581533/185034241-dcc763c7-f387-43a1-907d-ffdc6d8ee7ea.png)
![Square Button](https://user-images.githubusercontent.com/25581533/185034003-7381f03c-f024-4780-a5c3-af05b62a5b66.png)

**Apply**

- `userChrome.rounding.square_button` to `true`

### Square Panel & Item

**Before - After**

![Original Panel](https://user-images.githubusercontent.com/25581533/185037535-46fb2325-827e-49bb-90fd-876928d505e1.png)
![Square Panel](https://user-images.githubusercontent.com/25581533/185038489-81a6dcb7-6ff8-4c11-b2bb-a54ffa4c3a0a.png)

**Apply**

- `userChrome.rounding.square_panel` to `true`
- `userChrome.rounding.square_panelitem` to `true`

### Square Popup & Item

**Before - After**

![Original Popup](https://user-images.githubusercontent.com/25581533/185044188-28e829e8-a740-4fa0-855b-ec2d20796d7f.png)
![Square Popup](https://user-images.githubusercontent.com/25581533/185044184-c5db1fe3-c031-47cf-a577-30a4aabc18d5.png)

**Apply**

- `userChrome.rounding.square_menupopup` to `true`
- `userChrome.rounding.square_menuitem` to `true`

### Square Field & Checkbox

**Before - After**

![Original Field & Checkbox](https://user-images.githubusercontent.com/25581533/185038662-ced5a2ce-f36b-4310-bafc-88dfed95916d.png)
![Square Field & Checkbox](https://user-images.githubusercontent.com/25581533/185037919-9df1a3c0-36ee-4305-9253-68a4ff2da434.png)

**Apply**

- `userChrome.rounding.square_field` to `true`
- `userChrome.rounding.square_checklabel` to `true`

## Padding
### Defaults
- `userChrome.padding.tabbar_width`
- `userChrome.padding.tabbar_height`
- `userChrome.padding.toolbar_button`
- `userChrome.padding.navbar_width`
- `userChrome.padding.urlbar`
- `userChrome.padding.bookmarkbar`
- `userChrome.padding.infobar`
- `userChrome.padding.menu`
- `userChrome.padding.bookmark_menu`
- `userChrome.padding.global_menubar`
- `userChrome.padding.panel`
- `userChrome.padding.popup_panel`

### First tab space

Refer: [issue #229](https://github.com/black7375/Firefox-UI-Fix/issues/229)

**Before-After**

![Non First tab space](https://user-images.githubusercontent.com/25581533/136699910-8350f814-7eed-457f-a50a-9fa96432dfb6.png)
![First tab space](https://user-images.githubusercontent.com/25581533/136699866-94591ba3-7ee6-4aa5-956f-e25dea40e2a9.png)

**Apply**

- `userChrome.padding.first_tab` to `true`

<details><summary><b>Legacy</b></summary>

Set `--space-left-tabbar` to `8px`.

https://github.com/black7375/Firefox-UI-Fix/blob/dabc91cde340d5a85d092ba03bcdce12db9e6f4e/userChrome.css#L1120-L1123

```css
  /* for First Tab Space */ 
  :root { 
    --space-left-tabbar: 8px; /* If you want drag space, set to 8px */ 
  } 
```

</details>

### Drag Space

Refer: [issue #210](https://github.com/black7375/Firefox-UI-Fix/issues/210)

**Before-After**

![Non drag space](https://user-images.githubusercontent.com/25581533/136696285-f2cca267-c2a4-434c-a636-4abe7c601afe.png)
![Drag space](https://user-images.githubusercontent.com/25581533/136696260-c9aab69a-e859-410b-b9f1-6f272eca5571.png)

**Apply**

- `userChrome.padding.drag_space` to `true`
- `userChrome.padding.drag_space.maximized` to `true`: Maintaining drag space even when maximized mode

<details><summary><b>Legacy</b></summary>

Set `--space-above-tabbar` to `8px`.

https://github.com/black7375/Firefox-UI-Fix/blob/7acbf850ec212602c5845b640a2fb887e8d93bc9/userChrome.css#L1180-L1183

```css
  /* for Extra Drag Space */
  :root {
    --space-above-tabbar: 8px; /* If you want drag space, set to 8px */
  }
```

</details>

### Reduce menu padding

**Before - After**

![Large Padding](https://user-images.githubusercontent.com/25581533/129913813-5ba8f2e6-8297-4c1c-859d-c714b790b8c6.png)
![Small Padding](https://user-images.githubusercontent.com/25581533/129913972-c341fd25-02aa-41de-998b-3fba3fd9d368.png)

**Apply**

- `userChrome.padding.menu_compact` to `true`

<details><summary><b>Legacy</b></summary>

- https://github.com/black7375/Firefox-UI-Fix/blob/3b69ca3db5b032fc4c01da6543633aa42b8199de/userChrome.css#L659-L664

Change to
```css
  :root {
    --menu-padding: 2px;
  }
  :root[uidensity=compact] {
    --menu-padding: 0px;
  }
```

</details>

### Panel Header
**Before - After**

![Panel Header](https://user-images.githubusercontent.com/25581533/185270384-ca058fb9-7c10-4e08-bd31-e76cd42cbb6f.png)
![Compact Panel Header](https://user-images.githubusercontent.com/25581533/185270479-39c4616f-8f70-493e-a00a-c67b577be752.png)

**Apply**

- `userChrome.padding.panel_header` to `true`

### URL View expanding
**Before - After**

![Expanding](https://user-images.githubusercontent.com/25581533/185226434-106058d1-5fef-4c6d-ae58-079f602e407e.png)
![Remove expanding](https://user-images.githubusercontent.com/25581533/185226110-d650beeb-2652-49a7-900d-dc3f324a4726.png)

- `userChrome.padding.urlView_expanding` to `true`

![Remove Padding](https://user-images.githubusercontent.com/25581533/185225800-c8a1b08b-bf25-4a78-b226-e13a428a0743.png)

- `userChrome.padding.urlView_result` to `true`

## URL View

### Icon to Left

![Icon to left](https://user-images.githubusercontent.com/25581533/185223837-30ba1209-379c-42a4-b12f-616a0a99a4b7.png)

- `userChrome.urlView.move_icon_to_left` to `true`

### Go button

![Go button](https://user-images.githubusercontent.com/25581533/185224116-69d04f3b-bc4d-4c8b-9ad5-fa5edb390db6.png)

- `userChrome.urlView.go_button_when_typing` to `true`

### Pageaction button

**Before-After**

![No Pageaction button](https://user-images.githubusercontent.com/25581533/185226779-7b13edc4-f139-4d39-bf5e-3b7285ba1e54.png)
![Pageaction button](https://user-images.githubusercontent.com/25581533/185226644-1fc19966-ccde-4f99-aaa5-fa90ddd4a591.png)

- `userChrome.urlView.always_show_page_actions` to `true`

## Tab Bar
### Defaults
- `userChrome.tab.multi_selected`
- `userChrome.tab.unloaded`
- `userChrome.tab.letters_cleary`
- `userChrome.tab.close_button_at_hover`
- `userChrome.tab.sound_hide_label`
- `userChrome.tab.sound_with_favicons`
- `userChrome.tab.pip`
- `userChrome.tab.container`
- `userChrome.tab.crashed`

### Tabs on bottom

**Before-After**

![Original Tab Position](https://user-images.githubusercontent.com/25581533/133336866-ce458592-f29b-4774-834f-f7064394e0fa.png)
![Tabs-on-bottom](https://user-images.githubusercontent.com/25581533/133336503-d4e02554-0b48-4a04-a055-2c8b2abfc47e.png)
![Tabs-on-bottom like IE](https://user-images.githubusercontent.com/25581533/133336720-ee26817d-d3de-4690-b82a-6c9c5ab06e17.png)
- Before
- After
- After (Above bookmark)

**Apply**

- `userChrome.tab.on_bottom` to `true`
- `userChrome.tab.on_bottom.above_bookmark` to `true` (Above bookmark)

<details><summary><b>Legacy</b></summary>

First use this code: https://github.com/MrOtherGuy/firefox-csshacks/blob/master/chrome/tabs_on_bottom.css

And also use this code:
```css
/* If Do you want like IE, Add this  */
/*
#PersonalToolbar {
  -moz-box-ordinal-group: 2;
}
*/

/* Navigator toolbox bottom border.
   If Do you want like IE, Remove this
 */
#navigator-toolbox {
  border-bottom-color: var(--toolbar-bgcolor) !important; /* Original: 1px solid var(--chrome-content-separator-color); */
}

/* At Activated Menubar */
:root:not([chromehidden~="menubar"]) #toolbar-menubar:not([autohide="true"]) + #TabsToolbar > .titlebar-buttonbox-container {
  display: block !important;
}
:root:not([chromehidden~="menubar"]) #toolbar-menubar:not([autohide="true"]) .titlebar-buttonbox-container {
  visibility: hidden;
}

/* Customized https://github.com/MrOtherGuy/firefox-csshacks/blob/master/chrome/window_control_placeholder_support.css */
:root[tabsintitlebar] {
  --uc-window-control-width: 84px; /* Same as .titlebar-buttonbox-container      -  Space reserved for window controls, 84px is default value of linux */
  --uc-window-drag-space-pre: 30px; /* Same as .titlebar-spacer[type="pre-tabs"]  - Extra space reserved on both sides of the nav-bar to be able to drag the window */
  --uc-window-drag-space-post: 25px; /* Same as .titlebar-spacer[type="post-tabs"] */
}
:root[tabsintitlebar][sizemode="maximized"] {
  --uc-window-drag-space-pre: 0px; /* Remove pre space */
}

:root[sizemode="fullscreen"] .titlebar-buttonbox-container {
  display: none !important;
}
:root[sizemode="fullscreen"] #window-controls {
  position: fixed;
  display: flex;
  top: 0;
  right: 0;
  height: 40px;
}
:root[uidensity="compact"][sizemode="fullscreen"] #window-controls {
  height: 32px;
}
#nav-bar {
  border-inline-start-width: var(--uc-window-drag-space-pre, 0px);
  border-inline-end-width: calc(var(--uc-window-control-width, 0px) + var(--uc-window-drag-space-post, 0px));

  border-inline-style: solid !important;
  border-inline-color: var(--toolbar-bgcolor);
}

/* Windows */
@media (-moz-os-version: windows-win7), (-moz-os-version: windows-win8) {
  :root[tabsintitlebar] {
    --uc-window-control-width: 105px;
  }
}

@media (-moz-os-version: windows-win10) {
  :root[tabsintitlebar] {
    --uc-window-control-width: 138px;
  }
}

/* Use this pref to check Mac OS where window controls are on left */
/* This pref defaults to true on Mac and doesn't actually do anything on other platforms. So if your system has window controls on LEFT side you can set the pref to true */
@supports -moz-bool-pref("layout.css.osx-font-smoothing.enabled") {
  :root {
    --uc-window-control-width: 72px;
  }
  :root[tabsintitlebar="true"]:not([inFullscreen]) #nav-bar {
    border-inline-start-width: calc(var(--uc-window-control-width, 0px) + var(--uc-window-drag-space-post, 0px));
    border-inline-end-width: var(--uc-window-drag-space-pre, 0px);
  }
}
```

</details>

![tabs on bottom with menubar on top](https://user-images.githubusercontent.com/25581533/160282980-60123932-577c-4fd0-b31a-cacc90e908aa.png)
- `userChrome.tab.on_bottom.menubar_on_top` to true

### Always Show Tab Icon

- Sample site: https://www.phoronix.com/forums/

**Before - After**

![No Tab Icon](https://user-images.githubusercontent.com/25581533/120106503-aa135100-c14c-11eb-89b1-521ec1f44917.png)
![Always Tab Icon](https://user-images.githubusercontent.com/25581533/120107026-d3cd7780-c14e-11eb-97f7-e05cb5ee8716.png)

**Apply**

- `userChrome.tab.always_show_tab_icon` to `true`

<details><summary><b>Legacy</b></summary>

```css
.tab-icon-image:not([src], [pinned], [crashed], [busy]) {
  display: -moz-inline-box !important;
}
```

And Remove These Codes:
- https://github.com/black7375/Firefox-UI-Fix/blob/v4.0.0/userChrome.css#L1287-L1306

</details>

or Using this addon

![favioli](https://user-images.githubusercontent.com/25581533/121150744-4fa47f80-c833-11eb-875a-8addbab9d313.png)
- https://addons.mozilla.org/en-US/firefox/addon/favioli/

### Remove Close Button at Hover
![Hover close button](https://user-images.githubusercontent.com/25581533/129666378-42d7a817-255e-4139-80c2-f0c5d1b5d68c.png)

**Apply**

- `userChrome.tab.close_button_at_hover` to `false`

<details><summary><b>Legacy</b></summary>

Remove this code
- https://github.com/black7375/Firefox-UI-Fix/blob/bcac6caf338b5aaed798ccae4cbdab97f0342298/userChrome.css#L1304-L1312

</details>

### Always show close button on background tab only on hover

Refer: [#280](https://github.com/black7375/Firefox-UI-Fix/pull/280)

**Apply**

- `userChrome.tab.close_button_at_hover` to `true` (Default)
- `userChrome.tab.close_button_at_hover.always` to `true`

<details><summary><b>Legacy</b></summary>

```css
.tabbrowser-tab:not([visuallyselected]) .tab-close-button {
  visibility: collapse !important;
  opacity: 0;
}
.tabbrowser-tab:hover .tab-close-button {
  visibility: visible !important;
  opacity: 1;
}

/* Animate */
@media (prefers-reduced-motion: no-preference) {
  /* Fade out */
  .tabbrowser-tab:not([visuallyselected]) .tab-close-button {
    transition: opacity 0.1s var(--animation-easing-function) !important;
  }

  /* Fade in */
  .tabbrowser-tab:hover .tab-close-button {
    transition: opacity 0.25s var(--animation-easing-function) !important;
  }
}
```

</details>

### Closed Button at Pinned Tab
**Before - After**

![None close button](https://user-images.githubusercontent.com/25581533/185266090-726cb3f8-4744-4d7d-b014-e9818ec2e61d.png)
![Close button](https://user-images.githubusercontent.com/25581533/185266922-e794762b-4b9f-4f27-9e97-95bb77f5c3e6.png)

**Apply**

- `userChrome.tab.close_button_at_pinned` to `true`: Show closebutton when hover to selected pinned tab
- `userChrome.tab.close_button_at_pinned.alway` to `true`: Show closebutton when selected pinned tab
- `userChrome.tab.close_button_at_pinned.background` to `true`: Show closebutton when hover to pinned tab

<details><summary><b>Legacy</b></summary>

Refer this code
- https://github.com/black7375/Firefox-UI-Fix/blob/5858485e367106cc74bf36662d020038af88867f/userChrome.css#L390-L434
- https://github.com/black7375/Firefox-UI-Fix/blob/5858485e367106cc74bf36662d020038af88867f/userChrome.css#L390-L467

or Refer this
- https://github.com/black7375/Firefox-UI-Fix/compare/hide-closebutton-at-pinned

</details>

### Audio Label Show
**Before - After**

![No Audio Label](https://user-images.githubusercontent.com/25581533/120107145-5eae7200-c14f-11eb-919b-dae24922e084.png)
![Show Audio Label](https://user-images.githubusercontent.com/25581533/120107276-f8761f00-c14f-11eb-9655-2f7cef887b95.png)

**Apply**

- `userChrome.tab.sound_show_label` to `true`

<details><summary><b>Legacy</b></summary>

Replace https://github.com/black7375/Firefox-UI-Fix/blob/0cb6302488ff311cc01dcce2df397439e02b4387/userChrome.css#L281-L283

```css
.tab-secondary-label:is([soundplaying], [muted], [activemedia-blocked], [pictureinpicture]){
  display: -moz-box !important;
}
```

</details>

### Center Tab Label

Refer: [issue #71](https://github.com/black7375/Firefox-UI-Fix/issues/71)

**Before - After**

![original label](https://user-images.githubusercontent.com/25581533/124237128-b94c3c80-db06-11eb-8dee-3f15210c4d2e.png)
![centered label](https://user-images.githubusercontent.com/25581533/124236130-a127ed80-db05-11eb-9f8a-9233c34a0d21.png)

**Apply**

- `userChrome.tab.centered_label` to `true`

<details><summary><b>Legacy</b></summary>

Use this code:
```css
/* Based on https://github.com/MrOtherGuy/firefox-csshacks/blob/master/chrome/centered_tab_label.css */
.tab-label-container{ display: grid; justify-content: safe center; align-items: safe center; }
.tab-label,.tab-secondary-label{ overflow: hidden; }

.tabbrowser-tab[selected]:not(:hover) .tab-label-container:not([textoverflow]),
.tabbrowser-tab:not(:hover,[pinned]) .tab-label-container:not([textoverflow]) { margin-inline-end: 5px; }

#tabbrowser-tabs[closebuttons="activetab"] .tabbrowser-tab:not(:hover,[pinned]) .tab-label-container:not([textoverflow]) { margin-inline-end: 1px; }
#tabbrowser-tabs[closebuttons="activetab"] .tabbrowser-tab:not([selected]):not(:hover, [pinned]) .tab-label-container:not([textoverflow]) { margin-inline-end: 19px; }
```

</details>

## Panel
### Panel Separator

Refer: [#148](https://github.com/black7375/Firefox-UI-Fix/issues/148), [#33](https://github.com/black7375/Firefox-UI-Fix/issues/33)

**Before - After**

![Panel Strip](https://user-images.githubusercontent.com/25581533/185268324-6c7d2018-130d-49f5-ba09-121f6d6ba34a.png)
![Panel Strip Removed](https://user-images.githubusercontent.com/25581533/185268455-dc163caf-1dff-4509-a7b7-7c727284bdc3.png)
![Full width Panel Strip](https://user-images.githubusercontent.com/25581533/185269209-e3196729-c030-4bc9-86bd-4f94b2d746b1.png)

- Before
- After (Remove strip)
- After (Full width separator)

**Apply**

- `userChrome.panel.remove_strip` to `true`
- `userChrome.panel.full_width_separator` to `true`

<details><summary><b>Legacy</b></summary>

```css
/* Remove panel strip */
#appMenu-fxa-separator {
  display: none;
}
```

</details>

### Full width padding

**Before - After**

![image](https://user-images.githubusercontent.com/25581533/185269933-5b19d1b4-99fc-4310-96e5-644073533436.png)
![image](https://user-images.githubusercontent.com/25581533/185269357-4d33083d-b34d-41ca-859d-ba8610f80037.png)

**Apply**

- `userChrome.panel.full_width_padding` to `true`

## Full Screen
### Defaults
- `userChrome.fullscreen.overlap`
- `userChrome.fullscreen.show_bookmarkbar`

## Icons
### Defaults
- `userChrome.icon.library`
- `userChrome.icon.panel`
- `userChrome.icon.menu`
- `userChrome.icon.context_menu`
- `userChrome.icon.global_menu`
- `userChrome.icon.global_menubar`

### Remove Menubar Icon

**Before - After**

![image](https://user-images.githubusercontent.com/25581533/131792064-f768dca3-0a75-472c-8803-9412fcd70466.png)
![image](https://user-images.githubusercontent.com/25581533/131792151-35d9298c-161b-4b55-97a0-ad31abf82ad2.png)


**Apply**

- `userChrome.padding.global_menubar` to `false`
- `userChrome.icon.global_menubar` to `false`

<details><summary><b>Legacy</b></summary>

Remove this code
- https://github.com/black7375/Firefox-UI-Fix/blob/7acbf850ec212602c5845b640a2fb887e8d93bc9/userChrome.css#L2590
- https://github.com/black7375/Firefox-UI-Fix/blob/7acbf850ec212602c5845b640a2fb887e8d93bc9/userChrome.css#L2634-L2647
- https://github.com/black7375/Firefox-UI-Fix/blob/7acbf850ec212602c5845b640a2fb887e8d93bc9/userChrome.css#L3515-L3537

</details>

### Account Panel Layout
**Original**

![Account Panel Original](https://user-images.githubusercontent.com/25581533/120108306-265d6280-c154-11eb-8a20-0d8ebe64184a.png)

<details><summary><b>Legacy</b></summary>

Replace Target: https://github.com/black7375/Firefox-UI-Fix/blob/5858485e367106cc74bf36662d020038af88867f/userChrome.css#L685-L689

</details>

**Image to right**

![Image to right](https://user-images.githubusercontent.com/25581533/120108311-2b221680-c154-11eb-97f2-e4b6a5fd47c3.png)

- `userChrome.icon.account_image_to_right` to `true`

<details><summary><b>Legacy</b></summary>

```css
  #fxa-menu-avatar {
    display: -moz-inline-box !important;
    margin-inline-end: var(--arrowpanel-menuitem-padding);
    -moz-box-ordinal-group: 2 !important;
  }
```

</details>

**Text to right**

![Text to Right](https://user-images.githubusercontent.com/25581533/120108331-39703280-c154-11eb-9a8a-ccf67b3fbbf5.png)

- `userChrome.icon.account_label_to_right` to `true`

<details><summary><b>Legacy</b></summary>

```css
  #fxa-menu-avatar {
    display: -moz-inline-box !important;
    margin-inline-end: var(--arrowpanel-menuitem-padding);
  }
  #fxa-menu-header-title, #fxa-menu-header-description {
    text-align: right;
  }
```

</details>

**Both to right**

![Both to Right](https://user-images.githubusercontent.com/25581533/120108325-35441500-c154-11eb-8470-0f9ae6296c1b.png)

- `userChrome.icon.account_image_to_right` to `true`
- `userChrome.icon.account_label_to_right` to `true`

<details><summary><b>Legacy</b></summary>

```css
  #fxa-menu-avatar {
    display: -moz-inline-box !important;
    margin-inline-end: var(--arrowpanel-menuitem-padding);
    -moz-box-ordinal-group: 2 !important;
  }
  #fxa-menu-header-title, #fxa-menu-header-description {
    text-align: right;
  }
```

</details>

### Full icon menu

The goal is to fill all the menus with icons, but we still missed some things.  
We wait for your contribution.

Refer: [issue #412](https://github.com/black7375/Firefox-UI-Fix/issues/412)

**Before - After**

![Menu](https://user-images.githubusercontent.com/25581533/185272646-1f55011f-5e06-47b8-bb4c-945a89f7ee2a.png)
![Full icon Menu](https://user-images.githubusercontent.com/25581533/185272889-ec6ae1f2-55e3-4754-9278-876cb2807fb6.png)

**Apply**

- `userChrome.icon.menu.full` to `true`

### Global menu at Mac

Due to some bugs, it is not enabled by default.

**Before - After**

![No global icons](https://user-images.githubusercontent.com/25581533/185273872-ff24e5e8-a41d-467e-92d1-49f9f2981ff2.png)
![Global icon](https://user-images.githubusercontent.com/25581533/185273869-9d2db41e-10b3-4dfb-b537-c1e3c0f97508.png)

**Apply**

- `userChrome.icon.global_menu.mac` to `true`

## Media Player
### Defaults
- `userContent.player.ui`
- `userContent.player.icon`
- `userContent.player.noaudio`
- `userContent.player.size`
- `userContent.player.click_to_play`
- `userContent.player.animate`

### Two Line
![image](https://user-images.githubusercontent.com/25581533/185268324-6c7d2018-130d-49f5-ba09-121f6d6ba34a.png)
![image](https://user-images.githubusercontent.com/25581533/185268455-dc163caf-1dff-4509-a7b7-7c727284bdc3.png)

**Before - After**

![image](https://user-images.githubusercontent.com/25581533/154871502-e2ea01df-92a4-48ff-95c1-901bfeeefa2d.png)
![image](https://user-images.githubusercontent.com/25581533/154871507-a8f0801e-677b-4b81-a295-6f122b4ba7f8.png)

**Apply**

- `userContent.player.ui.twoline` to `true`

## New Tab
### Defaults
- `userContent.newTab.field_border`
- `userContent.newTab.full_icon`
- `userContent.newTab.animate`
- `userContent.newTab.pocket_to_last`
- `userContent.newTab.searchbar`

## Page
### Defaults
- `userContent.page.illustration`
- `userContent.page.proton_color`
- `userContent.page.dark_mode`
  - Need `userContent.page.proton_color`
- `userContent.page.proton`
  - Need `userContent.page.proton_color`

### Accent Page Colors

**Before - Blue - System**

![Original Accent Page](https://user-images.githubusercontent.com/25581533/185068601-b57a81ae-d3f0-4e20-a0e9-9fb1abe22408.png)
![Blue Accent Page](https://user-images.githubusercontent.com/25581533/185067823-e747f414-9183-4efb-9d6e-e9b513028ffe.png)
![System Accent Page](https://user-images.githubusercontent.com/25581533/185068835-db879743-e8d7-4680-8fe5-2b7ec4c8ecc3.png)

**Apply**

- Blue Accent: `userContent.page.proton_color.dark_blue_accent` to `true`
- System Accent: `userContent.page.proton_color.system_accent` to `true`