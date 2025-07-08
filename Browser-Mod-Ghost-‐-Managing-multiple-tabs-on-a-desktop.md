This experimental mod was created by @dcapslock per feature request [#687](https://github.com/thomasloven/hass-browser_mod/issues/687)

### Browser Mod Ghost

Browser Mod Ghost allows for 'Ghosting' certain Browser Mod commands when using multiple tabs on a desktop Browser. The following Ghost options are available.

* Ghost Player Commands - allows for a tab to not respond to any Browser Mod media player commands.
* Ghost Navigate - allows for tab to not respond to `browser_mod.navigate`.
* Ghost Popup - allows for tab to not respond to `browser_mod.popup`.
* Ghost Notification - allows for tab to not respond to `browser_mod.notification`.
* Ghost Updates - allows for tab to not send any updates including media player status.

__NOTE__: In most cases, using browser calls should alleviate any need for Browser Mod Ghost. However, if you are using automations to the Browser and/or using the Browser media player, you may find Browser Mod Ghost useful.

__IMPORTANT: While Browser Mod Ghost javascript items have been throughly tested, please use at your own risk. 

#### Javascript