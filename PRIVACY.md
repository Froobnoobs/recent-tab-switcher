# Recent Tab Switcher: Privacy Policy

**Effective date:** 11 December 2026

Recent Tab Switcher is a Chrome extension that lets you switch between your most
recently used tabs, with page previews. This policy explains what the extension
handles, where it's kept, and what it never does.

## The short version

- Everything stays on your computer. The extension never sends anything to the
  developer or to anyone else.
- Page previews are kept in memory and deleted when you close Chrome.
- There are no accounts, no analytics, no ads and no tracking, and the extension makes
  no network requests.

## What the extension handles

To work, the extension uses the following information. All of it is handled only
inside your browser.

| Information | Why it's used | Where it's kept | How long |
| --- | --- | --- | --- |
| Titles, addresses and site icons of your open tabs | To show your recent tabs in the switcher and switch to the one you pick | Read from Chrome when needed. It isn't copied anywhere. | Not stored |
| A list of the tabs you used most recently (internal tab numbers only) | To put your tabs in most-recent order | Chrome's session storage, in memory on your computer | Until you close Chrome |
| Page previews: small screenshots of tabs you've viewed | To show a preview of each tab in the switcher | Chrome's session storage, in memory on your computer | Until you close Chrome, close that tab, or turn previews off |
| Your settings: shortcut keys, behaviour options, number of tabs to show | To remember how you like the switcher set up | Chrome's sync storage (see below) | Until you change them or remove the extension |

### Page previews

A preview is taken a moment after a tab is shown or finishes loading, using Chrome's
built-in screenshot feature for the visible tab. Previews are shrunk to a small size,
kept in memory only, and never written to disk by the extension, uploaded or shared.
They're deleted when you close Chrome or close the tab. Turning **Show page previews**
off in the extension's settings stops new previews from being taken and deletes the
ones already taken.

Chrome doesn't let extensions capture some pages, such as `chrome://` pages and the
Chrome Web Store. Those tabs show their site icon instead.

### Settings and Chrome sync

Your settings are saved with Chrome's sync storage. If you're signed in to Chrome with
sync turned on, Chrome syncs these settings to your other computers through your Google
account, as it does for other extensions. Only your settings are stored there. Your
tabs, browsing history and previews never are.

## What the extension never does

- It doesn't send data to the developer or to any server. It makes no network requests.
- It doesn't sell, rent or share data with anyone.
- It doesn't use data for advertising, analytics or profiling, or to determine
  creditworthiness or for lending.
- It doesn't read or collect what you type, your passwords, or the contents of pages,
  beyond the preview screenshots described above.
- It doesn't keep a browsing history. Its recent-tab list only covers tabs that are
  currently open, and it's cleared when Chrome closes.

## Permissions

| Permission | What it's used for |
| --- | --- |
| Tabs | Reading the titles, addresses and icons of open tabs, and switching between them |
| Storage | Keeping your settings, the recent-tab list and page previews, as described above |
| Scripting | Showing the switcher on top of the page you're on when you press the shortcut |
| Favicon | Showing each tab's site icon from Chrome's own icon cache |
| Access to all sites | Taking page previews and showing the switcher on any website |

## Chrome Web Store User Data Policy

The use of information received through Chrome's extension features follows the
[Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/user-data-faq),
including its Limited Use requirements.

## Removing your data

- Close Chrome to clear the recent-tab list and all previews.
- Turn off **Show page previews** in the extension's settings to delete previews
  straight away.
- Remove the extension from `chrome://extensions` to delete everything it has stored,
  including your settings.

## Changes to this policy

If this policy changes, the new version will be posted here with a new effective date.
If a change affects what the extension handles, it will be described in the extension's
Chrome Web Store listing.

## Contact

Questions about this policy or the extension: ben.perram2@gmail.com
