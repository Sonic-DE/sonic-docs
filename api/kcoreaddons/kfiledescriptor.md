---
title: "KFileDescriptor Class"
description: "Owning container for a file descriptor that automatically closes it on destruction. This class was introduced in Qt 6.33."
---

# KFileDescriptor Class

Owning container for a file descriptor that automatically closes it on destruction. This class was introduced in Qt 6.33. [More...](#details)

- **Header:** `#include <KFileDescriptor>`
- **Since:** Qt 6.33
- **CMake:** `find_package(KF6 REQUIRED COMPONENTS CoreAddons)`  
  `target_link_libraries(mytarget PRIVATE KF6::CoreAddons)`

[List of all members, including inherited members](kfiledescriptor-members.md)

## Public Functions

- [KFileDescriptor()](#KFileDescriptor)
- [KFileDescriptor(int fd)](#KFileDescriptor-2)
- [KFileDescriptor(KFileDescriptor &&other)](#KFileDescriptor-1)
- [~KFileDescriptor()](#dtor.KFileDescriptor)
- [KFileDescriptor duplicate() const](#duplicate)
- [int get() const](#get)
- [bool isValid() const](#isValid)
- [void reset()](#reset)
- [int take()](#take)
- [KFileDescriptor::operator bool() const](#operator-bool)
- [KFileDescriptor &KFileDescriptor::operator=(KFileDescriptor &&other)](#operator-eq)

## Detailed Description {#details}

> **Warning:** This class is not supported on Windows.

## Member Function Documentation {#member-function-documentation}

### \[constexpr noexcept\] KFileDescriptor::KFileDescriptor() {#KFileDescriptor}

Constructs an invalid [KFileDescriptor](kfiledescriptor.md)

### \[explicit\] KFileDescriptor::KFileDescriptor(int *fd*) {#KFileDescriptor-2}

Constructs a [KFileDescriptor](kfiledescriptor.md) that takes ownership of the given file descriptor

### \[noexcept\] KFileDescriptor::KFileDescriptor(KFileDescriptor &&*other*) {#KFileDescriptor-1}

Moves a [KFileDescriptor](kfiledescriptor.md)

### \[noexcept\] KFileDescriptor::~KFileDescriptor() {#dtor.KFileDescriptor}

Destroys the [KFileDescriptor](kfiledescriptor.md) and closes the file descriptor if it is valid

### KFileDescriptor KFileDescriptor::duplicate() const {#duplicate}

Duplicates the [KFileDescriptor](kfiledescriptor.md) and its backing fd. The copy is always CLOEXEC.

### int KFileDescriptor::get() const {#get}

Returns the file descriptor. The [KFileDescriptor](kfiledescriptor.md) continues to have ownership!

### bool KFileDescriptor::isValid() const {#isValid}

Returns true if the [KFileDescriptor](kfiledescriptor.md) is valid (i.e. != -1)

### void KFileDescriptor::reset() {#reset}

Resets the [KFileDescriptor](kfiledescriptor.md) to an invalid state, closing the file descriptor if it is valid.

### int KFileDescriptor::take() {#take}

Releases ownership to the caller. The [KFileDescriptor](kfiledescriptor.md) becomes invalid.

### \[explicit\] KFileDescriptor::operator bool() const {#operator-bool}

Returns true if the [KFileDescriptor](kfiledescriptor.md) is valid (i.e. != -1)

### \[noexcept\] KFileDescriptor &KFileDescriptor::operator=(KFileDescriptor &&*other*) {#operator-eq}

Moves a [KFileDescriptor](kfiledescriptor.md)
