---
title: "Obsolete Members for KConfigBase"
description: "Deprecated members of KConfigBase."
parent: "kconfigcore/kconfigbase"
---

# Obsolete Members for KConfigBase

**The following members of class [KConfigBase](kconfigbase.md) are deprecated.** We strongly advise against using them in new code.

## Public Functions

- [bool sync()](#sync) (deprecated in 6.33)

## Obsolete Member Function Documentation {#obsolete-member-function-documentation}

### \[pure virtual, deprecated in 6.33\] bool KConfigBase::sync() {#sync}

This function is deprecated since 6.33. We strongly advise against using it in new code.

Syncs the configuration object that this group belongs to.

Unrelated concurrent changes to the same file are merged and thus not overwritten. Note however, that this object is not automatically updated with those changes.

Use [syncNow](kconfigbase.md#syncNow)() or [syncLater](kconfigbase.md#syncLater)() instead.
