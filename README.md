# SharpBrowse

A web browser for Windows, written from scratch in C#: its own HTML parser, styles, layout, JavaScript engine, network code and drawing (Direct2D), as one exe. There is no Chromium, Firefox or WebView in it.

It is young, and one person's project. Many everyday sites work, YouTube and GitHub among them, but keep another browser at hand for what doesn't, and don't make this your only one for things like banking yet.

## What it does

- **Pages:** JavaScript and WebAssembly, web fonts, video and sound, drawing in 2D and 3D, service workers, notifications and printing.
- **Blocks ads and trackers** from the start. You can turn that off for one site or for all, and hide something on a site for good with a right-click.
- **What you'd expect of a browser:** tabs that come back, private windows, history, bookmarks, downloads, finding on a page, spell checking, zoom, dark mode, and suggestions in the address bar from your own history.
- **Passwords** can be saved. They are encrypted on your computer, and Windows asks who is there before one is shown, copied or exported.
- **Developer tools** (F12): elements and styles, console, scripts with breakpoints, network, speed, memory, storage and problems, and a page in the size of a phone or a tablet, up to three sizes next to each other. An editor can debug a page in it too, with the debug adapter protocol.

## What it doesn't do yet

- **Copy-protected video**, as Netflix and most paid services use. Where SharpBrowse knows that, it offers to open the page in Microsoft Edge.
- **Heavy web apps** are slower than in the large browsers, since its JavaScript is interpreted.
- **Passkeys, webcam and microphone, video calls, and your location.**
- **Some checks whether you are human**, such as Cloudflare's, don't let it in.
- **Extensions and synchronizing between computers** aren't planned.

## Your privacy

- There is no account, and SharpBrowse doesn't collect or send anything about how you use it. Your history, bookmarks, cookies and passwords stay on your computer.
- Every page runs in a process of its own without rights: it can't get at your files. What sites embed in each other, such as a player, can't recognize you from one site to the next by cookies.
- **Before a page on the internet opens without encryption, it asks you.** It tries the encrypted way first, and remembers your answer for that site.
- **What it asks for by itself:** GitHub for a new version, once a day, and [easylist.to](https://easylist.to/) for the lists against ads and trackers, mostly every four days. Both see your network address but not what you open, and you can turn off both. For secure
  sites it can also fetch a list of withdrawn certificates, or a missing one, from the company that issued the site's certificate.
- **Secure DNS** is there to turn on: then the names of the sites you open are looked up over an encrypted connection, by Cloudflare, Quad9 or a server of your choice, and your network doesn't see those questions. The server you choose does.
- **Search suggestions** are off. If you turn them on, what you type in the address bar goes to your search engine.

*Help* in the menu has all of this in full.

## Download

Take `SharpBrowseSetup-x.y.z.exe` from the [latest release](https://github.com/MTurnhout/SharpBrowse-releases/releases/latest) and run it. It installs SharpBrowse for you alone, without administrator rights. Your default browser stays the one it is, unless you change that yourself.

- **To remove it**, go to *Installed apps* in Windows' settings. It asks whether your history, bookmarks and other data should go too.
- **Without installing:** take `SharpBrowse.exe` from the same release, put it in a folder of its own that you can write to, and run it.

Windows may say that it doesn't recognize the app, since it has no certificate of a known publisher: choose *More info*, then *Run anyway*.

SharpBrowse updates itself, and only with a version that is signed with its own key. *About SharpBrowse* in the menu looks for one right away, and `SharpBrowse.exe --updates off` stops it.

It needs Windows 10 version 2004 or later, 64-bit. It was only tried on Windows 11.

What each version brought is in the [release notes](https://github.com/MTurnhout/SharpBrowse-releases/releases) and under *What's new* in the menu.

## About this repository

It only holds the releases. The source code is not public.

The lists EasyList and EasyPrivacy are by [The EasyList authors](https://easylist.to/), under [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). SharpBrowse fetches them unchanged and has none of them in itself.
