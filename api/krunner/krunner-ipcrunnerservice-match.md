---
title: "KRunner::IpcRunnerService::Match Struct"
description: "Framework for Plasma runners."
---

# KRunner::IpcRunnerService::Match Struct

Framework for Plasma runners. [More...](#details)

- **Header:** `#include <Match>`
- **CMake:** `find_package(KF6 REQUIRED COMPONENTS Runner)`  
  `target_link_libraries(mytarget PRIVATE KF6::Runner)`

[List of all members, including inherited members](krunner-ipcrunnerservice-match-members.md)

## Detailed Description {#details}

One result. `id` is passed back to [run](krunner-ipcrunnerservice.md#run)(); `actionIds` limits the actions shown to those from [actions](krunner-ipcrunnerservice.md#actions)() (empty: all of them).
