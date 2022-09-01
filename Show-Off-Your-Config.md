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
  - `userChrome.hidden.sidebar_header.vertical_tab_only`  (Option)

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

### te6-in / lepton-custom 

![image](https://user-images.githubusercontent.com/25581533/186067265-0396dd5d-1e64-49c1-bf17-fb1acfafb28e.png)

- **Repo:**  https://github.com/te6-in/lepton-custom
- **Limit:** Only the Mac works as intended.
