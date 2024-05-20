---

:bell::bell:  Various flags are exclusively for `v5.0.0`.

Previous versions must edit the code directly by referring to Legacy tips.

---

This project makes on Manjaro KDE Firefox Nightly, tested with Windows 10 Nightly, Developer edition.

They are the OS and version that works best.

## Windows 7 Powershell script not works

Powershell script not working with the following issues? [Choco::#2459](https://github.com/chocolatey/choco/issues/2459)

```
Exception setting "SecurityProtocol": "Cannot convert value "3072" to type "System.Net.SecurityProtocolType" due to invalid enumeration values. Specify one o f the following enumeration values and try again. The possible enumeration values are "Ssl3, Tls"."
At line:1 char:35
+ [System.Net.ServicePointManager]:: <<<< SecurityProtocol = 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/in stall.ps1'))
    + CategoryInfo          : InvalidOperation: (:) [], RuntimeException
    + FullyQualifiedErrorId : PropertyAssignmentException

Exception calling "DownloadString" with "1" argument(s): "The underlying connection was closed: An unexpected error occurred on a send."
At line:1 char:113
+ [System.Net.ServicePointManager]::SecurityProtocol = 3072; iex ((New-Object System.Net.WebClient).DownloadString <<<< ('https://community.chocolatey.org/in stall.ps1'))
    + CategoryInfo          : NotSpecified: (:) [], MethodInvocationException
    + FullyQualifiedErrorId : DotNetMethodException
```

1. Download & Install [.NET Framework](https://dotnet.microsoft.com/en-us/download/dotnet-framework) - Download [.NET Framework 4.8 direct link](https://go.microsoft.com/fwlink/?LinkId=2085155)
2. Download & Install [Windows Management Framework](https://www.microsoft.com/en-us/download/details.aspx?id=54616) - Download [Win7AndW2K8R2-KB3191566-x64.zip direct link](https://www.microsoft.com/en-us/download/confirmation.aspx?id=54616&6B49FDFB-8E5B-4B07-BC31-15695C5A2143=1)

## Windows 7 minimize maximize close buttons hidden

Refer [#218](https://github.com/black7375/Firefox-UI-Fix/issues/218)

![](https://user-images.githubusercontent.com/90575777/133000889-9839fb9a-7339-4d1c-9a5c-61c9910f89ed.png)

Download [ff_win7_darkmode.reg](https://gist.githubusercontent.com/black7375/12852a63bd1d355dbdd3c2a723b29328/raw/5849f55c57651abf756042715c9d9c078103e3e4/ff_win7_darkmode.reg) and double-clicking on it.

## Not works darkmode in contents

Refer [#250](https://github.com/black7375/Firefox-UI-Fix/issues/250)

If `privacy.resistFingerprinting` is `true`, dark mode is not applied to general content.

- `privacy.resistFingerprinting` to `false`

## Accent color at `v102` or lower

Refer: [#433](https://github.com/black7375/Firefox-UI-Fix/issues/433) [#437](https://github.com/black7375/Firefox-UI-Fix/issues/437)

There is a `accent color`-related **breaking change of `v103` version or higher**.
This is because Mozilla has completely removed the `-moz-accent-color`/`-moz-accent-color-foreground` property. [mozilla/gecko-dev@4c5f201](https://github.com/mozilla/gecko-dev/commit/4c5f20179e8d3b963dc588efb9dc2c7b49e7bb31)

Unlike selector issues, backward compatibility cannot be guaranteed.

**Users with `v102` or lower versions** must use this option!!!

![windows_accent_color](https://user-images.githubusercontent.com/25581533/184784421-92b7aa68-94c3-4d74-b5d5-fbdf3ef1816a.png)
![Linux's accent color](https://user-images.githubusercontent.com/25581533/184823564-b218fa54-0bf1-416d-a22b-89b885688508.png)

- `userChrome.compatibility.accent_color` to `true`

## Header's background image rate(2500px >=)

Refer [#170](https://github.com/black7375/Firefox-UI-Fix/issues/170)

- `userChrome.compatibility.covered_header_image` to `true`

<details><summary><b>Legacy</b></summary>

Change this code https://github.com/black7375/Firefox-UI-Fix/blob/ae2d5c89d02e7b6766478b422100547a5599e4e4/userChrome.css#L31-L35
```css
  @media (min-width: 2500px) {
    :root[lwtheme-image] {
      background-size: cover;
    }
  }
```
</details>

## Panel text cut off in some language

Refer [#28](https://github.com/black7375/Firefox-UI-Fix/issues/28) [#40](https://github.com/black7375/Firefox-UI-Fix/pull/40)

![Panel text cut off](https://user-images.githubusercontent.com/47362439/120897219-f2a4a000-c65f-11eb-8feb-08ea4463e8af.png)

- `userChrome.compatibility.panel_cutoff` to `true`

<details><summary><b>Legacy</b></summary>
Add this code

```css
  /** Panel - View ************************************************************/
  :root #appMenu-popup panelview {
    width: 25em !important; /* can modify panel width, Original: 22.5em */
  }
```
</details>

## White outline on the top of address bar

Refer [#99](https://github.com/black7375/Firefox-UI-Fix/issues/99)

![image](https://user-images.githubusercontent.com/25581533/124436944-10038180-dd66-11eb-8933-c285a7b7e5c7.png)

- `userChrome.compatibility.navbar_top_border` to `true`

<details><summary><b>Legacy</b></summary>
Add this code

```css
  #nav-bar {
    box-shadow: none !important;
  }
```
</details>

## Unselected Tab Separators - Color

Refer: [#4](https://github.com/black7375/Firefox-UI-Fix/issues/4)

**Before - After**

![image](https://user-images.githubusercontent.com/5470108/116992315-33e61080-acac-11eb-80c1-daa419c3282d.png)
![image](https://user-images.githubusercontent.com/5470108/116992445-66900900-acac-11eb-9935-f0ad22c9344d.png)

- `userChrome.compatibility.dynamic_separator` to `true`

<details><summary><b>Legacy</b></summary>
Try to change <code>background-color</code>

- `--tabs-border-color`
- `--lwt-selected-tab-background-color`

```css
  /** Unselected Tab - Divide line ********************************************/
  #tabbrowser-arrowscrollbox:not([overflowing]) .tabbrowser-tab[first-visible-unpinned-tab] .tab-background::before,
  .tabbrowser-tab:not([visuallyselected], [multiselected], :hover, :first-child) .tab-background::before,
  #tabbrowser-arrowscrollbox:not([overflowing]) .tabbrowser-tab:not([visuallyselected], [multiselected], :hover)[last-visible-tab] .tab-background::after {
    /*codes*/
    background-color: var(--toolbarseparator-color) !important;
  }
```
</details>

## Unselected Tab Separators - Don't show

<details><summary><b>Legacy</b></summary>
Try to add <code>box-shadow</code>

```css
  /** Unselected Tab - Divide line ********************************************/
  #tabbrowser-arrowscrollbox:not([overflowing]) .tabbrowser-tab[first-visible-unpinned-tab] .tab-background::before,
  .tabbrowser-tab:not([visuallyselected], [multiselected], :hover, :first-child) .tab-background::before,
  #tabbrowser-arrowscrollbox:not([overflowing]) .tabbrowser-tab:not([visuallyselected], [multiselected], :hover)[last-visible-tab] .tab-background::after {
    /*codes*/
    box-shadow: 0 0 1px 0 color-mix(in srgb, currentColor 60%, transparent);
  }
```
</details>

## Linux's non nagative titlebar button

**Before - After**

![image](https://user-images.githubusercontent.com/25581533/163780233-bd7891e7-facd-40da-8392-c0d6611ef3a9.png)
![image](https://user-images.githubusercontent.com/25581533/163780045-af7d8713-f69b-41ba-803a-a0ab0f0796d9.png)

- `userChrome.compatibility.os.linux_non_native_titlebar_button` to `true` (There is breaking change in the typo missing [v6.2.1](https://github.com/black7375/Firefox-UI-Fix/releases/tag/v6.2.1))

## Tabs and toolbars to have different colors theme

If the color of the tab is different like the theme [horizon-dark-rb9](https://addons.mozilla.org/en-US/firefox/addon/horizon-dark-rb9/),

**Before - After**

![Same color like navbar](https://user-images.githubusercontent.com/25581533/184822210-eb801b3d-1480-4b21-894f-9ce97c61d3f1.png)
![Different color](https://user-images.githubusercontent.com/25581533/184822205-82062743-c3d7-4da2-9e8f-41f8169fc2df.png)

- `userChrome.tab.color_like_toolbar` to `false`

<details><summary><b>Legacy</b></summary>
Remove follow lines:

https://github.com/black7375/Firefox-UI-Fix/blob/4948226abe1c93e716e6b690e6098eda1223c706/userChrome.css#L101-L105

```css
  /** Selected Tab - Color like toolbar ***************************************/
  #tabbrowser-tabs:not([movingtab]) > #tabbrowser-arrowscrollbox > .tabbrowser-tab > .tab-stack > .tab-background[multiselected="true"]:-moz-lwtheme, #tabbrowser-tabs:not([movingtab]) > #tabbrowser-arrowscrollbox > .tabbrowser-tab > .tab-stack > .tab-background[selected="true"]:-moz-lwtheme {
    background-image: linear-gradient(var(--toolbar-bgcolor, transparent), var(--toolbar-bgcolor, transparent)), linear-gradient(var(--toolbar-bgcolor), var(--toolbar-bgcolor)), var(--lwt-header-image, none) !important;
  }
```
</details>

## The top of tab bar is not clicked at windows

Rerfer: [#384](https://github.com/black7375/Firefox-UI-Fix/issues/384)

[![image](https://user-images.githubusercontent.com/25581533/184658027-5cfa6e0c-f7db-423f-b99b-0764c171f7eb.png)](https://github.com/black7375/Firefox-UI-Fix/issues/384)

- `userChrome.compatibility.os.windows_maximized` to `true`

## Different context menu colors for content and toolbar

Refer [#300](https://github.com/black7375/Firefox-UI-Fix/issues/300)

![image](https://user-images.githubusercontent.com/25581533/147965750-61ba2f9d-6978-441a-be16-e720aa547034.png)
![image](https://user-images.githubusercontent.com/25581533/147965725-650338bf-c066-4131-bf36-2d7288272321.png)

- `widget.gtk.alt-theme.dark` to `false`.

## Flashing at navigation toolbar bottom

Refer [#893](https://github.com/black7375/Firefox-UI-Fix/issues/893)

![image](https://github.com/black7375/Firefox-UI-Fix/assets/25581533/8f6c32a2-1198-4a40-83ed-234b8aa017b1)

Add to following css:

```css
/* userChrome.css */
#navigator-toolbox {
  border-bottom: none !important;
}
```
