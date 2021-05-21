## Bottom Round Corner
If there is a background image, it was excluded because it did not work properly.

- `--lwt-additional-images`
- `--toolbar-bgimage`
```css
  /** Selected Tab - Bottom Rounded Corner ************************************/
  tab {
    --tab-corner-rounding: 9px;
  }

  tab[visuallyselected] .tab-background::before,
  tab[visuallyselected] .tab-background::after {
    content: "" !important;
    display: inline !important;
    position: absolute !important;
    bottom: -1px !important;
    width: 9px !important;
    height: 7px !important;
    pointer-events: none !important;
    background-color: transparent !important;
    transition: .2s var(--ease-basic) !important;
  }

  tab[visuallyselected] .tab-background::before {
    border-bottom-right-radius: var(--tab-corner-rounding) !important;
    left: 0px !important;
    transform: translateX(calc(-1 * var(--tab-corner-rounding))) !important;
    box-shadow: 4px 4px 0px 4px var(--toolbar-bgcolor) !important;
  }

  tab[visuallyselected] .tab-background::after {
    border-bottom-left-radius: var(--tab-corner-rounding) !important;
    right: 0px !important;
    transform: translateX(var(--tab-corner-rounding)) !important;
    box-shadow: -4px 4px 0px 4px var(--toolbar-bgcolor) !important;
  }
```

## Audio Label

**Show**
```css
.tab-secondary-label:is([soundplaying], [muted], [activemedia-blocked], [pictureinpicture]){
  display: -moz-box !important;
}
```

**Hide**
```css
.tab-secondary-label:is([soundplaying], [muted], [activemedia-blocked], [pictureinpicture]){
  display: none !important;
}
```

## Always Show Tab Icon
```css
.tab-close-button[pinned], #tabbrowser-tabs[closebuttons="activetab"] > #tabbrowser-arrowscrollbox > .tabbrowser-tab > .tab-stack > .tab-content > .tab-close-button:not([selected="true"]), .tab-icon-pending:not([pendingicon]), .tab-icon-pending[busy], .tab-icon-pending[pinned], .tab-icon-image:not([src], [pinned], [crashed], [pictureinpicture])[selected], .tab-icon-image:not([src], [pinned], [crashed], [sharing], [pictureinpicture]), .tab-icon-image[busy], .tab-throbber:not([busy]), .tab-icon-sound:not([soundplaying], [muted], [activemedia-blocked], [pictureinpicture]), .tab-icon-sound[pinned], .tab-sharing-icon-overlay, .tab-icon-overlay {
  display: -moz-inline-box;
}
```

## Account Panel Layout

**Image to right**
```css
  #fxa-menu-avatar {
    display: -moz-inline-box !important;
    margin-inline-end: var(--arrowpanel-menuitem-padding);
    -moz-box-ordinal-group: 2 !important;
  }
```

**Text to right**
```css
  #fxa-menu-avatar {
    display: -moz-inline-box !important;
    margin-inline-end: var(--arrowpanel-menuitem-padding);
  }
  #fxa-menu-header-title, #fxa-menu-header-description {
    text-align: right;
  }
```

**Both to right**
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

## System Accent Color
`-moz-accent-color`

## Firefox in KDE
`about:config` => `browser.tabs.drawInTitlebar` to `true`