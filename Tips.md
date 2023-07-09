
---

:bell::bell:  Various flags are exclusively for `v5.0.0`.

Previous versions must edit the code directly by referring to Legacy tips.

---

## Reddit Support Threads

- [Firefox 89.0 release (Proton UI): let's help each other make the transition! (support thread)
](https://www.reddit.com/r/firefox/comments/npdb3p/firefox_890_release_proton_ui_lets_help_each/)
- [Linux VA-API](https://www.reddit.com/r/firefox/comments/r5wilh/the_road_to_vaapi_on_linux_by_default_looks/)
- [Bringing back your preferred colorways](https://www.reddit.com/r/firefox/comments/uq26ao/bringing_back_your_preferred_colorways/)

## Sync UI

![Sync](https://user-images.githubusercontent.com/25581533/162106009-85f8efe6-c310-488b-9940-763b6e7dd271.png)

Refer:
- https://support.mozilla.org/en-US/kb/sync-custom-preferences
- https://firefox-source-docs.mozilla.org/modules/libpref/index.html#sync

**Apply**
- `services.sync.prefs.dangerously_allow_arbitrary` to `true`
- `services.sync.prefs.sync.browser.uiCustomization.state` to `true`
- `services.sync.prefs.sync.browser.uidensity` to `true`

## Rollback to Donwnload Behavior

Refer:
- [Download Behavior FF v98 above](https://www.reddit.com/r/firefox/comments/tdohiy/firefox_98_download_manager_support_thread/)
  - https://support.mozilla.org/en-US/forums/contributors/715624?last=83071#post-83070
- https://connect.mozilla.org/t5/ideas/choose-how-firefox-handles-the-files-you-download-from-the-web/idi-p/897

**Apply**

- `browser.download.improvements_to_download_panel` to `false`
- `browser.download.start_downloads_in_tmp_dir` to `true`

## Privacy

![privacy](https://user-images.githubusercontent.com/25581533/209564684-2a320d31-ebe4-419a-bd0b-13104e96949a.png)

Please refer to the following settings:

- [arkenfox/user.js](https://github.com/arkenfox/user.js/)
- [pyllyukko/user.js](https://github.com/pyllyukko/user.js/)
- [Narsil/desktop_user.js](https://git.nixnet.services/Narsil/desktop_user.js)
- [LibreWolf settings](https://gitlab.com/librewolf-community/settings)
- [BetterFox](https://github.com/yokoffing/Better-Fox)
- [Disable Firefox Telemetry and Data Collection](https://github.com/K3V1991/Disable-Firefox-Telemetry-and-Data-Collection)

## Cookie Banner

![image](https://user-images.githubusercontent.com/25581533/209565430-38c2c61a-c821-4d25-bafa-4dfd13a7905a.png)
![image](https://user-images.githubusercontent.com/25581533/209565442-3b659675-4d0c-49cf-a773-c7bffed3e47a.png)

**Apply**
- [Cookie Banner Handling](https://community.mozilla.org/en/campaigns/firefox-cookie-banner-handling/)
  - `cookiebanners.service.mode` to `2`
  - `cookiebanners.service.mode.privateBrowsing` to `2`
- [Cookie Banner Hide](https://www.i-dont-care-about-cookies.eu/)
  - Download [Addon](https://addons.mozilla.org/en-US/firefox/addon/istilldontcareaboutcookies/) or Add [filter](https://www.i-dont-care-about-cookies.eu/abp/)

## Another Cool Themes

![CSS Store](https://user-images.githubusercontent.com/25581533/209564852-d45c35f1-f89f-4d3d-96eb-9a6c1f1a8a72.png)

- [FirefoxCSS Store](https://firefoxcss-store.github.io/)
- [WaveFox](https://github.com/QNetITQ/WaveFox)
- [quietfoxReborn](https://github.com/TheGITofTeo997/quietfoxReborn)
- [duskFox](https://github.com/aminomancer/uc.css.js)
- [Classic Theme](https://github.com/Aris-t2/CustomCSSforFx)
- [MaterialFox](https://github.com/muckSponge/MaterialFox)
- [Firefox GNOME theme](https://github.com/rafaelmardojai/firefox-gnome-theme)
- [Firefox UWP Style](https://github.com/Guerra24/Firefox-UWP-Style)
- [EdgeFox](https://github.com/23Bluemaster23/EdgeFox), [Edge-Frfox](https://github.com/bmFtZQ/Edge-FrFox)
- [Firefox Safari theme](https://github.com/vinceliuice/WhiteSur-gtk-theme/tree/master/src/other/firefox), [Firefox WhiteSur theme](https://github.com/adamxweb/WhiteSurFirefoxThemeMacOS)
- [Opera-Gx Theme to Firefox Css](https://github.com/Godiesc/opera-gx)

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

## Customize Context Menu

I don't think it's my project scope.

See:
- https://github.com/stonecrusher/simpleMenuWizard

## Windows10 Native Menu

![image](https://user-images.githubusercontent.com/25581533/208764903-64c2cc50-a5da-48e2-bac9-a601fb89b91e.png)

**Apply**

- `browser.display.windows.non_native_menus` to `0`

## Theme
### Blue accent color

![image](https://user-images.githubusercontent.com/25581533/163772304-1acabf5a-63f5-4a81-9277-e057fd76a063.png)

- `userChrome.theme.proton_color.dark_blue_accent` to `true`
- `userContent.page.proton_color.dark_blue_accent` to `true`
  - Conflict with `userContent.page.proton_color.system_accent`

### System accent color

![image](https://user-images.githubusercontent.com/25581533/163772017-c3a04f9e-4d76-4ac5-92f4-9f953be5f761.png)
- `userContent.page.proton_color.system_accent`
  - Conflict with `userContent.page.proton_color.dark_blue_accent`
  - `widget.non-native-theme.use-theme-accent` to `true`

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

## Back to the original download panel

**Apply**

- `userChrome.decoration.download_panel` to `false`

<details><summary><b>Legacy</b></summary>

Remove this code
- https://github.com/black7375/Firefox-UI-Fix/blob/c40b4e28fd97e233d75d633ed68a0667ede2da09/userChrome.css#L395-L443

</details>

## Photon like Tab

![Photon like Tabbar](https://user-images.githubusercontent.com/25581533/119920351-bb493b80-bf5b-11eb-8d51-1ee2bba27a1e.png)

- `userChrome.tab.photon_like_padding` to `true` (at `user.js`)
  - `userChrome.tab.lepton_like_padding` to `false` (at `user.js`)
- `userChrome.tab.static_separator` to `true` (at `user.js`)
  - `userChrome.tab.dynamic_separtor` to `false` (at `user.js`)
- `userChrome.tab.box_shadow` to `false` (at `user.js`)
- `userChrome.tab.bottom_rounded_corner` to `false` (at `user.js`)
- `userChrome.tab.photon_like_contextline` to `true` (at `user.js`)
- `userChrome.rounding.square_tab` to `true` (at `user.js`)

<details><summary><b>Legacy</b></summary>

You can just use [https://github.com/black7375/Firefox-UI-Fix/tree/photon-like-tab](https://github.com/black7375/Firefox-UI-Fix/tree/16de9c7ceb3c87630750899724e98ef11b40a1d8)

**Tab Width like Photon**

Replace https://github.com/black7375/Firefox-UI-Fix/blob/0cb6302488ff311cc01dcce2df397439e02b4387/userChrome.css#L81-L83

```css
.tabbrowser-tab[fadein]:not([pinned]):not([style*="max-width"]) {
  max-width: 225px !important;
}
```

**Tab Height like Photon**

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

**Context Line like Photon**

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

**Right Angle Tab Shape like Photon**

Replace https://github.com/black7375/Firefox-UI-Fix/blob/0cb6302488ff311cc01dcce2df397439e02b4387/userChrome.css#L10

```
:root {
  --proton-tab-block-margin: 0px !important;
  --tab-border-radius: 0px !important;
}
```

and remove Bottom rounded corner
https://github.com/black7375/Firefox-UI-Fix/blob/00b7d9fc123060a7448ad37f714c5242996de5b5/userChrome.css#L167-L204

**Tab Divide Line(seperator) like Photon**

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

**Before - After**

![Original Panel](https://user-images.githubusercontent.com/25581533/185037535-46fb2325-827e-49bb-90fd-876928d505e1.png)
![photon like panel](https://user-images.githubusercontent.com/25581533/190335487-c3507ec8-4449-4daf-b97b-c34faa08dbee.png)

- `userChrome.icon.panel_photon` to `true` (at `user.js`)
  - `userChrome.icon.panel_full` to `false` (at `user.js`)
- `userChrome.rounding.square_panel` to `true`
- `userChrome.rounding.square_panelitem` to `true`
- `userChrome.panel.full_width_separator` to `true`
- `userChrome.panel.full_width_padding` to `true`

<details><summary><b>Legacy</b></summary>
You can just use [https://github.com/black7375/Firefox-UI-Fix/tree/photon-like-panel](https://github.com/black7375/Firefox-UI-Fix/tree/fa7445ddb6b29edc125e0c7fae4ed55a64614d7c)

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