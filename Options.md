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