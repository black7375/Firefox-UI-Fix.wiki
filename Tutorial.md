---

:bell::bell:  This guide is made for version `v6.0.0` or later.

If you use the previous version, it will not guarantee compatibility.

---

If you are before installing the theme, read [Wiki:Installation Guide](https://github.com/black7375/Firefox-UI-Fix/wiki/Installation-Guide).  
This documentation guides you how to customize.

It is also described as easier to use than accurate information.
See [Wiki:Options](https://github.com/black7375/Firefox-UI-Fix/wiki/Options) for reference documentation.

And if you want to know the combination options, see [Wiki:Tips](https://github.com/black7375/Firefox-UI-Fix/wiki/Tips) and [Wiki:Show Off Your Config](https://github.com/black7375/Firefox-UI-Fix/wiki/Show-Off-Your-Config).

## Types of options

All options provided by Lepton can be found in file [`user.js`](https://github.com/black7375/Firefox-UI-Fix/blob/master/user.js) and start with `userChrome` and `userContent`.  
All options are activated with `true` and no theme will be apply if `false` or do not exist.

The options are divided into three types.
- **Distribution Settings:** Settigs that determine [Original](https://github.com/black7375/Firefox-UI-Fix), [Photon Style](https://github.com/black7375/Firefox-UI-Fix/tree/photon-style), [Proton Style](https://github.com/black7375/Firefox-UI-Fix/tree/proton-style)
- **Default Settings:** Settings enabled by default
- **Custom Settings:** Settings that users selectively enable

Of these, `Distribution Settings` and `Default Settings` **edit the `user.js` file**, and `Custom Settings` is the most common way to **set using `about:config`**.

## Edit `user.js` file

It's similar to the installation guide.

***Targets***
- **Distribution Settings**
- **Default Settings**

### 1.Go to `about:support`

![goto-about:support](https://user-images.githubusercontent.com/25581533/120419507-26c34c80-c352-11eb-9f7e-070e746ca2eb.png)

### 2. Open Profile Directory

Find the `Profile Directory` entry and click the `Open Directory` button

![about:support-profile-directory](https://user-images.githubusercontent.com/25581533/120420140-4c9d2100-c353-11eb-8f7f-1d003c3166b5.png)

### 3. Edit `user.js`

Open the `user.js` file and edit it.
It must be located in the profile directory, not the `chrome` directory.

![lepton-userjs-coped](https://user-images.githubusercontent.com/25581533/120434332-dc4ec980-c36b-11eb-9ef2-3d40762e8576.png)

In this case, let's replace to the setting of another distribution.

![user.js - distribution settings](https://user-images.githubusercontent.com/25581533/186007512-eb5d4e96-6694-4092-bdd0-d281daca34e1.png)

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

### 4. Restart

**Click the `Clear startup cache...` at the top of `about:support`**

![lepton-restart](https://user-images.githubusercontent.com/25581533/120435882-c80bcc00-c36d-11eb-8381-605b4ed8b06f.png)

Now, you can see other distribution theme.

Try to restart after changing your **Default Settings** section.

### 5. Precautions

- Restart is required to apply after changing the settings
- Always use only `true` or `false`
  - Values ​​such as `0`, `1`, `null`, `"true"`, `"false"` etc. do not work.
  - Settings that already have `true` will continue to apply even if they are commented with `//` or `/* */`
  - Explicitly change the setting to `false` value if you want to disable it

## Set using `about:config`

***Targets***
- **Custom Settings**

### 1. Go to `about:config`

Then click `Accept the Risk and Continue`.

![about:config page](https://user-images.githubusercontent.com/25581533/186013221-0137991c-904e-4680-927d-d1270b3397e6.png)

### 2. Create custom setting

We will try [tabs on bottom](https://github.com/black7375/Firefox-UI-Fix/wiki/Options#tabs-on-bottom).  
Create `userChrome.tabbar.on_bottom` setting as  `Boolean` type.

![Tabs on bottom setting](https://user-images.githubusercontent.com/25581533/186028015-c1460d29-a150-4a06-af57-f8e70358f062.png)
![Created](https://user-images.githubusercontent.com/25581533/186025224-913aa3d6-85ba-405c-9fb5-b0fd164e584a.png)

### 3. Restart

**Click the `Clear startup cache...` at the top of `about:support`**

![lepton-restart](https://user-images.githubusercontent.com/25581533/120435882-c80bcc00-c36d-11eb-8381-605b4ed8b06f.png)

Now, you can see tabs on bottom.
![Tabs on bottom ui](https://user-images.githubusercontent.com/25581533/186028197-d871284e-0a18-4d02-8cde-1d6d42c1865c.png)

### 4. Precautions

- **Distribution Settings** and **Default Settings** are initialized even if they are set.
  - Use the way of edit `user.js`
- Sub -settings like `userChrome.tabbar.on_bottom.above_bookmark` do not apply when `userChrome.tabbar.on_bottom` is `false`.
