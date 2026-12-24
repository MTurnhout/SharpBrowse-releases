# SharpBrowse

A small web browser for Windows, written from scratch in C#: its own HTML parser, CSS, layout and drawing (Direct2D), as one exe.

It is an early experiment. There is no JavaScript yet, and no video, so many sites don't work. Signing in works at sites that do it with an ordinary form; try it with an
account that matters little first, and don't use it for anything sensitive.

Only the site that you visit can keep cookies, encrypted on your disk; others with a picture or a file on its page get none.

It blocks ads and trackers, by the lists EasyList and EasyPrivacy of [The EasyList authors](https://easylist.to/) (CC BY-SA 3.0). It gets those from easylist.to by itself, mostly every four days; that site sees
your network address, but not what you open. The settings can turn it off, and the menu for one site. It also takes what tells companies where you came from out of addresses (`utm_source`,
`fbclid` and the like), and with a right-click you can hide something on a site for good.

## Download

Take `SharpBrowseSetup-x.y.z.exe` from the [latest release](https://github.com/MTurnhout/SharpBrowse-releases/releases/latest) and run it. It
installs SharpBrowse for you alone, without administrator rights, with a shortcut in the Start menu. Your default browser stays the one it is.

- **To remove it**, go to *Installed apps* in Windows' settings. Your history, bookmarks, tabs and settings stay unless you say that they should go too.
- **Without installing:** take `SharpBrowse.exe` from the same release, put it in a folder of its own that you can write to, and run it.

Both look for a new version once a day and update themselves; *About SharpBrowse* in the menu looks right away, and `SharpBrowse.exe --updates off` stops it. An update is only used when it is
signed with SharpBrowse's own key. It needs Windows 10 2004 or later, 64-bit, and was only tried on Windows 11.

Windows can say that it doesn't recognize the app, since it has no certificate of a known publisher: *More info*, then *Run anyway*.

## About this repository

This repository only holds the releases. The source code is not public.
