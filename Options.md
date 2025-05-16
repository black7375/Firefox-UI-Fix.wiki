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

user_pref("userChrome.tab.dynamic_separator",          true); // Original, Proton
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

user_pref("userChrome.tab.dynamic_separator",         false); // Original, Proton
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

user_pref("userChrome.tab.dynamic_separator",          true); // Original, Proton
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
<details><summary><b>Built-In Theme Contrast: </b><code>userChrome.theme.built_in_contrast</code></summary>

Improves the contrast of the built-in theme.

**Before - After**

Bundle `Light` theme<br/>
![Bundle Light Theme](https://user-images.githubusercontent.com/25581533/199343515-c2d8ac21-2244-45b4-b5da-2b7c817abfe7.png)
![Bundle Light Theme Contrast](https://user-images.githubusercontent.com/25581533/199343306-81d4ebd0-2f09-48d0-81b6-bec50909cd4b.png)

Bundle `Dark` theme<br/>
![Bundle Dark Theme](https://user-images.githubusercontent.com/25581533/199343873-e0765001-f00a-4ba2-883a-d1fd836e50db.png)
![Bundle Dark Theme Contrast](https://user-images.githubusercontent.com/25581533/199343694-ad87dd1a-b274-40b2-af55-692382e58ab3.png)
</details>
<details><summary><b>System Look & Feel Theme: </b><code>userChrome.theme.system_default</code></summary>

Modify `System theme — auto` theme to fit the system(your OS).

**After**

Win7<br/>
![Windows7 System Theme](https://user-images.githubusercontent.com/25581533/200148123-1b01aa95-e25e-4a74-b1ea-349174f5a54d.png)

Win8<br/>
![Windows8 System Theme](https://user-images.githubusercontent.com/25581533/200148496-35d2ff1e-fcd7-4415-abc9-03a29129f5eb.png)

Win10<br/>
![Windows10's Light System Theme](https://user-images.githubusercontent.com/25581533/200149252-94495810-2ddf-423e-ab61-f632c99488c5.png)
![Windows10's Light System Theme with accent titlebar borer](https://user-images.githubusercontent.com/25581533/200149343-07c5027b-fe52-461a-92db-879e9246218a.png)
![Windows10's Dark System Theme](https://user-images.githubusercontent.com/25581533/200149505-484e732b-a661-483a-8dce-c10fa5751c44.png)
![Windows10's Dark System Theme with accent titlebar borer](https://user-images.githubusercontent.com/25581533/200149451-66f2c479-11f0-444e-a843-adf32d4a0789.png)

- Light
- Light with Title border
- Dark
- Dark with Title border

Mac<br/>
![Mac's Light System Theme](https://user-images.githubusercontent.com/25581533/200136348-a04dd840-8538-498f-a4da-2599baa64a27.png)
![Mac's Dark System Theme](https://user-images.githubusercontent.com/25581533/200136283-2c0ae5b1-991e-4b55-9e4e-0be37d0c920d.png)

Linux Before-After<br/>
![Linux System Theme](https://user-images.githubusercontent.com/25581533/199344761-85cf6b04-cbd6-4205-9dcc-d9b0e8f262de.png)
![Linux System Theme with AccenctColor](https://user-images.githubusercontent.com/25581533/199344567-c3992176-46b8-4c9b-95b8-5f462ce2ecae.png)
</details>
<details><summary><b>Provide Proton Color: </b><code>userChrome.theme.proton_color</code></summary>

Support for base colors needed for proton theme.
</details>
<details><summary><b>Proton Design Popups: </b><code>userChrome.theme.proton_chrome</code></summary>

- Need `userChrome.theme.proton_color`

Modify popup windows to suit the proton theme.

**Before - After**

Dialog<br>
![Pure dialog](https://user-images.githubusercontent.com/25581533/200057882-0f99e63f-3dfb-48ba-b334-028927887f30.png)
![Proton dialog](https://user-images.githubusercontent.com/25581533/200057749-939ad8e6-3b50-4f1a-877f-941400ee387e.png)

Page Info<br/>
![Pure page info](https://user-images.githubusercontent.com/25581533/199345667-8a69e449-9f30-4a1c-afd3-50edcfae1223.png)
![Proton page info](https://user-images.githubusercontent.com/25581533/199346030-9bb1968e-62f9-4912-84f6-77579828f405.png)

Library<br/>
![Pure library](https://user-images.githubusercontent.com/25581533/199346540-bcc17b3c-42ce-43b6-bc6c-a97f31577373.png)
![Proton library](https://user-images.githubusercontent.com/25581533/199346570-7f375935-113f-4200-8c63-bd9cdb472f87.png)

..etc
</details>
<details><summary><b>Full Color Components: </b><code>userChrome.theme.fully_color</code></summary>

- Need `userChrome.theme.proton_color`

Adjust the color to various components.

**Before - After**

Context Menu<br/>
![Context Menu](https://user-images.githubusercontent.com/25581533/200136538-1ecc24a2-a38d-4212-9fc6-fff835d7dbf9.png)
![Context Menu with Fully color](https://user-images.githubusercontent.com/25581533/200136539-75cdb908-d410-4ef7-8cc5-85849898b47b.png)

Infobar<br/>
![Infobar](https://user-images.githubusercontent.com/25581533/200061764-345a1044-d9c7-4d43-9c78-91f70b62c4b2.png)
![Infobar with Fully color](https://user-images.githubusercontent.com/25581533/200061731-cc6673da-e270-45e3-9de9-15b6cc33aaf6.png)

Sidebar<br/>
![Sidebar](https://user-images.githubusercontent.com/25581533/200060668-491e4e60-e33e-4c7d-a1cd-ce0b1a2f5d7e.png)
![Sidebar with Fully color](https://user-images.githubusercontent.com/25581533/200060553-f277f5a5-7f19-4aa7-82b5-0d4bec6478df.png)

Bookmark Popup<br/>
![Bookmark Popup](https://user-images.githubusercontent.com/25581533/200060957-b72d9306-e260-49bf-a475-5da854c56c84.png)
![Bookmark Popup with Fully color](https://user-images.githubusercontent.com/25581533/200060440-0b9eef88-b72e-44d0-b44f-cff7b18ec8d6.png)

Popup Auto Complete<br/>
![Popup Auto Complete](https://user-images.githubusercontent.com/25581533/200063187-38d3a297-d09c-4284-afd3-fac9f30ff37a.png)
![Popup Auto Complete with Fully color](https://user-images.githubusercontent.com/25581533/200063441-d93c8f07-1d95-481d-8d06-96474d4f207c.png)
</details>
<details><summary><b>Darkmode Components: </b><code>userChrome.theme.fully_dark</code></summary>

- Need `userChrome.theme.proton_color`

Improve support for darktheme.

**Before - After**

![Light notification at darkmode](https://user-images.githubusercontent.com/25581533/200136566-3e75a44a-419f-4cf2-8bc4-9badcc9b3b68.png)
![Dark notification at darkmode](https://user-images.githubusercontent.com/25581533/200136595-2992e719-2a8f-4fe3-899d-f6e03541bbb2.png)
</details>

### Blue accent color

Change the accent color of the built-in dark theme to blue.

**Before - After**

![Original Accent Color](https://user-images.githubusercontent.com/25581533/185070995-1d25ff20-2e26-4c61-877f-03cca4843141.png)
![Blue Accent Color](https://user-images.githubusercontent.com/25581533/185070669-a692b7bb-1654-4cf7-a975-609c5c019ce9.png)

**Apply**

- `userChrome.theme.proton_color.dark_blue_accent` to `true`

### Monospace

**Before - After**

![Sans Serif UI](https://user-images.githubusercontent.com/25581533/185742805-0b924185-2407-4780-82d6-56b8ef0325c3.png)
![Monospace UI](https://user-images.githubusercontent.com/25581533/185742968-0f1e721d-610b-431d-9bcf-21352e419a6a.png)

**Apply**

- `userChrome.theme.monospace` to `true`

## Decoration
### Defaults
<details><summary><b>Change Cursor State: </b><code>userChrome.decoration.cursor</code></summary>

Change the shape of the cursor to make it intuitive.

**Before - After**

![General cursor](https://user-images.githubusercontent.com/25581533/200074638-c8d4aee9-8c3d-4e98-a9f0-8d14cb38855f.png)
![Pointer cursor](https://user-images.githubusercontent.com/25581533/200074623-be3296a2-6758-48e2-ae05-b5c5466f8646.png)
</details>
<details><summary><b>Field Border: </b><code>userChrome.decoration.field_border</code></summary>

Posting the cursor to the field show a border.

**Before - After**

![No field border at hover](https://user-images.githubusercontent.com/25581533/200075729-dbc56bbd-cb2b-44bc-a657-157c83d700df.png)
![Field border at hover](https://user-images.githubusercontent.com/25581533/200075971-7658dbaa-7017-49ca-9d48-49a180b266db.png)
</details>
<details><summary><b>Improve Download Panel: </b><code>userChrome.decoration.download_panel</code></summary>

Improve the download panel.

**Before - After**

![Download panel](https://user-images.githubusercontent.com/25581533/200077701-a072ea9b-bf7b-4cdb-b984-e940a17c12a6.png)
![Improved download panel](https://user-images.githubusercontent.com/25581533/200077632-c7de6dee-e065-4558-a354-e28f1c2235b8.png)
</details>
<details><summary><b>Animations: </b><code>userChrome.decoration.animate</code></summary>

Implement a variety of fast, smooth animations.

**After**

Background Color<br/>
![Smooth background color animatin](https://user-images.githubusercontent.com/25581533/200085379-306313dd-d84f-460e-b57b-1be6905e714e.gif)

Arrow rocate<br/>
![Arrow rocate animatin at bookmark popup](https://user-images.githubusercontent.com/25581533/200085383-2e660ddb-0ee3-4c99-a973-a7ab5a54686c.gif)

Container Tab<br/>
![Container indicator animatin](https://user-images.githubusercontent.com/25581533/200085371-3f657c4e-35a9-49a3-868b-0884a39a4767.gif)

Sound & Pinned Tab<br/>
![Sound and pinned tab animation](https://user-images.githubusercontent.com/25581533/200085391-ae578b6c-6587-4f27-b1ca-e4619d9444f5.gif)

Sidebar<br/>
![Sidebar on/off animation](https://user-images.githubusercontent.com/25581533/200085404-c5f3d3b9-88e2-4077-8248-c5fe2072664b.gif)
</details>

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

## Auto Hide

### Tab

**After**

![Autohide Tab](https://user-images.githubusercontent.com/25581533/185842507-49065bf2-0958-4c7a-9020-1b5545b14aa9.gif)
![Autohide Tab with opacity](https://user-images.githubusercontent.com/25581533/185842514-000aa12b-ed6a-4bac-ad57-4f0a896f72bd.gif)
![Autohide Tab with blur](https://user-images.githubusercontent.com/25581533/185842547-ef9a7ba7-096b-4e46-a74b-424693ddfdde.gif)

- After
- After (Opacity)
- After (Blur)

**Apply**

- `userChrome.autohide.tab` to `true`
- `userChrome.autohide.tab.opacity` to `true` (Opacity)
- `userChrome.autohide.tab.blur` to `true` (Blur)

### Tab Bar

**After**

![Autohide Tab Bar](https://user-images.githubusercontent.com/25581533/185805032-2daf2655-5236-43e2-8620-7fe52478b480.gif)

**Apply**

- `userChrome.autohide.tabbar` to `true`

### Nav Bar

**After**

![Autohide Nav Bar](https://user-images.githubusercontent.com/25581533/185805334-4ebeb6db-f4d4-4d1d-adb4-f8fa4175dc22.gif)

**Apply**

- `userChrome.autohide.navbar` to `true`

### Boomark Bar

**After**

![Autohide Bookmark Bar](https://user-images.githubusercontent.com/25581533/185805645-2b4997a4-1eb4-49ba-b60f-963219bc875b.gif)

**Apply**

- `userChrome.autohide.bookmarkbar` to `true`

### Side Bar

**After**

![Autohide Sidebar](https://user-images.githubusercontent.com/25581533/185817045-13dd0db5-d9c8-4fa4-81f3-ca80009c0a9c.gif)

**Apply**

- `userChrome.autohide.sidebar` to `true`

On Linux, there is a bug that closes because no event is detected when dragging, so set the following options additionally. [#742](https://github.com/black7375/Firefox-UI-Fix/issues/742)

- `widget.gtk.ignore-bogus-leave-notify` to `1`

### Fill URL Bar

**After**

![Fill URL Bar](https://user-images.githubusercontent.com/25581533/185804450-921e0b03-b8f8-4410-ac56-2f4b438184ff.gif)
![Fill URL Bar with one liner](https://user-images.githubusercontent.com/25581533/185804647-bfdb5e98-c572-453e-99da-6dc40559ee60.gif)

- After
- After with [One Liner](#one-liner)

**Apply**

- `userChrome.autohide.fill_urlbar` to `true`

### Buttons

**After**

![Back Button](https://user-images.githubusercontent.com/25581533/185801569-02582a13-7753-4fe3-bc5a-e2418e61a14d.gif)
![Forward Button](https://user-images.githubusercontent.com/25581533/185801570-3f326a1b-78ac-4ea1-bd37-a279b4c3137e.gif)
![Page Action](https://user-images.githubusercontent.com/25581533/185802825-58b6e583-185a-4cdd-9afe-73a40fd14a53.gif)

- Back Button
- Forward Button
- Page Action

**Apply**

- `userChrome.autohide.back_button` to `true`
- `userChrome.autohide.forward_button` to `true`
- `userChrome.autohide.page_action` to `true`

### Toolbar Overlap Mode

The autohide of each toolbar must be activated to work.

**After**

![Overlap Tab Bar](https://user-images.githubusercontent.com/25581533/185807583-3d3d9c17-5ed7-474a-965f-ebb4a3ef49d2.gif)
![Overlap Nav Bar](https://user-images.githubusercontent.com/25581533/185807591-2a8fc4cf-385d-4973-9f33-a87b6a80fe93.gif)
![Overlap Bookmark Bar](https://user-images.githubusercontent.com/25581533/185807595-ff898b51-c372-4bcf-9dcd-7d97760b1d51.gif)

**Apply**

- `userChrome.autohide.toolbar_overlap` to `true`
  - Need `userChrome.autohide.tabbar` to `true` for Tab bar
  - Need `userChrome.autohide.navbar` to `true` for Nav bar
  - Need `userChrome.autohide.bookmarkbar` to `true` for Bookmark bar

In the case of bookmarkbar, it always appears without `layout.css.has-selector.enabled` to `true`(Only works Firefox `V103` or higher). [#457](https://github.com/black7375/Firefox-UI-Fix/issues/457#issuecomment-1228089824)

## Hidden

### Tab Icon

**Before - After**

![Tabbar with icons](https://user-images.githubusercontent.com/25581533/185857379-e4b48f1b-f132-4d70-be87-5e86307fb719.png)
![Tabbar without icons](https://user-images.githubusercontent.com/25581533/185858759-a9e801cc-8596-43fd-8765-6b5f0b3fd5aa.png)
![Tabbar without icons always](https://user-images.githubusercontent.com/25581533/185859031-11636abe-c96d-48c1-9297-49b884de04bf.png)

- Before
- After
- After (Always)

**Apply**

- `userChrome.hidden.tab_icon` to `true`
- `userChrome.hidden.tab_icon.always` to `true` (Always)

### Tab Bar

**Before - After**

![Tab bar exist](https://user-images.githubusercontent.com/25581533/185757758-0480e816-a5fe-43d0-836b-93c890d25b7d.png)
![Tab bar hidden](https://user-images.githubusercontent.com/25581533/185762054-1efbb7b2-98fd-4f31-84c5-f765d3df3d63.png)

**Apply**

- `userChrome.hidden.tabbar` to `true`

It always appears toolbar padding without `layout.css.has-selector.enabled` to `true`(Only works Firefox `V103` or higher). [#460](https://github.com/black7375/Firefox-UI-Fix/issues/460)

### Nav Bar

**Before - After**

![Nav bar exist](https://user-images.githubusercontent.com/25581533/185757758-0480e816-a5fe-43d0-836b-93c890d25b7d.png)
![Nav bar hidden](https://user-images.githubusercontent.com/25581533/185554350-29e4f212-39aa-4d88-a6dd-03c49aa7fe7b.png)

**Apply**

- `userChrome.hidden.navbar` to `true`

### Sidebar Header

**Before - After**

![Sidebar with header](https://user-images.githubusercontent.com/25581533/185762403-121f8ae8-f949-4a0a-ada7-415abe86a5a8.png)
![Sidebar without header](https://user-images.githubusercontent.com/25581533/185762466-76d5ef06-5675-40d3-a6e8-a1c702b42e97.png)

**Apply**

- `userChrome.hidden.sidebar_header` to `true`
- `userChrome.hidden.sidebar_header.vertical_tab_only` to `true`: Hide sidebar header only vertical tab addons

### URL Bar Iconbox

**Before - After**

![URL Bar](https://user-images.githubusercontent.com/25581533/185289002-16276b03-8861-4c56-a8ba-7352ecf7dfb2.png)
![Hidden URL Bar Iconbox](https://user-images.githubusercontent.com/25581533/185290407-66ecf44a-b18a-4869-977c-ad518b6d7606.png)

**Apply**

- `userChrome.hidden.urlbar_iconbox` to `true`

### Bookmark Bar Elements

**Before - After**

![Centered Bookmarkbar](https://user-images.githubusercontent.com/25581533/185309662-20148478-4e8c-4d4a-bfb0-792178bef6db.png)
![Icon hidden bookmarkbar](https://user-images.githubusercontent.com/25581533/185317071-5283cad8-e7df-4dec-aa5f-1ac9f0520588.png)
![Label hidden bookmarkbar](https://user-images.githubusercontent.com/25581533/185316689-4f7e2bdf-2f60-466c-9753-c2d92ee242a2.png)

- Before with `userChrome.centered.bookmarkbar`
- After (Icon)
- After (Label)

**Apply**

- `userChrome.hidden.bookmarkbar_icon` to `true` (Icon)
- `userChrome.hidden.bookmarkbar_label` to `true` (Label)

### Disabled Menu

**Before - After**

![Disabled menuitem](https://user-images.githubusercontent.com/25581533/185742160-202a0c0d-902b-4419-8209-f971bc97bd0b.png)
![Hidden disabled menuitem](https://user-images.githubusercontent.com/25581533/185742384-2c7fb951-81e9-4404-8c9c-5d2df242e396.png)

**Apply**

- `userChrome.hidden.disabled_menu` to `true`

## Centered

### Tab

Refer: [issue #71](https://github.com/black7375/Firefox-UI-Fix/issues/71)

**Before - After**

![None Aligned Tab](https://user-images.githubusercontent.com/25581533/185286383-f6b5fc57-660f-47ee-83a5-fb9f88f6cd00.png)
![Centered Tab](https://user-images.githubusercontent.com/25581533/185286574-c807e294-87af-4bce-8630-9b4695013aa4.png)
![Centered Tab Label](https://user-images.githubusercontent.com/25581533/185286720-b6fe3878-8223-425e-9ee7-19e8042a3a12.png)

- Before
- After
- After (Lable)

**Apply**

- `userChrome.centered.tab` to `true`
- `userChrome.centered.tab.label` to `true` (Lable)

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

### URL Bar

**Before - After**

![None Aligned URL Bar](https://user-images.githubusercontent.com/25581533/185289002-16276b03-8861-4c56-a8ba-7352ecf7dfb2.png)
![Centered URL Bar](https://user-images.githubusercontent.com/25581533/185290625-d865ad96-5bb1-4c8b-8da3-c5caef3c7f7c.png)

**Apply**

- `userChrome.centered.urlbar` to `true`

### Bookmark Bar

**Before - After**

![None Aligned Bookmarkbar](https://user-images.githubusercontent.com/25581533/185307713-2682a690-7c85-4dff-b67d-6dc6b7ac197d.png)
![Centered Bookmarkbar](https://user-images.githubusercontent.com/25581533/185309662-20148478-4e8c-4d4a-bfb0-792178bef6db.png)

**Apply**

- `userChrome.centered.bookmarkbar` to `true`

## Rounding
### Distribution
<details><summary><b>Square Tab: </b><code>userChrome.rounding.square_tab</code> - Photon</summary>

It looks like a square tab.

**Before - After**

![Rounding tab](https://user-images.githubusercontent.com/25581533/200086641-f8139bd1-72b8-447f-a948-3aa787bf7381.png)
![Square tab](https://user-images.githubusercontent.com/25581533/200086614-f0afb606-6c80-4026-8a0b-08ff316449d5.png)
</details>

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
<details><summary><b>Reduce Tabbar Width: </b><code>userChrome.padding.tabbar_width</code></summary>

**Before - After**

![Tabbar](https://user-images.githubusercontent.com/25581533/200189323-18f1e5ff-2ad4-49d7-817f-79d1184e760e.png)
![Reduced Tabbar Width](https://user-images.githubusercontent.com/25581533/200189301-be6327c6-693a-44c7-ba64-3c2b8a8ae905.png)
- Show 7 Scrolled Tabs
- Show 8 Scrolled Tabs
</details>
<details><summary><b>Reduce Tabbar Height: </b><code>userChrome.padding.tabbar_height</code></summary>

**Before - After**

![Tabbar](https://user-images.githubusercontent.com/25581533/200189819-795b0efe-11e8-4774-9c41-7069edb27b1a.png)
![Reduced Tabbar height](https://user-images.githubusercontent.com/25581533/200189773-19901b4a-0f43-456d-b744-ff268f99988a.png)
</details>
<details><summary><b>Reduce Toolbar Button Size: </b><code>userChrome.padding.toolbar_button</code></summary>

Reduce compact ui dencity's button padding.

**Before - After**

![Toolbar Button](https://user-images.githubusercontent.com/25581533/200191740-3bbe1dc8-e7c5-47c1-9f9b-bac1314911a9.png)
![Reduced Toolbar Button](https://user-images.githubusercontent.com/25581533/200191733-7287275a-9a5f-4464-98bd-1c23ef77f33b.png)
</details>
<details><summary><b>Reduce Navbar Width: </b><code>userChrome.padding.navbar_width</code></summary>

There is still only a feature that reduce toolbarspring and increases the size of the URL bar.

**Before - After**
![Navbar](https://user-images.githubusercontent.com/25581533/200192876-fd813e0a-d51d-446e-9801-d7dbe5ee9fa3.png)
![Reduced Navbar](https://user-images.githubusercontent.com/25581533/200192857-69c34a99-4aad-4c1d-9ca0-4d43de036a6c.png)
</details>
<details><summary><b>Reduce URL bar & view: </b><code>userChrome.padding.urlbar</code></summary>

It works especially in compact ui dencity.

**Before - After**

![URL Bar](https://user-images.githubusercontent.com/25581533/200193573-e4a83f1d-720d-4c80-a4bd-6fb30f672151.png)
![Reduced URL Bar](https://user-images.githubusercontent.com/25581533/200193562-e1fb9cc0-ef7e-4f74-85da-13a42252e0d6.png)
</details>
<details><summary><b>Reduce Bookmarkbar: </b><code>userChrome.padding.bookmarkbar</code></summary>

Reduce compact ui dencitie's bookmarkbar height.

**Before - After**

![Bookmark Bar](https://user-images.githubusercontent.com/25581533/200193867-90d60e74-dfcc-4bc1-93c0-4badcf97ede0.png)
![Reduced Bookmark Bar](https://user-images.githubusercontent.com/25581533/200193876-6f055464-c7ee-4221-9197-327c022ce05e.png)
</details>
<details><summary><b>Reduce Infobar Height: </b><code>userChrome.padding.infobar</code></summary>

**Before - After**

![Infobar](https://user-images.githubusercontent.com/25581533/200194201-a8af1bc6-3ebf-41a7-873a-0c62ba192f2f.png)
![Reduced Infobar](https://user-images.githubusercontent.com/25581533/200194202-dd915b6c-11ff-4240-a62c-11478303cbfd.png)
</details>
<details><summary><b>Reduce Menu's Padding: </b><code>userChrome.padding.menu</code></summary>

**Before - After**

Context Area Menu<br/>
![Context Area Menu](https://user-images.githubusercontent.com/25581533/200282648-69f372c5-8cdb-4da7-9c93-269b2f74f007.png)
![Reduced Context Area Menu](https://user-images.githubusercontent.com/25581533/200282368-56736b56-95f7-4abf-9336-9bf4c850041f.png)

Tab Context Menu<br/>
![Tab Context Menu](https://user-images.githubusercontent.com/25581533/200283494-1f60b033-3e0e-490c-bc7a-a2d432be4d44.png)
![Reduced Tab Context Menu](https://user-images.githubusercontent.com/25581533/200283543-4767f37c-5023-4f15-bff1-8594f9569b93.png)

Global Menu<br/>
![Global Menu](https://user-images.githubusercontent.com/25581533/200284873-9544faee-b912-4dab-975c-50ce44fc9350.png)
![Reduced Global Menu](https://user-images.githubusercontent.com/25581533/200284893-32dc835a-e3d6-47f0-8f36-0c0b07cf4c3b.png)
</details>
<details><summary><b>Reduce Bookmark Menu: </b><code>userChrome.padding.bookmark_menu</code></summary>

**Before - After**

![Bookmark menu](https://user-images.githubusercontent.com/25581533/200194479-c6cd86cb-93c9-4f57-b3d9-2c8e3c894633.png)
![Reduced Bookmark menu](https://user-images.githubusercontent.com/25581533/200194490-6f76cec5-9cc4-4e2f-bf5f-7c4d078a461b.png)
</details>
<details><summary><b>Stretch Global Menubar: </b><code>userChrome.padding.global_menubar</code></summary>

Stretch global menubar to make it easier to click.

**Before - After**

![Global menubar](https://user-images.githubusercontent.com/25581533/200194726-eb331e97-3c49-4003-8f27-61530dde014b.png)
![Stretched Global menubar](https://user-images.githubusercontent.com/25581533/200194705-eca4723e-a8c9-4e20-92f8-46cef1291ecc.png)
</details>
<details><summary><b>Reduce Panel's Padding: </b><code>userChrome.padding.panel</code></summary>

**Before - After**

![Panel](https://user-images.githubusercontent.com/25581533/200194953-9eba602d-eeaa-4082-9467-34efefaf10dd.png)
![Reduced Panel](https://user-images.githubusercontent.com/25581533/200194908-47bb9a69-3fac-4e8f-8887-f8ffa978c531.png)
</details>
<details><summary><b>Reduce Popup Panel's Padding: </b><code>userChrome.padding.popup_panel</code></summary>

It works especially in compact ui dencity.

**Before - After**

![Popup panel](https://user-images.githubusercontent.com/25581533/200195548-1fb57d3e-49fb-411d-acc7-d83e97587d10.png)
![Reduced Popup panel](https://user-images.githubusercontent.com/25581533/200195600-51842325-d834-46ee-8828-4e59b0908361.png)
</details>

### First tab space

Refer: [issue #229](https://github.com/black7375/Firefox-UI-Fix/issues/229), [#475](https://github.com/black7375/Firefox-UI-Fix/issues/475)

**Before-After**

![Non First tab space](https://user-images.githubusercontent.com/25581533/136699910-8350f814-7eed-457f-a50a-9fa96432dfb6.png)
![First tab space](https://user-images.githubusercontent.com/25581533/136699866-94591ba3-7ee6-4aa5-956f-e25dea40e2a9.png)

**Apply**

- `userChrome.padding.first_tab` to `true`
  - `userChrome.padding.first_tab.always` to `true` (It works when there is a scroll mode, a pinned tab.)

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

### Reduce Bookmark menu padding

**Before - After**

![Large bookmark menu](https://user-images.githubusercontent.com/25581533/185756924-53fb57ba-be49-406b-9181-ee4c09f8a97c.png)
![Compact bookmark menu](https://user-images.githubusercontent.com/25581533/185756901-d332b94a-6bad-40af-8743-e67063cea8d5.png)

**Apply**

- `userChrome.padding.bookmark_menu.compact` to `true`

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

### As Titlebar

**Before - After**

![Original Tabbar](https://user-images.githubusercontent.com/25581533/185755498-40c29596-3a05-4c70-a680-689ac661328d.png)
![Tabbar as titlebar](https://user-images.githubusercontent.com/25581533/185755449-5df26d00-3187-45fe-bef3-711c8f08e12e.png)

**Apply**

- `userChrome.tabbar.as_titlebar` to `true`

### Tabs on bottom

**Before-After**

![Original Tab Position](https://user-images.githubusercontent.com/25581533/185757758-0480e816-a5fe-43d0-836b-93c890d25b7d.png)
![Tabs-on-bottom](https://user-images.githubusercontent.com/25581533/185758614-63dc7e64-f340-48d0-8cc0-5571089e8e5e.png)
![Tabs-on-bottom above bookmarkbar](https://user-images.githubusercontent.com/25581533/185758723-59efa8ec-efb3-418a-a0cc-80a69cb4558b.png)
![Tabs-on-bottom menubar on top](https://user-images.githubusercontent.com/25581533/185759161-afdc0bb3-d5b3-4a37-9ce5-77d830adde16.png)
![simplescreenrecorder-2022-08-22_14 42 34](https://user-images.githubusercontent.com/25581533/185848065-31dcf4b8-92c2-4146-9383-aa60c1c68d3e.gif)

- Before
- After
- After (Above bookmark)
- After (Menubar on top)
- After (Hidden single tabmode)

**Apply**

- `userChrome.tabbar.on_bottom` to `true`
- `userChrome.tabbar.on_bottom.above_bookmark` to `true` (Above bookmark)
- `userChrome.tabbar.on_bottom.menubar_on_top` to `true` (Menubar on top)
- `userChrome.tabbar.on_bottom.hidden_single_tab` to `true` (Hidden single tab mode)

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

### One Liner

**Before - After**

![Original Tab Bar](https://user-images.githubusercontent.com/25581533/185757758-0480e816-a5fe-43d0-836b-93c890d25b7d.png)
![One Liner](https://user-images.githubusercontent.com/25581533/185552772-b23f0085-5b45-4320-9e46-e019f536bbc5.png)
![One Liner combined navbar](https://user-images.githubusercontent.com/25581533/185552664-9f61d93b-bbdd-4ce2-aa55-b103bfa20c29.png)
![One Liner tabbar first](https://user-images.githubusercontent.com/25581533/185552507-16eacaf1-8be1-4b45-b20f-5a91dc017006.png)
![One Liner responsive](https://user-images.githubusercontent.com/25581533/185845204-45743323-252f-4f24-8450-39f520a77bc9.gif)

- Before
- After
- After (Combined Nav Bar)
- After (Tab Bar First)
- After (Responsive Mode)

**Apply**

- `userChrome.tabbar.one_liner` to `true`
- `userChrome.tabbar.one_liner.combine_navbar` to `true`
- `userChrome.tabbar.one_liner.tabbar_first` to `true`
- `userChrome.tabbar.one_liner.responsive` to `true`: One Liner mode works only when the screen size is above `1100px`

## Tab
### Distribution
<details><summary><b>Connect To Window: </b><code>userChrome.tab.connect_to_window</code> - Original, Photon</summary>

**Before - After**

![Break with window](https://user-images.githubusercontent.com/25581533/200202931-56b6cc63-a6e5-4d0d-a84c-f4cc6f8bb3aa.png)
![Connected to window](https://user-images.githubusercontent.com/25581533/199343694-ad87dd1a-b274-40b2-af55-692382e58ab3.png)
</details>
<details><summary><b>Color Like Toolbar: </b><code>userChrome.tab.color_like_toolbar</code> - Original, Photon</summary>

**Before - After**

![Without Color like toolbar](https://user-images.githubusercontent.com/25581533/200202883-74b2516d-77a9-40e7-a35b-b2063982d5dc.png)
![With Color like toolbar](https://user-images.githubusercontent.com/25581533/199343694-ad87dd1a-b274-40b2-af55-692382e58ab3.png)
- Before: Without Color like toolbar
- After: With Color like toolbar
</details>
<details><summary><b>Lepton Tab Padding: </b><code>userChrome.tab.lepton_like_padding</code> - Original</summary>

**Before - After**

![Default padding](https://user-images.githubusercontent.com/25581533/200203404-0fc9ed2b-765a-405f-bda8-d14ef1d6af07.png)
![Lepton like padding](https://user-images.githubusercontent.com/25581533/199343694-ad87dd1a-b274-40b2-af55-692382e58ab3.png)
- Default padding
- Lepton like padding
</details>
<details><summary><b>Photon Tab Padding: </b><code>userChrome.tab.photon_like_padding</code> - Photon</summary>

**Before - After**

![Lepton like padding](https://user-images.githubusercontent.com/25581533/199343694-ad87dd1a-b274-40b2-af55-692382e58ab3.png)
![Photon like padding](https://user-images.githubusercontent.com/25581533/200203486-18a9fdb0-1c35-4d3e-9506-e91b93020301.png)
- Before: Lepton like padding
- After: Photon like padding
</details>
<details><summary><b>Dynamic Separator: </b><code>userChrome.tab.dynamic_separator</code> - Original, Proton</summary>

Before typo `v6.3.0`, the following values were written:
- `userChrome.tab.dynamic_separtor`

**Before - After**

![No seperator](https://user-images.githubusercontent.com/25581533/200203703-7ede137a-1f8d-4842-a6d9-44d746564e2d.png)
![Dynamic separator](https://user-images.githubusercontent.com/25581533/199343694-ad87dd1a-b274-40b2-af55-692382e58ab3.png)
</details>
<details><summary><b>Static Separator: </b><code>userChrome.tab.static_separator</code> - Photon</summary>

**Before - After**

![Dynamic separator](https://user-images.githubusercontent.com/25581533/199343694-ad87dd1a-b274-40b2-af55-692382e58ab3.png)
![Static separator](https://user-images.githubusercontent.com/25581533/200203850-1dd1047e-5d4e-41ca-a99b-c595b9b39c3e.png)
</details>
<details><summary><b>Static Separator's Selected Accents: </b><code>userChrome.tab.static_separator.selected_accent</code> - Photon's option</summary>

**Before - After**

![Static separator](https://user-images.githubusercontent.com/25581533/200203850-1dd1047e-5d4e-41ca-a99b-c595b9b39c3e.png)
![Static accent separator](https://user-images.githubusercontent.com/25581533/200204261-1ebbc202-f6c3-4e2a-aa93-a3886ebf5164.png)
</details>
<details><summary><b>Tab like Newtab Button: </b><code>userChrome.tab.newtab_button_like_tab</code> - Original</summary>

**Before - After**

![Without Button like Tab](https://user-images.githubusercontent.com/25581533/200310453-aa7bc886-aabc-4252-abc8-360887c28b4a.png)
![With Button like Tab](https://user-images.githubusercontent.com/25581533/200204953-1f5628ab-1bac-4bde-84cf-fb460acbe31d.png)
- Before: Without button like tab
- After: With button like tab
</details>
<details><summary><b>Small Newtab Button: </b><code>userChrome.tab.newtab_button_smaller</code> - Photon</summary>

**Before - After**

![Button normal](https://user-images.githubusercontent.com/25581533/200310453-aa7bc886-aabc-4252-abc8-360887c28b4a.png)
![Button smaller](https://user-images.githubusercontent.com/25581533/200205733-ada54e58-c758-4f59-9a35-5868de91f9ff.png)
- Before: Without button smaller
- After: With button smaller
</details>
<details><summary><b>Proton Newtab Button: </b><code>userChrome.tab.newtab_button_proton</code> - Proton</summary>

Adjust button size for proton style.
</details>
<details><summary><b>Tab Box Shadow: </b><code>userChrome.tab.box_shadow</code> - Original</summary>

Add boxshadow at tab.

**Before - After**

![Without Box Shadow](https://user-images.githubusercontent.com/25581533/200206479-c1f094c5-0074-46db-95be-a416e454e243.png)
![With Box shadow](https://user-images.githubusercontent.com/25581533/199343694-ad87dd1a-b274-40b2-af55-692382e58ab3.png)
- Before: without Box Shadow
- After: with Box Shadow
</details>
<details><summary><b>Tab Rounded Corner: </b><code>userChrome.tab.bottom_rounded_corner</code> - Original</summary>

Add a small, round corner at the bottom of the tab.

**Before - After**

![Without Bottom Rounded Corner](https://user-images.githubusercontent.com/25581533/200206539-334adef8-fbda-46af-aaf4-5705a1365683.png)
![With Bottom Rounded Corner](https://user-images.githubusercontent.com/25581533/199343694-ad87dd1a-b274-40b2-af55-692382e58ab3.png)
- Before: without Bottom Rounded Corner
- After: with Bottom Rounded Corner
</details>
<details><summary><b>Tab Context Line: </b><code>userChrome.tab.photon_like_contextline</code> - Photon</summary>

Add context line like photon.

**Before - After**

![Without Context line](https://user-images.githubusercontent.com/25581533/199343694-ad87dd1a-b274-40b2-af55-692382e58ab3.png)
![With Context line](https://user-images.githubusercontent.com/25581533/200203592-2f831f38-7f72-48ee-bce9-d54d2c1540d5.png)
- Before: without Context Line
- After: with Context Line
</details>

### Defaults
<details><summary><b>Multi Selected Contrast: </b><code>userChrome.tab.multi_selected</code></summary>

Adjust contrast for multi selected tab.
Makes it look like the middle of `visuallyselected` and `hover`.

**Before - After**

![Mutliselected tab](https://user-images.githubusercontent.com/25581533/200313533-5e230434-eadf-4ad4-832c-8e7986667722.png)
![Mutliselected tab with adjsut color](https://user-images.githubusercontent.com/25581533/200313713-40736c2d-2202-4c67-98d7-beac3bf7302b.png)
</details>
<details><summary><b>Unloaded Tab: </b><code>userChrome.tab.unloaded</code></summary>

Adjust opacity for unloaded tab.

**Before - After**

![Default tab](https://user-images.githubusercontent.com/25581533/199343694-ad87dd1a-b274-40b2-af55-692382e58ab3.png)
![Opacity unloaded tab](https://user-images.githubusercontent.com/25581533/200315004-680f2cc6-0655-424e-8004-305165105d87.png)

</details>
<details><summary><b>Truncated Text Cleary: </b><code>userChrome.tab.letters_cleary</code></summary>

Make the truncated text more cleary.

**Before - After**

![Truncated text](https://user-images.githubusercontent.com/25581533/200328179-dc95fa8f-7434-4144-926d-bf4a583bed26.png)
![Truncated cleary text](https://user-images.githubusercontent.com/25581533/200328268-caabc794-df0c-4ae8-b884-978d16e85066.png)
![Truncated text with Overscroll](https://user-images.githubusercontent.com/25581533/200331831-154262e8-8c6c-46c8-b849-0e9f8ab0b3c9.png)
![Truncated cleary text with Overscroll](https://user-images.githubusercontent.com/25581533/200331580-0b93dc3a-efe0-4425-bb9c-cf456640602d.png)
- Before
- After
- Before with Overscroll
- After with Overscroll
</details>
<details><summary><b>Close Button at Hover: </b><code>userChrome.tab.close_button_at_hover</code></summary>

**Before - After**

![No close button](https://user-images.githubusercontent.com/25581533/200327510-2b7c2bb0-f51a-4aba-af87-363c93ff2d49.png)
![Hover close button](https://user-images.githubusercontent.com/25581533/200327866-57095cb6-1cb1-4ba3-a8c7-7b0ea6d407f6.png)
![No close button with Overscroll](https://user-images.githubusercontent.com/25581533/200333381-8f138bb5-255f-4f3c-9328-e065c4408d83.png)
![Hover close button with Overscroll](https://user-images.githubusercontent.com/25581533/200333632-f8244c5e-20d8-412d-8aaf-2fdd72757519.png)
- Before
- After
- Before with Overscroll
- After with Overscroll
</details>
<details><summary><b>Hide Sound Label: </b><code>userChrome.tab.sound_hide_label</code></summary>

Hide sound label.

**Before - After**

![Sound label](https://user-images.githubusercontent.com/25581533/200317157-b4a2b305-c7d1-422e-9209-972ae1b97bbb.png)
![Hide Sound label](https://user-images.githubusercontent.com/25581533/200317312-1aca7a3f-77e2-4c9d-8503-fbb7cd0f22c2.png)
</details>
<details><summary><b>Show Sound Icons: </b><code>userChrome.tab.sound_with_favicons</code></summary>

Consistently make the sound icon location.

**Before - After**

![Sound Tab](https://user-images.githubusercontent.com/25581533/200320202-1313d6fb-99c5-45af-ac4d-4241e5d5da70.png)
![Sound Tab with hover](https://user-images.githubusercontent.com/25581533/200320261-6703f563-661e-4e5a-ad84-94e1b5007b00.png)
![Sound with favicons](https://user-images.githubusercontent.com/25581533/200317312-1aca7a3f-77e2-4c9d-8503-fbb7cd0f22c2.png)
- Before
- Before hovered tab
- After
</details>
<details><summary><b>Show PIP Icon: </b><code>userChrome.tab.pip</code></summary>

Show PIP(Picture In Picture) icon.

**Before - After**

![Just pip](https://user-images.githubusercontent.com/25581533/200320927-ca760112-3af6-4e83-86f2-ee4ae58833d1.png)
![PIP icon](https://user-images.githubusercontent.com/25581533/200320665-1fe40d28-80a8-48db-8587-e33156d84a8d.png)

</details>
<details><summary><b>Container Indicator: </b><code>userChrome.tab.container</code></summary>

Adjust the location so that it is not confused with the selected tab.

**Before - After**

![Container tabs](https://user-images.githubusercontent.com/25581533/200323915-9419bb0d-d437-4f2c-850d-636e7ed509b5.png)
![Adjusted Container tabs](https://user-images.githubusercontent.com/25581533/200323760-b63200d7-352b-4244-9b48-a4e496e6835f.png)
</details>
<details><summary><b>Crashed Tab: </b><code>userChrome.tab.crashed</code></summary>

Hide favicon of crashed tab.

**Before - After**

![Favicon with crashed indicator](https://user-images.githubusercontent.com/25581533/200325485-cf818047-0f8a-4372-b049-d1f5028b8bf2.png)
![Favicon hide](https://user-images.githubusercontent.com/25581533/200325573-8af0cfff-6818-4c78-9381-db40222cb001.png)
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

![No Audio Label](https://user-images.githubusercontent.com/25581533/185740768-fd4a9c21-dc82-4f41-8d87-6447c95d309c.png)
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

### Supernova Like Context Line

**Before - After**
![No Supernova Like Contextline](https://github.com/user-attachments/assets/380fcb71-0f38-46ea-962b-baad0c579c19)
![Supernova Like Context Line](https://github.com/user-attachments/assets/503a3edb-923c-41bd-a557-8baec0250fae)

**Apply**

- `userChrome.tab.supernova_like_contextline` to `true`
<details><summary><b>Option</b></summary>
<code>userChrome.tab.contextline_blue_accent</code> is can be used to avoid the contextline color becoming the same as the background in some themes.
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

- Remove strip: `userChrome.panel.remove_strip` to `true`
- Full width separator: `userChrome.panel.full_width_separator` to `true`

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

![Panel item with margin](https://user-images.githubusercontent.com/25581533/185269933-5b19d1b4-99fc-4310-96e5-644073533436.png)
![Panel item with padding](https://user-images.githubusercontent.com/25581533/185269357-4d33083d-b34d-41ca-859d-ba8610f80037.png)

**Apply**

- `userChrome.panel.full_width_padding` to `true`

## Side Bar

### Overlap

**Before - After**

![Static Sidebar](https://user-images.githubusercontent.com/25581533/185745340-6c108d57-2745-436a-bcef-a0cb2d8dd88c.png)
![Overlap Sidebar](https://user-images.githubusercontent.com/25581533/185745415-849d4c6f-4627-483e-9453-c5d1f9c89ae9.png)

**Apply**

- `userChrome.sidebar.overlap` to `true`

## Full Screen
### Defaults
<details><summary><b>Toolbar Overlap Mode: </b><code>userChrome.fullscreen.overlap</code></summary>

When activate toolbox on hhover at fullscreen, toolbox does not take up space.  
(The layout shift of the web content does not occur)

**Before - After**

![Fullscreen mode](https://user-images.githubusercontent.com/25581533/200195943-8ad751d9-189a-4124-bfba-58255eb711ae.png)
![Overlap Fullscreen mode](https://user-images.githubusercontent.com/25581533/200196025-9e058806-f501-4cab-8cde-364d371823c9.png)
</details>
<details><summary><b>Show Bookmarkbar: </b><code>userChrome.fullscreen.show_bookmarkbar</code></summary>

I don't know the exact reason for the default value, but bookmarkbar is disabled when it is a full screen.  
This setting reflects the user's behavior.

**Before - After**

![Fullscreen without bookmarkbar](https://user-images.githubusercontent.com/25581533/200195787-a2dc92a8-c044-4d48-843e-5f9aed452b1c.png)
![Fullscreen with bookmarkbar](https://user-images.githubusercontent.com/25581533/200195779-9669b78c-d353-439a-a196-756760b01d3c.png)
</details>

## Icons
### Distribution
<details><summary><b>Full Panel Icons: </b><code>userChrome.icon.panel_full</code> - Original, Proton</summary>

**After**

![Panel with Fullicons](https://user-images.githubusercontent.com/25581533/200196384-b4b4605c-65a9-419f-a0c2-38abaf620cd1.png)
</details>
<details><summary><b>Photon like Panel Icons: </b><code>userChrome.icon.panel_photon</code> - Photon</summary>

**After**

![Panel with Photon like icons](https://user-images.githubusercontent.com/25581533/200196435-a0739415-4b22-470e-bc62-a2562bad074b.png)
</details>
<details><summary><b>Sparse Panel Icons: </b><code>userChrome.icon.panel_sparse</code> - Just Option</summary>

**After**

![Panel with Sparese icons](https://user-images.githubusercontent.com/25581533/200196963-f9cfae60-0da7-4f5d-a5f4-2a8169cd5bce.png)
</details>

### Defaults

<details><summary><b>Panel Icons: </b><code>userChrome.icon.panel</code></summary>

**Before - After**

![Panel without Icons](https://user-images.githubusercontent.com/25581533/200197027-092cf8a5-0160-40e7-b43e-6dacf87412bc.png)
![Panel with Icons](https://user-images.githubusercontent.com/25581533/200196384-b4b4605c-65a9-419f-a0c2-38abaf620cd1.png)

</details>
<details><summary><b>Library Icons: </b><code>userChrome.icon.library</code></summary>

Replace library popup and folder icons.

**Before - After**

Overview<br/>
![Default library popup](https://user-images.githubusercontent.com/25581533/200197965-7a97ed95-95d9-40a1-80b7-62719765b580.png)
![Replaced library popup](https://user-images.githubusercontent.com/25581533/200197442-7ec696b4-c4a4-45af-9ee8-93408d19984e.png)

Library Icons<br/>
![Open 1-depth library icons](https://user-images.githubusercontent.com/25581533/200197898-7e3e9f59-7f45-4741-b331-810bd6cced42.png)
![Open multi-depth library icons](https://user-images.githubusercontent.com/25581533/200197847-538d70cd-0d54-42fa-b45b-f91962f01829.png)

![Replaced 1-depth library icons](https://user-images.githubusercontent.com/25581533/200197724-f8ca1159-2fdd-40e6-a973-bb724e6c2297.png)
![Replaced multi-depth library icons](https://user-images.githubusercontent.com/25581533/200197741-c78eb6db-e24c-46d6-8579-a68709ab283f.png)
</details>
<details><summary><code>userChrome.icon.menu</code></summary>

Allow enable follow options:
- `userChrome.icon.context_menu`
- `userChrome.icon.global_menu`
- `userChrome.icon.global_menubar`
</details>
<details><summary><b>Context Menu Icons: </b><code>userChrome.icon.context_menu</code></summary>

**Before - After**

![Context Menu](https://user-images.githubusercontent.com/25581533/200287932-05924fc2-6ae6-41ec-9383-a10e05796b6e.png)
![Context Menu with Icons](https://user-images.githubusercontent.com/25581533/200282368-56736b56-95f7-4abf-9336-9bf4c850041f.png)
</details>
<details><summary><b>Global Menu Icons: </b><code>userChrome.icon.global_menu</code></summary>

**Before - After**

![Global Menu](https://user-images.githubusercontent.com/25581533/200296474-be945b85-0abd-460b-9728-647762c189df.png)
![Global Menu with Icons](https://user-images.githubusercontent.com/25581533/200284893-32dc835a-e3d6-47f0-8f36-0c0b07cf4c3b.png)
</details>
<details><summary><b>Global Menubar Icons: </b><code>userChrome.icon.global_menubar</code></summary>

**Before - After**

![Global menubar](https://user-images.githubusercontent.com/25581533/200287932-05924fc2-6ae6-41ec-9383-a10e05796b6e.png)
![Global menubar with icons](https://user-images.githubusercontent.com/25581533/200282368-56736b56-95f7-4abf-9336-9bf4c850041f.png)
</details>

### Disable all icons

- `userChrome.icon.disabled` to `true`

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
![Full icon Menu](https://user-images.githubusercontent.com/25581533/200133580-13600e31-cb5c-4476-8d17-442dd5abf5f8.png)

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
<details><summary><b>Improved Player UI: </b><code>userContent.player.ui</code></summary>

We created a beautiful and contented video/audio player design.

**Before - After**

Video<br/>
![Default audio player](https://user-images.githubusercontent.com/25581533/200360833-0c871f36-6367-4f26-923b-76ecee9db97d.png)
![Enhanced video player](https://user-images.githubusercontent.com/25581533/200373012-4880c519-9056-41b8-bb9b-940e87f0d59f.png)

Audio<br/>
![Default audio player](https://user-images.githubusercontent.com/25581533/200358799-9cdf543b-2392-4b19-8ee4-9996eabcc316.png)
![Rounded audio player](https://user-images.githubusercontent.com/25581533/200358448-8c491f30-8fbb-4922-b3a8-6f28e74ff4f3.png)
</details>
<details><summary><b>Replace Player Icons: </b><code>userContent.player.icon</code></summary>

Change icon to match player.

**Before - After**

![Without enhanced icon](https://user-images.githubusercontent.com/25581533/200373611-dace8463-db89-48b1-a146-a7d5fea35fea.png)
![With enchanced icon](https://user-images.githubusercontent.com/25581533/200373012-4880c519-9056-41b8-bb9b-940e87f0d59f.png)
</details>
<details><summary><b>No Audio Video Clearly: </b><code>userContent.player.noaudio</code></summary>

Remove unnecessary elements and make it clean.

**Before - After**

![No sound icon](https://user-images.githubusercontent.com/25581533/200371604-3aebe332-1311-473e-aa83-fdf119ec3aad.png)
![Hidden icon](https://user-images.githubusercontent.com/25581533/200371519-6d1ba384-0ef5-482f-b519-e0c5cfe1a81c.png)
</details>
<details><summary><b>Adjust Player Size: </b><code>userContent.player.size</code></summary>

Adjust the size when touching or full screen.

**Before - After**

![image](https://user-images.githubusercontent.com/25581533/200373012-4880c519-9056-41b8-bb9b-940e87f0d59f.png)
![image](https://user-images.githubusercontent.com/25581533/200372923-e4ffc4df-42b6-4e06-89ca-b244169708c4.png)
</details>
<details><summary><b>Click To Play Interaction: </b><code>userContent.player.click_to_play</code></summary>
</details>
<details><summary><b>Player Animation: </b><code>userContent.player.animate</code></summary>

Smooth animation

**Before - After**

![Simple animation](https://user-images.githubusercontent.com/25581533/200374888-65e5bd03-0364-4f8e-a85f-9f74928d6e3f.gif)
![Smooth animation](https://user-images.githubusercontent.com/25581533/200374935-b8171fe9-0d95-4387-876f-c94dfbf8c3bc.gif)
</details>

### Two Line

**Before - After**

![One line player](https://user-images.githubusercontent.com/25581533/154871502-e2ea01df-92a4-48ff-95c1-901bfeeefa2d.png)
![Two line player](https://user-images.githubusercontent.com/25581533/154871507-a8f0801e-677b-4b81-a295-6f122b4ba7f8.png)

**Apply**

- `userContent.player.ui.twoline` to `true`

## New Tab
### Defaults
<details><summary><b>Newtab Field Border: </b><code>userContent.newTab.field_border</code></summary>

**Before - After**

![New tab](https://user-images.githubusercontent.com/25581533/200377522-71a825a0-cca8-4f37-85fc-58a4910a5bac.png)
![New tab with field border](https://user-images.githubusercontent.com/25581533/200377491-6e23959e-7271-43d7-b3a4-d5052b1f80de.png)
</details>
<details><summary><b>Newtab Icon Padding: </b><code>userContent.newTab.full_icon</code></summary>

**Before - After**

![Spaced icon](https://user-images.githubusercontent.com/25581533/200379013-b115c6fe-f7fb-4e95-8851-da4053dd4c3b.png)
![Filled icon](https://user-images.githubusercontent.com/25581533/200378726-66998ba9-ca7e-4263-a4b6-b08f1f5c908b.png)
</details>
<details><summary><b>Newtab Animate: </b><code>userContent.newTab.animate</code></summary>

**Before - After**

![No new tab animate](https://user-images.githubusercontent.com/25581533/200381904-4d8a0313-29a0-47c7-bbca-6a73512b2a39.gif)
![New tab animate](https://user-images.githubusercontent.com/25581533/200381931-03759396-e3b3-4658-8a66-29d0a7f8ac7e.gif)
</details>
<details><summary><b>Pocket Contents to Last: </b><code>userContent.newTab.pocket_to_last</code></summary>

**Before - After**

![Recent activity to last](https://user-images.githubusercontent.com/25581533/200383486-90528432-f6ab-4677-9738-f29689381a01.png)
![Pocket to last](https://user-images.githubusercontent.com/25581533/200383743-73cbd416-2e75-4075-bd85-1a55fe2862bf.png)

</details>
<details><summary><b>Improved Searchview: </b><code>userContent.newTab.searchbar</code></summary>

Improve the layout and color of searchbar.

**Before - After**

![Default Newtab Searchbar](https://user-images.githubusercontent.com/25581533/200385025-96611038-6bba-4f4c-8b42-bd53d3f03b26.png)
![Newtab Searchbar](https://user-images.githubusercontent.com/25581533/200385330-f47ac387-1f79-416f-a656-1ff868e21024.png)
</details>

## Page
### Defaults
<details><summary><b>Error Illustrations: </b><code>userContent.page.illustration</code></summary>

**Before - After**

connectionFailure<br/>
![No Illustration](https://user-images.githubusercontent.com/25581533/200394443-d2b267e5-8654-4bcc-b253-3fe99b741a4a.png)
![Illustration](https://user-images.githubusercontent.com/25581533/200393024-aa7f73e4-f16f-4b14-8a66-a14733487676.png)

dnsNotFound
![No Illustration](https://user-images.githubusercontent.com/25581533/200394372-e0e53deb-4554-4706-962f-c3ca0bfed8cb.png)
![Illustration](https://user-images.githubusercontent.com/25581533/200393163-624fe73d-0aeb-44e0-a8fd-9a953fe89e49.png)

Session restore
![No Illustration](https://user-images.githubusercontent.com/25581533/200394547-8dd051e6-1c78-444c-8d9b-e960a9fb0131.png)
![Illustration](https://user-images.githubusercontent.com/25581533/200393388-2112cd9c-1d4c-40e4-b300-796db82213cf.png)

Wellcom back
![image](https://user-images.githubusercontent.com/25581533/200394264-88d4554e-d8fc-4aac-9b91-e73a1ed56e2b.png)
![Illustration](https://user-images.githubusercontent.com/25581533/200393644-edb4b282-842a-4061-9608-e7fb1e4baeeb.png)

Tab crashced
![No Illustration](https://user-images.githubusercontent.com/25581533/200394204-e011d1b6-647c-4da0-9bbe-ccc6d99999b4.png)
![Illustration](https://user-images.githubusercontent.com/25581533/200393735-99e495da-43a2-467f-81c1-ef6ab864cf6d.png)

..etc
</details>
<details><summary><b>Provide Proton Color: </b><code>userContent.page.proton_color</code></summary>

Support for base colors needed for proton theme.

</details>
<details><summary><b>Darkmode Contents: </b><code>userContent.page.dark_mode</code></summary>

- Need `userContent.page.proton_color`

**Before - After**

Addon.org<br>
![Light mode](https://user-images.githubusercontent.com/25581533/200388437-3c72c124-e80c-4cd1-89b8-abb60434c093.png)
![Darkmode](https://user-images.githubusercontent.com/25581533/200386932-dcb54ef2-3321-4352-a6e3-3e093585a659.png)

Support.org<br>
![Light mode](https://user-images.githubusercontent.com/25581533/200388698-ccb46344-7d19-461b-90fb-34abf2660530.png)
![Dark mode](https://user-images.githubusercontent.com/25581533/200387267-b3ea7d12-c37c-4148-bf9d-430cee94e998.png)

Account.com<br>
![Light mode](https://user-images.githubusercontent.com/25581533/200388560-da777e15-6df7-4a4f-9b0d-654c6f77df21.png)
![Dark mode](https://user-images.githubusercontent.com/25581533/200388121-3529cb28-0b0d-4eec-a43d-c5d02e0880b3.png)

</details>
<details><summary><b>Proton Theme Contents: </b><code>userContent.page.proton</code></summary>

- Need `userContent.page.proton_color`

**Before - After**

View sources<br/>
![Non proton page](https://user-images.githubusercontent.com/25581533/200389674-808f2450-20ea-400f-b703-49a743f0896c.png)
![Proton page](https://user-images.githubusercontent.com/25581533/200389580-f1269d83-d933-49a5-9952-bfbf5dd3e380.png)

Directory View
![Non proton page](https://user-images.githubusercontent.com/25581533/200392529-a31c5043-fe22-4d80-a210-2d1fc066158a.png)
![Proton page](https://user-images.githubusercontent.com/25581533/200392675-d4f14957-7889-436a-9030-95b9bc0b5fe7.png)

about:plugins</br>
![Non proton page](https://user-images.githubusercontent.com/25581533/200390493-e7e0095d-7d4b-466f-932e-6f9668781843.png)
![Proton page](https://user-images.githubusercontent.com/25581533/200390181-8456eca5-e5e7-43bd-89a1-d0a341554d64.png)

about:checkerboard<br/>
![Non proton page](https://user-images.githubusercontent.com/25581533/200391711-72926818-50b4-41aa-b3e7-3e10bef7ee6d.png)
![Proton page](https://user-images.githubusercontent.com/25581533/200391848-66f72985-c959-4b3b-8ba2-21c5b3a67b58.png)

about:memory<br/>
![Non proton page](https://user-images.githubusercontent.com/25581533/200390043-0eb9f2cf-c372-4031-877d-8b83177d6248.png)
![Proton page](https://user-images.githubusercontent.com/25581533/200390001-17201bff-79d5-438c-9150-86a8dbef4c41.png)
</details>

### Accent Page Colors

**Before - After**

![Original Accent Page](https://user-images.githubusercontent.com/25581533/185068601-b57a81ae-d3f0-4e20-a0e9-9fb1abe22408.png)
![Blue Accent Page](https://user-images.githubusercontent.com/25581533/185067823-e747f414-9183-4efb-9d6e-e9b513028ffe.png)
![System Accent Page](https://user-images.githubusercontent.com/25581533/185068835-db879743-e8d7-4680-8fe5-2b7ec4c8ecc3.png)

- Before
- After (Blue)
- After (System)

**Apply**

- `userContent.page.proton_color.dark_blue_accent` to `true` (Blue)
- `userContent.page.proton_color.system_accent` to `true` (System)
  - `widget.non-native-theme.use-theme-accent` to `true`

### Monospace

**Before - After**

![Sans Serif Page](https://user-images.githubusercontent.com/25581533/185743177-7dee8073-09e0-4de4-bab1-030d0ef6187a.png)
![Monospace Page](https://user-images.githubusercontent.com/25581533/185743386-ce4a446c-08eb-4b29-a076-a497a25136a8.png)

**Apply**

- `userContent.page.monospace` to `true`
