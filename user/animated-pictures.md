---
title: Animated pictures
description: SonicDE plays animated PNG pictures as well as animated GIFs.
source_authors: [SonicDE contributors]
license: CC BY-SA 4.0
license_url: https://creativecommons.org/licenses/by-sa/4.0/
checked_against: "sonic-frameworks-image-formats (src/imageformats/apng.cpp, autotests/apngtest.cpp); written from the code and tested on a CachyOS test machine"
---

# Animated pictures

SonicDE plays **animated PNG** pictures (also called APNG), not just animated GIFs. Animated PNGs look sharper than GIFs and can have smooth, partly transparent edges, so many websites and chat programs now use them for stickers and short animations.

## Where they play

Any program that plays animated GIFs plays animated PNGs in the same way: they move, keep their timing and repeat as often as the picture says.

Where a program shows a still image, such as a thumbnail in the file manager, you see the first frame of the animation.

## File names

Animated PNGs work whether the file name ends in `.apng` or in plain `.png`. Most animated PNGs you download end in `.png`, because programs that can't play the animation still show a still picture from it.

Ordinary PNG pictures aren't affected: they open exactly as before.
