# YetiPixel Privacy Policy

Effective date: December 29, 2026

## 1. Summary

YetiPixel is a Chrome extension that collects, converts, and downloads images from webpages. **We don't receive your images, your browsing activity, or any other data from the extension.** It has no account, analytics, ads, or tracking, and we run no server that it talks to.

In this policy, "we" means the developer of YetiPixel. It covers the extension.

## 2. What the extension handles on your device

YetiPixel stores the following in Chrome's local extension storage on your computer:

- **Images you collect:** the image's web address, the address of the page it came from, a preview, its name, size and dimensions, and when you added it.
- **Screenshots you take** with the region or full-page capture.
- **Your settings,** such as theme, maximum width, and whether to remove photo metadata.
- **A count of your downloads,** used only to decide when to ask for a review, and whether you dismissed that request.

None of this is sent to us or synced to other devices. Files you open in the compressor are processed in memory and aren't added to this storage.

## 3. How it works on the pages you visit

To show the "+" button on images, YetiPixel runs on the webpages you open. It checks the size and position of images as you point at them. It does not record which pages you visit.

It reads image addresses or captures the screen only when you click "+", choose to grab all images, or start a capture. Grabbing all images includes background images and images inside embedded frames on that page.

## 4. Network requests

To preview, convert, or download an image, YetiPixel requests it directly from the website that hosts it. That website receives an ordinary web request, which includes your IP address, just as when you view the image in a tab. Its own privacy policy applies.

The extension makes no other network requests. Conversion, resizing, compression, and HEIC decoding all run on your computer.

## 5. Permissions

YetiPixel asks Chrome for these permissions:

| Permission | Why it's needed |
| --- | --- |
| `sidePanel` | Shows your collected images in Chrome's side panel. |
| `storage`, `unlimitedStorage` | Keeps your collection and settings on your device. Screenshots can be larger than Chrome's normal storage limit. |
| `downloads` | Saves images, ZIPs, and PDFs to your Downloads folder, and checks that each one finished. |
| `scripting` | Finds the images on a page when you grab them all, and adds the "+" button to tabs that were already open when you installed YetiPixel. |
| Access to all websites | Shows the "+" button on any site, fetches the images you choose from wherever they are hosted, and captures the page when you ask. |

## 6. How data is used and shared

YetiPixel uses the data described above only to collect, convert, and download the images you choose. We don't sell it, share it, use it for advertising or credit decisions, or let anyone read it. We can't, because it never reaches us.

YetiPixel's use of information complies with the [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/policies), including the Limited Use requirements.

## 7. Keeping and deleting data

Images stay in your collection until you download or remove them. Settings stay until you change them. Uninstalling YetiPixel deletes everything it stored in Chrome. Files you have downloaded stay on your computer, and Chrome keeps its own download history, until you delete them.

## 8. Security

Chrome keeps extension storage separate from websites and other extensions. It is not encrypted by YetiPixel, so someone with access to your computer account may be able to read it.

## 9. Contacting us

If you open an issue on GitHub, it is public, and [GitHub's privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) applies. If you email us, we receive your address and message and use them only to reply and to fix the problem you report. You can ask us to delete them.

## 10. Children

YetiPixel is a general-purpose tool that isn't directed at children, and we don't knowingly collect personal information from them.

## 11. Changes

If this policy changes, we will update this page and its effective date. If a future version would handle your data differently, for example with an optional cloud feature, we will tell you in the extension and ask first.

## 12. Contact

Questions about privacy? [Open an issue](https://github.com/Smitsm23/yetipixel-support/issues). Issues are public, so for anything private, use the contact email shown on YetiPixel's Chrome Web Store page instead.
