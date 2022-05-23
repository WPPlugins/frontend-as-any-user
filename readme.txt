=== Frontend As Any User ===
Contributors: giuse
Donate link:
Tags: logged out, incognito mode, full page cache hassles
Requires at least: 4.6
Tested up to: 6.0
Stable tag: 0.0.4
Requires PHP: 5.6
License: GPLv2 or later
License URI: http://www.gnu.org/licenses/gpl-2.0.html

After activation, in the admin top bar you will find a switch to activate/deactivate the incognito mode.


== Description ==

This plugin is useful to avoid problems with full page cache systems that don't distinguish between logged and non-logged users, as for example the full page cache provided by CDNs like Cloudflare.
If your full-page caching system doesn't distinguish between logged and non-logged users, the cached page may include editing links and the admin top bar if it is active.
Usually, to avoid this problem you visit the page in incognito window, but you may forget to do it.

This plugin will help you to prevent this kind of problems.

It has no settings, if the plugin is active you will always see the forntend as any user who is not logged in. You need to deactivate the plugin if you want to see the pages as a logged-in user.


== Changelog ==

= 0.0.4 =
* Fix: conflict with Elementor editor loading

= 0.0.3 =
* Removed: no more switch. You need to deactivate the plugin instead of turning off the switch

= 0.0.2 =
* Fix: conflict with Elementor templates

= 0.0.1 =
* First release


== Screenshots ==

1. Incognito mode enabled
2. Incognito mode disabled
