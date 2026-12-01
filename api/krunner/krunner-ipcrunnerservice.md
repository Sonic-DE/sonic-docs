---
title: "KRunner::IpcRunnerService Class"
description: "Base class for a runner that runs as its own program and answers over Sonic IPC."
---

# KRunner::IpcRunnerService Class

Base class for a runner that runs as its own program and answers over Sonic IPC. [More...](#details)

- **Header:** `#include <KRunner/IpcRunnerService>`
- **CMake:** `find_package(KF6 REQUIRED COMPONENTS Runner)`  
  `target_link_libraries(mytarget PRIVATE KF6::Runner)`
- **Inherits:** [QObject](https://doc.qt.io/qt-6/qobject.html)

[List of all members, including inherited members](krunner-ipcrunnerservice-members.md)

## Public Functions

- [IpcRunnerService(const QString &serviceName, QObject \*parent = nullptr)](#IpcRunnerService)
- [KRunner::Actions actions()](#actions)
- [bool listen()](#listen)
- [QList\<KRunner::IpcRunnerService::Match\> match(const QString &query)](#match)
- [void run(const QString &matchId, const QString &actionId, const QString &activationToken)](#run)
- [void teardown()](#teardown)

## Detailed Description {#details}

The program subclasses it, calls [listen](krunner-ipcrunnerservice.md#listen)() and runs its event loop. The runner's metadata, a `.desktop` file in `krunner/ipcplugins`, names the service with `X-Plasma-API=SonicIpc` and `X-Sonic-Ipc-Service=<name>`; the program installs a Sonic IPC service file for the same name, so it starts the first time it's needed and runs once.

## Member Function Documentation {#member-function-documentation}

### \[explicit\] IpcRunnerService::IpcRunnerService(const QString &*serviceName*, QObject \**parent* = nullptr) {#IpcRunnerService}

Creates the service `serviceName` with the given `parent`.

### \[virtual\] KRunner::Actions IpcRunnerService::actions() {#actions}

The actions offered on results.

### bool IpcRunnerService::listen() {#listen}

Starts answering requests. Returns false when another copy already runs or the socket can't be created; the program should then exit.

### \[pure virtual\] QList\<KRunner::IpcRunnerService::Match\> IpcRunnerService::match(const QString &*query*) {#match}

The results for `query`.

### \[pure virtual\] void IpcRunnerService::run(const QString &*matchId*, const QString &*actionId*, const QString &*activationToken*) {#run}

Runs the result `matchId`, with `actionId` when the user chose one of [actions](krunner-ipcrunnerservice.md#actions)(). `activationToken` lets a started window take focus.

### \[virtual\] void IpcRunnerService::teardown() {#teardown}

Called when the user closes the launcher, to drop anything kept while typing.
