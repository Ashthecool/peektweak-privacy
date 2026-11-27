# Privacy Policy for PeekTweak

**Effective date:** November 27, 2026  
**Developer:** FlopperBoxGames  
**Package name:** `com.peektweak`

## Summary

PeekTweak is designed as a 100% offline personal reading aid. **We do not collect, store, transmit, sell, or share any personal or usage data.**

## No Internet Access

PeekTweak explicitly removes Android's `INTERNET` and `ACCESS_NETWORK_STATE` permissions from its app manifest. The app cannot connect to the internet or transmit data to any server, analytics service, or third party.

## On-Device Permissions

To provide screen magnification and an easy-to-read reply overlay over other apps, PeekTweak may ask for the following optional Android permissions:

- **Display over other apps (`SYSTEM_ALERT_WINDOW`)**: Used to show the floating PeekTweak button and zoom window over other apps.
- **Accessibility Service (`BIND_ACCESSIBILITY_SERVICE`)**: Optional. Used solely when you explicitly enable it to show the floating button, zoom the screen while you press and hold the button, capture a temporary on-device screen image for the zoom window, and—only immediately after you tap **Send**—insert the reply you typed into the active message field. PeekTweak never reads your messages in the background, never logs keystrokes, and never saves or shares screen contents.
- **Screen Capture (`MediaProjection`)**: Optional fallback used only if you open the zoom window without the accessibility service enabled. Captured frames stay strictly in memory on your device and are discarded when you close the zoom window.
- **Notifications (`POST_NOTIFICATIONS`)**: Optional. Shows the status notification for the active reading-aid service so you can turn it off at any time.

## Data Storage

Your reading preferences (such as text size, zoom level, color scheme, and language) are stored locally on your device using Android DataStore. Uninstalling the app removes all local preferences.

## Children's Privacy

Because PeekTweak does not collect any data at all, no personal information is collected from children or any other users.

## Contact

If you have questions about this Privacy Policy, please contact FlopperBoxGames via the developer contact email listed on the Google Play Store page for PeekTweak.
