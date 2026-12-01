---
title: "Obsolete Members for KFileItem"
description: "Deprecated members of KFileItem."
parent: "kiocore/kfileitem"
---

# Obsolete Members for KFileItem

**The following members of class [KFileItem](kfileitem.md) are deprecated.** We strongly advise against using them in new code.

## Properties

- [\[read-only, deprecated in 6.32\] isSlow : bool](#isSlow-prop)

## Public Functions

- [bool isSlow() const](#isSlow) (deprecated in 6.32)

## Obsolete Property Documentation {#obsolete-property-documentation}

### \[read-only, deprecated in 6.32\] isSlow : bool {#isSlow-prop}

This property is deprecated since 6.32. We strongly advise against using it in new code.

Use [isOnRemoteStorage](kfileitem.md#isOnRemoteStorage).

## Obsolete Member Function Documentation {#obsolete-member-function-documentation}

### \[deprecated in 6.32\] bool KFileItem::isSlow() const {#isSlow}

This function is deprecated since 6.32. We strongly advise against using it in new code.

Returns `true` if the file is a remote URL, or a local file on a network mount. It will return `false` only for really-local file systems. Use [isOnRemoteStorage](kfileitem.md#isOnRemoteStorage).
