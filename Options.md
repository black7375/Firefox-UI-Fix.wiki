---

:bell::bell:  Various flags are exclusively for `v5.0.0`.

Previous versions must edit the code directly by referring to Legacy tips.

---

## IMPORTANT

Since `v5.0.0`, it has become easier than modifying CSS directly, but there are still caveats.

**Common**

*Restart* is required after setting up.

The option system is built using [`CSS -moz-bool-pref() @supports function`](https://udn.realityripple.com/docs/Mozilla/Gecko/Chrome/CSS/-moz-bool-pref) as a base.  
 `@supports` change in CSS is not detected in real time. (Only start time)

For more information, see [Doc: Restrictions](https://github.com/black7375/Firefox-UI-Fix/blob/dev/docs/Restrictions.md#supports).

**Using user.js**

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

**Using about:configs**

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

```javascript
user_pref("userChrome.tab.connect_to_window",          true); // Original, Photon
user_pref("userChrome.tab.color_like_toolbar",         true); // Original, Photon

user_pref("userChrome.tab.lepton_like_padding",        true); // Original
// user_pref("userChrome.tab.photon_like_padding",     true); // Photon

user_pref("userChrome.tab.dynamic_separtor",           true); // Original, Proton
// user_pref("userChrome.tab.static_separator",        true); // Photon

user_pref("userChrome.tab.newtab_button_like_tab",     true); // Original
// user_pref("userChrome.tab.newtab_button_smaller",   true); // Photon
// user_pref("userChrome.tab.newtab_button_proton",    true); // Proton

user_pref("userChrome.icon.panel_full",                true); // Original, Proton
// user_pref("userChrome.icon.panel_photon",           true); // Photon
// user_pref("userChrome.icon.panel_sparse",           true); // Just option

// Original Only
user_pref("userChrome.tab.box_shadow",                 true);
user_pref("userChrome.tab.bottom_rounded_corner",      true);

// Photon Only
// user_pref("userChrome.tab.photon_like_contextline", true);
// user_pref("userChrome.rounding.square_tab",         true);
```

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

![image](https://user-images.githubusercontent.com/25581533/163772304-1acabf5a-63f5-4a81-9277-e057fd76a063.png)

- `userChrome.theme.proton_color.dark_blue_accent` to `true`
- `userContent.page.proton_color.dark_blue_accent` to `true`
  - Conflict with `userContent.page.proton_color.system_accent`

### System accent color

![image](https://user-images.githubusercontent.com/25581533/163772017-c3a04f9e-4d76-4ac5-92f4-9f953be5f761.png)
- `userContent.page.proton_color.system_accent`
  - Conflict with `userContent.page.proton_color.dark_blue_accent`


## Decoration
### Defaults
- `userChrome.decoration.cursor`
- `userChrome.decoration.field_border`
- `userChrome.decoration.download_panel`
- `userChrome.decoration.animate`

### Disable animate
- `userChrome.decoration.disable_panel_animate`
- `userChrome.decoration.disable_sidebar_animate`

## Tab Bar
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

### Remove Closed Button at Pinned Tab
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

