---
title: "Avatar QML Type"
description: "An element that represents a user, either with initials, an icon, or a profile image."
---

# Avatar QML Type

An element that represents a user, either with initials, an icon, or a profile image. [More...](#details)

- Import Statement: import org.kde.kirigami

## Detailed Description {#details}

## Property Documentation {#property-documentation}

### asynchronous : bool {#asynchronous-prop}

Load the image asynchronously.

*See also* [Image.asynchronous](https://doc.qt.io/qt-6/qml-qtquick-image.html#asynchronous-prop)

### cache : bool {#cache-prop}

This property sets whether the provided image should be cached.

*See also* [Image.cache](https://doc.qt.io/qt-6/qml-qtquick-image.html#cache-prop)

### color : color {#color-prop}

This property holds the color to use for this avatar.

If not explicitly set, this defaults to generating a color from the name.

### icon group {#icon-prop}

### icon.color : color {#icon.color-prop}

### icon.height : int {#icon.height-prop}

### icon.name : string {#icon.name-prop}

### icon.source : string {#icon.source-prop}

### icon.width : int {#icon.width-prop}

This holds the placeholder icon to be shown in this Avatar when there is neither `name` nor `source` set.

### name : string {#name-prop}

This property holds the given name of a user.

The user's name will be used for generating initials and to provide the accessible name for assistive technology.

### source : url {#source-prop}

This property holds the source of the user's profile picture; an image.

*See also* [Image.source](https://doc.qt.io/qt-6/qml-qtquick-image.html#source-prop)

### sourceSize : int {#sourceSize-prop}

This property holds the source size of the user's profile picture.

*See also* [Image.sourceSize](https://doc.qt.io/qt-6/qml-qtquick-image.html#sourceSize-prop)
