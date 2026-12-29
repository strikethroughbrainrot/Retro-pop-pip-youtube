# Privacy Policy

**Last updated:** 2026-12-29

This extension shows the YouTube video you are watching, or a video file you open from your computer, in a retro-style Picture-in-Picture player.

## Data we collect
**None for free features.** The extension does not collect, sell, or share browsing history, video content, or usage data. It has no analytics, no tracking, no accounts, and no remote code.

If you optionally purchase and activate a **Pro license**, the extension communicates directly with **Dodo Payments** (`https://live.dodopayments.com`) solely to activate, validate, and deactivate/migrate your license key (details below).

## What happens on your device
- The extension reads the current YouTube page's video, title, channel name, and video ID **only** to display them in the player. This information never leaves your browser.
- Your profiles (a name plus your look settings: theme, background and visualiser choices, video fit, click sound, earphones) and which profile was used last are saved in your browser's local extension storage (`chrome.storage.local`) only when you choose to save or update a profile. They are never sent anywhere. Deleting a profile or using Reset in the player erases them. Changes you only keep for the current launch are held in memory and disappear when the player closes.
- To show the album-art thumbnail, your browser loads the video's thumbnail image directly from YouTube's image server (`i.ytimg.com`), the same image YouTube already displays. We do not receive or see this request.

## Optional Pro license & payments (Dodo Payments)
- **Checkout:** Clicking **Get Pro** opens Dodo Payments' hosted checkout page (`https://checkout.dodopayments.com`) in a new tab. All payment details and billing information are processed directly by Dodo Payments; this extension never collects, sees, or stores your payment or card details.
- **License activation & validation:** When you enter a license key, the extension sends only your **license key** and a generic **device label** (for example, `Chrome on Windows`) to Dodo Payments (`https://live.dodopayments.com/licenses/activate`). To verify the license stays active, it periodically checks your key and activation instance ID (`lki_...`) with `https://live.dodopayments.com/licenses/validate` (cached locally for 24 hours).
- **Migrating / deactivating a key:** When you use **Migrate Key**, the extension sends your license key and activation instance ID to `https://live.dodopayments.com/licenses/deactivate` to release your device slot so you can reuse the key on another device, and removes the saved license data from your browser.
- **Local storage:** Your license key, activation instance ID, generic device label, Pro status flag, and last validation timestamp are stored locally in `chrome.storage.local` and cleared when you deactivate/migrate the key or if validation reports it is no longer active.
- **Dodo Payments Privacy Policy:** Data sent to Dodo Payments is processed according to Dodo Payments' privacy policy at [https://dodopayments.com/privacy-policy](https://dodopayments.com/privacy-policy).

## Permissions
- Access to local files (`file:///*`), only if you turn on "Allow access to file URLs": show the player on a video file you open in Chrome. The extension uses the video and its file name for display; neither leaves your computer.
- `storage`: save your preferences, profiles, and optional Pro license status locally.
- Access to `youtube.com`: move the page's video into the Picture-in-Picture window and read the title and thumbnail for display.
- Access to `https://live.dodopayments.com/*`: used solely for optional Pro license key activation, validation, and deactivation/migration via Dodo Payments.

## Children
The extension does not knowingly collect information from anyone, including children.

## Changes
If this policy changes, the updated version will be posted at this address with a new date.

## Contact
[https://github.com/strikethroughbrainrot](https://github.com/strikethroughbrainrot)