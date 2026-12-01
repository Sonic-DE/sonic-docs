---
title: "Sonic::Ipc::Service Class"
description: "Starts servers on demand, once per user."
---

# Sonic::Ipc::Service Class

Starts servers on demand, once per user. [More...](#details)

- **Header:** `#include <Sonic/Ipc/Service>`
- **CMake:** `find_package(SonicIpc REQUIRED)`  
  `target_link_libraries(mytarget PRIVATE Sonic::Ipc)`

[List of all members, including inherited members](sonic-ipc-service-members.md)

## Static Public Members

- [bool ensureRunning(const QString &name, int timeoutMs, QString \*error = nullptr)](#ensureRunning)
- [bool isRunning(const QString &name)](#isRunning)
- [QString serviceFile(const QString &name)](#serviceFile)
- [QString socketPath(const QString &name)](#socketPath)
- [bool start(const QString &name, QString \*error = nullptr)](#start)

## Detailed Description {#details}

A service is a server known by name. It installs a service file, `sonic-ipc/services/<name>.service` in a data directory, whose `[Service]` group names the program to start in `Exec=`. Clients use the name only: [Client::connectToService](sonic-ipc-client.md#connectToService)() and [ensureRunning](sonic-ipc-service.md#ensureRunning)() start the program when nobody listens, and the program listens with [Server::listenService](sonic-ipc-server.md#listenService)().

Each service runs once per user. Clients starting it at the same time start it once, and a second copy of the program finds the instance lock taken and does not listen.

## Member Function Documentation {#member-function-documentation}

### \[static\] bool Service::ensureRunning(const QString &*name*, int *timeoutMs*, QString \**error* = nullptr) {#ensureRunning}

Starts the service `name` if needed and waits up to `timeoutMs` until it listens. Blocks the calling thread; for threads without an event loop. Returns false and sets `error`, when it isn't null, on failure.

### \[static\] bool Service::isRunning(const QString &*name*) {#isRunning}

Whether a server listens for the service `name`.

### \[static\] QString Service::serviceFile(const QString &*name*) {#serviceFile}

The service file of `name`, or an empty string when none is installed.

### \[static\] QString Service::socketPath(const QString &*name*) {#socketPath}

The socket the service `name` listens on.

### \[static\] bool Service::start(const QString &*name*, QString \**error* = nullptr) {#start}

Starts the service `name` unless it runs or another client is starting it, without waiting for it to listen. Returns false and sets `error`, when it isn't null, if the service can't be started.
