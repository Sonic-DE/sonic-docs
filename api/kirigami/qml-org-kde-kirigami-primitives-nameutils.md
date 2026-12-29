---
title: "NameUtils QML Type (Singleton)"
description: "Some utilities for processing names."
---

# NameUtils QML Type (Singleton)

Some utilities for processing names. [More...](#details)

- Import Statement: import org.kde.kirigami.primitives

> **Note:** **Note:** This type is a QML singleton. There is only one instance of this type in the QML engine.

## Detailed Description {#details}

Given a string, typically a person name, this can extract initials or assign a color for the name, useful for avatars.

*See also* [Avatar](qml-org-kde-kirigami-avatar.md)

## Method Documentation {#method-documentation}

### color colorsFromString(string *name*) {#colorsFromString-method}

Give a possible color for the string, use to have avatars of discernable colors

### string initialsFromString(string *name*) {#initialsFromString-method}

Extract suitable initials from a name, for instance the first letter of the name plus the first letter of the surname

### bool isStringUnsuitableForInitials(string *name*) {#isStringUnsuitableForInitials-method}

Returns true if the string is not suitablefor initials, such as if is in parts of Unicode this class doesn't understand
