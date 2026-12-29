---
title: "KNarrow::NarrowingError Struct"
description: "Exception type for narrowing errors."
---

# KNarrow::NarrowingError Struct

Exception type for narrowing errors. [More...](#details)

- **Header:** `#include <NarrowingError>`
- **CMake:** `find_package(KF6 REQUIRED COMPONENTS CoreAddons)`  
  `target_link_libraries(mytarget PRIVATE KF6::CoreAddons)`

[List of all members, including inherited members](knarrow-narrowingerror-members.md)

## Public Functions

- [KNarrow::NarrowingErrorType type() const](#type)
- [const char \*what() const](#what)

## Detailed Description {#details}

## Member Function Documentation {#member-function-documentation}

### \[noexcept\] KNarrow::NarrowingErrorType NarrowingError::type() const {#type}

Returns the type of narrowing error that occurred

### \[override virtual noexcept\] const char \*NarrowingError::what() const {#what}

Returns a human-readable description of the narrowing error
