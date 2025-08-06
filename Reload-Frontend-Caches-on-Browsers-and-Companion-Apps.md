Home Assistant uses Application [caches](https://developer.mozilla.org/en-US/docs/Web/API/Cache) on Browsers and Companion Apps. Starting with Browser Mod version 2.4.4 `browser_mod.refresh` will clear application caches before reload. This will mean a full reload of Browsers and Devices that may be using a cached version of a Home Assistant Dashboard which will not have the latest Browser Mod Frontend javascript version URL which means old Browser Mod Frontend javascript will be running.

As the new code to clear caches has only been introduced in version 2.4.4, you may still suffer the version mismatch 'Reload' loop as the Device is still running older code. In this case you can use the following action in Home Assistant Developer Tools to clear caches for a specific Browser or all Browsers. This is similar to the code now included in version 2.4.4.

Use yaml mode in Dveeloper Tools and poaste the code below. Switch back to UI mode if you wish to select specific Browser(s) to execute the code on.

```yaml
action: browser_mod.javascript
data:
  code: >-
    let cacheDelete = []; if ('caches' in window)
    window.caches.keys().then((keyArray) => keyArray.forEach(async (k,v) => {
    cacheDelete.push(window.caches.delete(k)) }));
    Promise.all(cacheDelete).then(window.setTimeout(() =>
    window.location.reload(), 1000))
```