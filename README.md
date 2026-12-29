# Add-ons for Sightline

The approved add-ons for [Sightline](https://github.com/Brambler/sightline) 0.2.0 and later. You don't need to download anything here: open Sightline, then Settings > Add-ons.

**This opens with Sightline 0.2.0.** Until then the list and the packages aren't here yet.

| Add-on | What it does |
|---|---|
| Render in Blender | Draws your camera paths and follow shots in Blender, with other light, weather, lenses and materials. Needs [Blender](https://www.blender.org/download/) 5.3. |
| Sightline Assistant | Lets an assistant app such as Claude or ChatGPT look at the demo you have open and, if you allow it, build cameras. |

## What is here

- `list.txt` is the list Sightline reads. Its first line is a signature, and Sightline takes the file only if the signature is right. Please don't edit it by hand: any change makes it invalid.
- The packages are under [Releases](https://github.com/Brambler/sightline-addons/releases). Sightline compares each download with the size and SHA-256 in the list.

## Other add-ons

Anybody can make one: [how add-ons work](https://github.com/Brambler/sightline/blob/main/docs/addons.md). Players can install yours with the link of its GitHub repository, in Settings > Add-ons. Sightline then marks it "Not reviewed".

## Problems

Tell us in Sightline's [issues](https://github.com/Brambler/sightline/issues) and name the add-on. If you found a way to misuse an add-on, please don't write it in an issue. Use [Report a vulnerability](https://github.com/Brambler/sightline/security/advisories/new) instead.
