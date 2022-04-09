
---

:bell::bell:  Various flags are exclusively for `v5.0.0`.

Previous versions must edit the code directly by referring to Legacy tips.

---

## Reddit Support Threads

- [Firefox 89.0 release (Proton UI): let's help each other make the transition! (support thread)
](https://www.reddit.com/r/firefox/comments/npdb3p/firefox_890_release_proton_ui_lets_help_each/)
- [Download Behavior FF v98 above](https://www.reddit.com/r/firefox/comments/tdohiy/firefox_98_download_manager_support_thread/)
  - https://support.mozilla.org/en-US/forums/contributors/715624?last=83071#post-83070
- [Linux VA-API](https://www.reddit.com/r/firefox/comments/r5wilh/the_road_to_vaapi_on_linux_by_default_looks/)

## Sync UI

Refer:
- https://support.mozilla.org/en-US/kb/sync-custom-preferences
- https://firefox-source-docs.mozilla.org/modules/libpref/index.html#sync

**Apply**
- `services.sync.prefs.dangerously_allow_arbitrary` to `true`
- `services.sync.prefs.sync.browser.uiCustomization.state` to `true`
- `services.sync.prefs.sync.browser.uidensity` to `true`

## Privacy

Please refer to the following settings:

- [arkenfox/user.js](https://github.com/arkenfox/user.js/)
- [pyllyukko/user.js](https://github.com/pyllyukko/user.js/)
- [Narsil/desktop_user.js](https://git.nixnet.services/Narsil/desktop_user.js)
- [LibreWolf settings](https://gitlab.com/librewolf-community/settings)

## Only Sharpen Scrolling

**Before - After**

Refer: https://github.com/black7375/Firefox-UI-Fix/issues/188

Other refs:
- https://www.reddit.com/r/firefox/comments/kojli8/actually_smooth_scrolling_for_firefox_now/
- https://www.reddit.com/r/firefox/comments/oqrejt/every_week_or_so_i_have_to_go_into_aboutconfig/
- https://www.reddit.com/r/archlinux/comments/p2gngf/firefox_91_overrides_the_systems_scroll_settings/

**Apply**

https://github.com/black7375/Firefox-UI-Fix/blob/9ae9cc29e8e7549b85570977982544c1cc0bad5d/user.js#L193-L198

<details><summary><b>Legacy</b></summary>

Add this codes at `user.js`

```js
//         Pref                                             Value      Original
user_pref("mousewheel.min_line_scroll_amount",                 10); //        5
user_pref("general.smoothScroll.mouseWheel.durationMinMS",     80); //       50
user_pref("general.smoothScroll.currentVelocityWeighting", "0.15"); //   "0.25"
user_pref("general.smoothScroll.stopDecelerationWeighting", "0.6"); //    "0.4"
```
</details>


## Smooth Scrolling

Refer: https://github.com/black7375/Firefox-UI-Fix/issues/188

**Apply**

<details><summary><b>Legacy</b></summary>

Add this codes at `user.js`

```js
// ** Scrolling Options ********************************************************
// based on natural smooth scrolling v2 by aveyo
// this preset will reset couple extra variables for consistency
//         Pref                                              Value                 Original
user_pref("apz.allow_zooming",                               true);            ///     true
user_pref("apz.force_disable_desktop_zooming_scrollbars",   false);            ///    false
user_pref("apz.paint_skipping.enabled",                      true);            ///     true
user_pref("apz.windows.use_direct_manipulation",             true);            ///     true
user_pref("dom.event.wheel-deltaMode-lines.always-disabled", true);            ///    false
user_pref("general.smoothScroll.currentVelocityWeighting", "0.12");            ///   "0.25" <- 1. If scroll too slow, set to "0.15"
user_pref("general.smoothScroll.durationToIntervalRatio",    1000);            ///      200
user_pref("general.smoothScroll.lines.durationMaxMS",         100);            ///      150
user_pref("general.smoothScroll.lines.durationMinMS",           0);            ///      150
user_pref("general.smoothScroll.mouseWheel.durationMaxMS",    100);            ///      200
user_pref("general.smoothScroll.mouseWheel.durationMinMS",      0);            ///       50
user_pref("general.smoothScroll.mouseWheel.migrationPercent", 100);            ///      100
user_pref("general.smoothScroll.msdPhysics.continuousMotionMaxDeltaMS", 12);   ///      120
user_pref("general.smoothScroll.msdPhysics.enabled",                  true);   ///    false
user_pref("general.smoothScroll.msdPhysics.motionBeginSpringConstant", 200);   ///     1250
user_pref("general.smoothScroll.msdPhysics.regularSpringConstant",     200);   ///     1000
user_pref("general.smoothScroll.msdPhysics.slowdownMinDeltaMS",         10);   ///       12
user_pref("general.smoothScroll.msdPhysics.slowdownMinDeltaRatio",  "1.20");   ///    "1.3"
user_pref("general.smoothScroll.msdPhysics.slowdownSpringConstant",   1000);   ///     2000
user_pref("general.smoothScroll.other.durationMaxMS",         100);            ///      150
user_pref("general.smoothScroll.other.durationMinMS",           0);            ///      150
user_pref("general.smoothScroll.pages.durationMaxMS",         100);            ///      150
user_pref("general.smoothScroll.pages.durationMinMS",           0);            ///      150
user_pref("general.smoothScroll.pixels.durationMaxMS",        100);            ///      150
user_pref("general.smoothScroll.pixels.durationMinMS",          0);            ///      150
user_pref("general.smoothScroll.scrollbars.durationMaxMS",    100);            ///      150
user_pref("general.smoothScroll.scrollbars.durationMinMS",      0);            ///      150
user_pref("general.smoothScroll.stopDecelerationWeighting", "0.6");            ///    "0.4"
user_pref("layers.async-pan-zoom.enabled",                   true);            ///     true
user_pref("layout.css.scroll-behavior.spring-constant",   "250.0");            ///   "250.0"
user_pref("mousewheel.acceleration.factor",                     3);            ///       10
user_pref("mousewheel.acceleration.start",                     -1);            ///       -1
user_pref("mousewheel.default.delta_multiplier_x",            100);            ///      100
user_pref("mousewheel.default.delta_multiplier_y",            100);            ///      100
user_pref("mousewheel.default.delta_multiplier_z",            100);            ///      100
user_pref("mousewheel.min_line_scroll_amount",                  0);            ///        5
user_pref("mousewheel.system_scroll_override.enabled",       true);            ///     true <- 2. If scroll too fast, set to false
user_pref("mousewheel.system_scroll_override_on_root_content.enabled", false); ///     true
user_pref("mousewheel.transaction.timeout",                  1500);            ///     1500
user_pref("toolkit.scrollbox.horizontalScrollDistance",         4);            ///        5
user_pref("toolkit.scrollbox.verticalScrollDistance",           3);            ///        3
```

</details>

## System Accent Color
- `-moz-accent-color`: Accent Color
- `-moz-accent-color-foreground`: Accent Color with text color

more info: https://github.com/Guerra24/Firefox-UWP-Style

## Photon Icons

Search & replace from
- https://github.com/FirefoxUX/photon-icons

## Firefox in KDE

**Before - After**

![Tabs drawin Title Bar](https://user-images.githubusercontent.com/25581533/120124809-947e4580-c1a5-11eb-8326-7124069cac94.png)
![Title Bar](https://user-images.githubusercontent.com/25581533/120124803-8cbea100-c1a5-11eb-8934-99d4355c1a85.png)


**Apply**

- `browser.tabs.inTitlebar` to `1` (FF v96 Above)
- `browser.tabs.drawInTitlebar` to `false` (FF v95 Below)

## Audio Label Show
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

## Always Show Tab Icon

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

## Always show close button on background tab only on hover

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

## Remove Closed Button at Pinned Tab
**Before - After**

![Close Button Removed](https://user-images.githubusercontent.com/77958663/119453060-9d1be980-bd69-11eb-8217-4279b260ad5e.png)
![Close Button](https://user-images.githubusercontent.com/25581533/120107795-e4332180-c151-11eb-88df-80bfaba365b6.png)

**Apply**

- `userChrome.tab.close_button_at_pinned` to `true`

<details><summary><b>Legacy</b></summary>

Refer this code
- https://github.com/black7375/Firefox-UI-Fix/blob/5858485e367106cc74bf36662d020038af88867f/userChrome.css#L390-L434
- https://github.com/black7375/Firefox-UI-Fix/blob/5858485e367106cc74bf36662d020038af88867f/userChrome.css#L390-L467

or Refer this
- https://github.com/black7375/Firefox-UI-Fix/compare/hide-closebutton-at-pinned

</details>

## Restore Megabar
**Before - After**

![Current Megabar](https://user-images.githubusercontent.com/25581533/121616225-03835600-ca52-11eb-854c-f238f81c1db3.png)
![Restore Megabar](https://user-images.githubusercontent.com/25581533/121616280-21e95180-ca52-11eb-9a85-4386acf1bfd7.png)

**Apply**

- `userChrome.padding.urlView_expanding` to `true`
- `userChrome.padding.urlView_result` to `true`
- `userChrome.urlView.move_icon_to_left` to `true`
- `userChrome.urlView.go_button_when_typing` to `true`
- `userChrome.urlView.always_show_page_actions` to `true`

<details><summary><b>Legacy</b></summary>

Use this code:
- https://github.com/WesleyBranton/Remove-Firefox-Megabar/blob/master/remove_megabar.css

</details>

## Center Tab Label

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

## Drag Space

Refer: [issue #210](https://github.com/black7375/Firefox-UI-Fix/issues/210)

**Before-After**

![Non drag space](https://user-images.githubusercontent.com/25581533/136696285-f2cca267-c2a4-434c-a636-4abe7c601afe.png)
![Drag space](https://user-images.githubusercontent.com/25581533/136696260-c9aab69a-e859-410b-b9f1-6f272eca5571.png)

**Apply**

- `userChrome.padding.drag_space` to `true`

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

## First tab space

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

## Tabs on bottom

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

## Account Panel Layout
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

## Reduce menu padding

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

## Remove Menubar Icon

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

## Remove Close Button at Hover
![Hover close button](https://user-images.githubusercontent.com/25581533/129666378-42d7a817-255e-4139-80c2-f0c5d1b5d68c.png)

**Apply**

- `userChrome.tab.close_button_at_hover` to `false`

<details><summary><b>Legacy</b></summary>

Remove this code
- https://github.com/black7375/Firefox-UI-Fix/blob/bcac6caf338b5aaed798ccae4cbdab97f0342298/userChrome.css#L1304-L1312

</details>

## Remove Panel Strip

Refer: [#148](https://github.com/black7375/Firefox-UI-Fix/issues/148), [#33](https://github.com/black7375/Firefox-UI-Fix/issues/33)

**Before - After**

![Panel Strip](https://user-images.githubusercontent.com/15121782/129254488-32e4564b-0d8b-474f-a176-9fabb2bfad38.png)
![Panel Strip Removed](https://user-images.githubusercontent.com/15121782/129254708-309a829a-42ec-4539-80cf-5b112c98fde2.png)

**Apply**

- `userChrome.panel.remove_strip` to `true`

<details><summary><b>Legacy</b></summary>

```css
#appMenu-fxa-separator {
  display: none;
}
```

</details>

## Remove Panel Animation

**Before - After**

![Penel Animation](https://user-images.githubusercontent.com/25581533/120108041-ef3a8180-c152-11eb-8bb4-358f3b63f8be.gif)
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

## Back to the original download panel

**Apply**

- `userChrome.decoration.download_panel` to `false`

<details><summary><b>Legacy</b></summary>

Remove this code
- https://github.com/black7375/Firefox-UI-Fix/blob/c40b4e28fd97e233d75d633ed68a0667ede2da09/userChrome.css#L395-L443

</details>

## Photon like Tab
You can just use https://github.com/black7375/Firefox-UI-Fix/tree/photon-like-tab
![Photon like Tabbar](https://user-images.githubusercontent.com/25581533/119920351-bb493b80-bf5b-11eb-8d51-1ee2bba27a1e.png)

### Tab Width like Photon

- `userChrome.tab.lepton_like_padding` to `false`
- `userChrome.tab.photon_like_padding` to `true`

<details><summary><b>Legacy</b></summary>

Replace https://github.com/black7375/Firefox-UI-Fix/blob/0cb6302488ff311cc01dcce2df397439e02b4387/userChrome.css#L81-L83

```css
.tabbrowser-tab[fadein]:not([pinned]):not([style*="max-width"]) {
  max-width: 225px !important;
}
```

</details>

### Tab Height like Photon

<details><summary><b>Legacy</b></summary>

Replace https://github.com/black7375/Firefox-UI-Fix/blob/0cb6302488ff311cc01dcce2df397439e02b4387/userChrome.css#L99-L111

```css
  #TabsToolbar {
    --toolbarbutton-inner-padding: 8px; /* Original: calc((var(--tab-min-height) - 16px) / 2) = 10px */
  }

  /* Toolbar Height */
  #TabsToolbar
  .toolbar-items, .tabbrowser-tab,
  .titlebar-buttonbox-container {
    max-height: 34px !important;
  }

  :root[uidensity=compact] #TabsToolbar,
  :root[uidensity=compact] .toolbar-items, .tabbrowser-tab
  :root[uidensity=compact] .titlebar-buttonbox-container {
    max-height: 30px !important;
  }
  :root[uidensity=touch] #TabsToolbar,
  :root[uidensity=touch] .toolbar-items, .tabbrowser-tab
  :root[uidensity=touch] .titlebar-buttonbox-container {
    max-height: 42px !important;
  }

  /* Top Margin */
  .tab-background, .tab-content {
    margin-top: 0 !important;
  }

  /* New Tab Icon - Size Fix */
  :root:not([uidensity=touch]) #tabs-newtab-button > .toolbarbutton-icon  {
    padding-top: 8px !important;
    padding-bottom: 8px !important;
  }
```

</details>

### Context Line like Photon

- `userChrome.tab.photon_like_contextline` to `true`

<details><summary><b>Legacy</b></summary>

```css
.tab-context-line {
  display: -moz-inline-box !important;
  height: 2px !important;
  border-radius: var(--tab-border-radius, 4px) var(--tab-border-radius, 4px) 0 0 !important;
}

.tabbrowser-tab:is([selected], [multiselected]) .tab-context-line {
  background-color: rgb(10, 132, 255) !important; /* Photon like color
                                                     Default: var(--tab-line-color, rgb(10, 132, 255))
                                                     Automatic: color-mix(in srgb, var(--button-primary-bgcolor) 80%, transparent) */
}

.tabbrowser-tab:hover:not([selected="true"], [multiselected]) > .tab-stack > .tab-background > .tab-context-line {
  background-color: rgba(0,0,0,.2) !important;
  opacity: 1 !important;
  transform: none !important;
}
#TabsToolbar[brighttext] .tabbrowser-tab:hover:not([selected="true"], [multiselected]) > .tab-stack > .tab-background > .tab-context-line {
  background-color: rgba(255,255,255,.2) !important;
}

.tabbrowser-tab:not([selected="true"], [multiselected]) .tab-context-line {
  opacity: 0 !important;
  transform: scaleX(0) !important;
}
.tabbrowser-tab:not([selected="true"], [multiselected]) .tab-context-line {
  transition: transform 250ms var(--animation-easing-function), opacity 250ms var(--animation-easing-function) !important; /* --animation-easing-function: cubic-bezier(.07, .95, 0, 1); */
}
```

</details>

### Right Angle Tab Shape like Photon

- `userChrome.tab.box_shadow` to `false`
- `userChrome.tab.bottom_rounded_corner` to `false`
- `userChrome.rounding.square_tab` to `true`

<details><summary><b>Legacy</b></summary>

Replace https://github.com/black7375/Firefox-UI-Fix/blob/0cb6302488ff311cc01dcce2df397439e02b4387/userChrome.css#L10

```
:root {
  --proton-tab-block-margin: 0px !important;
  --tab-border-radius: 0px !important;
}
```

and remove Bottom rounded corner
https://github.com/black7375/Firefox-UI-Fix/blob/00b7d9fc123060a7448ad37f714c5242996de5b5/userChrome.css#L167-L204

</details>

### Tab Divide Line(seperator) like Photon

- `userChrome.tab.static_separator` to `true`

<details><summary><b>Legacy</b></summary>

Replace to https://github.com/black7375/Firefox-UI-Fix/blob/0cb6302488ff311cc01dcce2df397439e02b4387/userChrome.css#L222-L259

```css
.tabbrowser-tab::after, #tabbrowser-tabs[movingtab] > #tabbrowser-arrowscrollbox > .tabbrowser-tab[visuallyselected]::before {
  content: "";
  display: block;
}
.tabbrowser-tab::after, .tabbrowser-tab::before {
  border-left: 1px solid var(--lwt-background-tab-separator-color, currentColor) !important;
  margin-block: 5px 4px !important;
  opacity: 0.3 !important;
}
.tabbrowser-tab::before {
  margin-inline-start: -1px !important;
}

:root[tabsintitlebar]:not([extradragspace]) #toolbar-menubar[autohide="true"] + #TabsToolbar .tabbrowser-tab::after, .tabbrowser-tab:hover::after, #tabbrowser-tabs:not([movingtab]) > #tabbrowser-arrowscrollbox > .tabbrowser-tab[beforehovered]::after, .tabbrowser-tab[multiselected]::after, #tabbrowser-tabs:not([movingtab]) > #tabbrowser-arrowscrollbox > .tabbrowser-tab[before-multiselected]::after {
  margin-top: var(--tabs-top-border-width) !important;
  margin-bottom: 0 !important;
}

/* Selected - Hide */
#tabbrowser-tabs:not([movingtab]) > #tabbrowser-arrowscrollbox > .tabbrowser-tab[beforeselected-visible]::after, #tabbrowser-tabs[movingtab] > #tabbrowser-arrowscrollbox > .tabbrowser-tab[visuallyselected]::before, .tabbrowser-tab[visuallyselected]::after {
  border-color: var(--tabs-border-color) !important;
  margin-top: 0 !important;
  margin-bottom: var(--tabs-navbar-shadow-size) !important;
  opacity: 1 !important;
}
```

</details>

## Photon like Panel
You can just use https://github.com/black7375/Firefox-UI-Fix/tree/photon-like-panel

![photon like panel](https://user-images.githubusercontent.com/25581533/119942659-9ff12700-bf81-11eb-832f-8de2601baf84.png)

- `userChrome.icon.panel_sparse` to `true`

<details><summary><b>Legacy</b></summary>

Replace https://github.com/black7375/Firefox-UI-Fix/blob/d989be1c59c4f8b862ff40cc6e0d9f7938d2b5ce/userChrome.css#L560-L676

```css
/* Padding */
:root {
  --arrowpanel-menublank-padding: calc(var(--arrowpanel-menuicon-padding) * 2 + 8px) !important;
  --arrowpanel-menuimageblank-padding: calc(var(--arrowpanel-menuitem-padding) - 2px) !important;

  /* Blank Menu Left Padding */
  --arrowpanel-menuimageblank-padding-horizontal: calc(var(--arrowpanel-menublank-padding) - 3px) !important;
  --arrowpanel-menuitemblank-padding: calc(var(--arrowpanel-menuitem-padding) + 1px) !important;
}

.subviewbutton > .toolbarbutton-text {
  padding-inline-start: var(--arrowpanel-menuicon-padding) !important;
}
#panelMenu_bookmarksMenu .subviewbutton[disabled=true] .toolbarbutton-text,
#appMenu_historyMenu     .subviewbutton[disabled=true] .toolbarbutton-text {
  padding-inline-start: var(--arrowpanel-menublank-padding) !important;
}
#appMenu-proton-update-banner .toolbarbutton-text {
  margin-inline-start: 0 !important;
}

#appMenu-multiView .subviewbutton::before,
#appMenu-proton-update-banner::before {
  display: -moz-inline-box;
  margin-inline-end: var(--arrowpanel-menuicon-padding);
  width:  16px !important;
  height: 16px !important;
}
#appMenu-proton-update-banner {
  margin-bottom: 2px !important;
}
#appMenu-proton-update-banner::before {
  margin-inline-start: var(--arrowpanel-menuitem-padding) !important;
}
#appMenu-fxa-status2,
#appMenu-zoom-controls2 {
  align-items: center;
  padding-top:    var(--arrowpanel-menuimageblank-padding) !important;
  padding-bottom: var(--arrowpanel-menuimageblank-padding) !important;
}
#appMenu-zoom-controls2::before {
  margin-inline-end: 0 !important;
}

/* Icons Color */
#appMenu-multiView .subviewbutton::before,
#appMenu-proton-update-banner::before,
.subviewbutton > image {
  fill: currentColor !important;
  fill-opacity: var(--toolbarbutton-icon-fill-opacity) !important;
  -moz-context-properties: fill !important;
}

/* Panel - Main */
#appMenu-proton-update-banner::before {
  content: url(chrome://browser/skin/whatsnew.svg);
}
#appMenu-fxa-status2::before { /* Don't exist img tag */
  content: url(chrome://browser/skin/fxa/avatar-empty.svg);
}
#appMenu-fxa-status2[fxastatus=signedin]::before { /* Don't exist img tag */
  display: none;
}
#appMenu-fxa-status2[fxastatus=signedin] #appMenu-fxa-label2::before {
  /* url("https://profile.accounts.firefox.com/v1/avatar/a") */
  content: '';
  background-image: var(--avatar-image-url) !important;
}

#appMenu-new-tab-button2,           /* Seperate */
#appMenu-passwords-button,          /* Seperate */
#appMenu-extensions-themes-button,
#appMenu-save-file-button2,         /* Seperate */
#appMenu-find-button2,
#appMenu-more-button2,              /* Seperate */
#appMenu-help-button2,
#appMenu-quit-button2               /* Seperate */ {

  padding-top: var(--arrowpanel-menuitemblank-padding) !important;
  padding-bottom: var(--arrowpanel-menuitemblank-padding) !important;
}
#appMenu-zoom-controls2 {
  padding-inline-start: var(--arrowpanel-menuimageblank-padding-horizontal) !important;
}

#appMenu-new-window-button2 {
  list-style-image: url(chrome://browser/skin/window.svg);
}
#appMenu-new-private-window-button2 {
  list-style-image: url(chrome://browser/skin/privateBrowsing.svg);
}

#appMenu-bookmarks-button{
  list-style-image: url(chrome://browser/skin/bookmark.svg);
}
#appMenu-history-button {
  list-style-image: url(chrome://browser/skin/history.svg);
}
#appMenu-downloads-button {
  list-style-image: url(chrome://browser/skin/downloads/downloads.svg);
}

#appMenu-print-button2 {
  list-style-image: url(chrome://global/skin/icons/print.svg);
}

#appMenu-settings-button {
  list-style-image: url(chrome://global/skin/icons/settings.svg);
}
```

</details>