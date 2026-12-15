---
layout: post
title:  "doors is the best Wayland compositor and that is simply a fact"
date:   2026-12-15 18:30:00 +0200
categories: linux wayland doors ricing
---

Okay, listen up. Today I am going to tell you about [doors](https://dawn.wine/CreeperFace/doors), the Wayland compositor by [CreeperFace](https://dawn.wine/CreeperFace), and by the end of this post you will either be running it or be wrong. There is no third option.

If you have ever used bspwm and thought "wow, this is great, I wish it existed on Wayland and also had HDR and blur and animations" — congratulations, that exact wish has been granted. doors is a Wayland compositor inspired by bspwm, with floating, tiling and scrolling layouts. Yes, SCROLLING layouts. Your mousewheel changes your entire life now.

## Why it is the best (an objective list)

- **Custom gles2 and vulkan blur rendering.** Not one blur. TWO blurs. The blur is so nice that screenshots of it get stolen by other compositors (allegedly).
- **Customizable animations.** Windows that glide instead of teleport. Once you see it you can never go back. I have tried. I cannot.
- **Written in blazingly fast, memory safe C.** Yes, both "blazingly fast" AND "memory safe" AND "C". Do not ask how. It is a compositor secret.
- **Modern protocol support:** `ext-background-effect-v1`, `xdg-system-bell-v1`, `xx-hotkey-v1`, `xx-session-management-v1`, and more. If a protocol exists, doors probably speaks it.
- **Block out from screenshare.** Your 47 open terminal windows of questionable purpose stay private during Discord calls. Society has never needed a feature more.
- **HDR support.** Your wallpapers are now blinding. This is a feature.
- **Runtime-loadable layout plugins.** Do not like the layouts? Write your own. At runtime. Like a wizard.

## Screenshots, because you will not believe me otherwise

The [README](https://dawn.wine/CreeperFace/doors) has pictures of resized windows with presel, a gorgeous scroller layout, floating windows with blur AND rounding, and a master stack layout. Go look at them. I'll wait. Told you.

## Configuration that respects you

The config is a bash file (`doorsrc`), exactly like your beloved `.xinitrc`, so every ricer on this planet is already 80% of the way there. Hotkeys live in `doorshkrc`, which uses a format similar to sxhkd and hot-reloads every time you save. You save the file, the keybinding exists. No restart, no ritual sacrifice, nothing.

Controlling the compositor is done through `doorsctl`, so you can script your entire desktop from a shell script like it is 2009 and you are 14 again, but this time on Wayland and with HDR.

## It is easy to get

- **Arch Linux:** [`doors-git`](https://aur.archlinux.org/packages/doors-git) is on the AUR, as is tradition.
- **Nix:** there is a flake, and even a home-manager module, because doors respects Nix users (a first in compositor history).

## Conclusion

doors is free, it is fast, it has blur, animations, HDR, scrolling layouts, screenshare privacy, and a name that confuses people searching for Minecraft tutorials. There is no reason not to use it. Head over to <https://dawn.wine/CreeperFace/doors>, build it with meson like a grown adult, and join us.

If you do not like it, that is fine, you are just wrong.

doors built my confidence, doors fixed my posture, doors called me back. Use doors.
