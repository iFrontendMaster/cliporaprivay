# Privacy Policy — Clipora

**Effective date:** April 21, 2026
**Last updated:** April 21, 2026

Clipora is a Chrome extension that records text you copy in the browser and stores it locally so you can search and re-use your clipboard history. This policy explains, in plain language, what that means for your privacy.

**The short version:** Clipora stores everything on your own device. Nothing is ever sent to us, or to anyone else. We do not have a server. We do not see your data. We cannot see your data.

---

## 1. Who we are

Clipora is developed and maintained by the Clipora developer (reachable at [to@allahabadi.dev](mailto:to@allahabadi.dev)). In this document, "we," "us," and "our" refer to the Clipora developer. "You" refers to anyone who installs and uses the Clipora Chrome extension.

---

## 2. What data Clipora processes

Clipora processes two categories of information, and only when you actively use the extension:

**a. Copied text (clipboard contents).**
When you perform a copy action (Ctrl+C, Cmd+C, right-click → Copy, or equivalent) on a web page in Chrome, Clipora records the copied text into its local history.

**b. Source metadata for each copy event.**
At the moment of a copy event, Clipora also records:

- The URL of the active tab where the copy happened
- The title of the active tab
- A timestamp of when the copy happened

No other information about the page (its body content, form fields, cookies, saved passwords, browsing history, etc.) is read or stored.

---

## 3. Where your data is stored

All Clipora data is stored **locally on your device**, inside your Chrome profile, using the browser's [IndexedDB](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API) storage API.

- Clipora does not operate a backend server.
- Clipora does not transmit your clipboard history, source URLs, timestamps, or any other user data over the network — to us, to any third party, or to any analytics service.
- Clipora does not sync your data across devices. If you want a clip to appear on another computer, you have to copy it there yourself.

The `unlimitedStorage` permission, if declared in the extension manifest, is used solely to let the browser allocate enough space for a long local clipboard history. It does not enable any network transmission.

---

## 4. How your data is used

Your Clipora data is used exclusively to provide the features of the extension you have chosen to install:

- Displaying your clipboard history in the extension popup
- Letting you search, filter, and scroll through your history
- Letting you re-copy a previous item back to your active clipboard
- Showing you the page URL/title a given snippet originated from

Clipora does not use your data for advertising, profiling, content recommendation, machine-learning training, creditworthiness analysis, or any other purpose.

---

## 5. Sharing and selling of data

We do not sell your data. We do not share your data. We do not transfer your data to any third party for any purpose, including advertising, analytics, or lending decisions.

This is not a policy commitment we make despite having your data — **we simply do not have your data to sell or share**. It never leaves your browser.

---

## 6. Cookies, trackers, and analytics

Clipora does not use cookies, web beacons, pixel tags, fingerprinting, third-party analytics SDKs, or any other tracking technologies. The extension makes no network requests of any kind during normal operation.

---

## 7. Permissions used

Clipora requests the minimum Chrome extension permissions needed to function. For each permission, here is what it is used for — and what it is **not** used for:

- **`clipboardRead` / `clipboardWrite`** — to read text you copy (so it can be saved in history) and to write a selected history item back to your clipboard when you click "Copy again." Clipora does not read your clipboard in the background or when you are not actively copying.
- **`activeTab`** — to read only the URL and title of the currently focused tab at the moment of a copy event, so each snippet shows its source. Clipora does not read page contents, scripts, DOM, or any other tab data.
- **`storage`** — to persist your clipboard history locally across browser sessions.
- **`unlimitedStorage`** *(if requested)* — to allow your local clipboard history to grow beyond Chrome's default extension storage quota. Used only for local storage; no network transmission is involved.
- **Host permissions** *(if requested)* — so the content script can detect copy events on any page you browse. No page content beyond the selection you actively copy is ever accessed.

---

## 8. Your control over your data

Because everything is stored locally, **you control your data directly**:

- **View it** at any time from the Clipora popup.
- **Delete individual items** using the delete button on each history entry.
- **Clear your entire history** from the Clipora options/settings page.
- **Uninstall Clipora** — this removes the extension, and Chrome will delete the extension's IndexedDB storage along with it.

You do not need to contact us to exercise any of the above. You do not need an account. We cannot access your history to delete it on your behalf, because we don't have it.

---

## 9. Children

Clipora is a general-purpose productivity tool. It is not directed at children under 13, and we do not knowingly process data from children under 13. Because Clipora does not transmit any data off-device, no data about any user — of any age — is received or retained by us.

---

## 10. Security

Your Clipora data inherits the security posture of your Chrome profile. Because data never leaves your device, the relevant threats are ones that would compromise your device itself — such as another person with physical access to your unlocked computer, or malware running on your operating system.

We recommend standard hygiene: use a screen lock, keep Chrome updated, review installed extensions periodically, and avoid copying highly sensitive data (passwords, full credit card numbers, etc.) if you are concerned about local persistence. You can clear sensitive items from Clipora immediately via the popup.

---

## 11. Changes to this policy

If we change how Clipora processes data — for example, if a future version ever adds an optional sync feature — we will update this policy and update the "Last updated" date at the top. Any change that introduces new data collection, processing, or transmission will be announced in the extension's changelog and in the extension's Chrome Web Store listing description before the change takes effect.

We will never silently start sending your data anywhere.

---

## 12. Contact

Questions, concerns, privacy requests, or bug reports regarding data handling:

**Email:** [to@allahabadi.dev](mailto:to@allahabadi.dev)

We try to respond to privacy inquiries within a reasonable time. Because Clipora has no servers and no user records, most "please delete my data" requests can be handled by you directly in seconds — see Section 8.
