---
title: "KIO::FuseMountJob Class"
description: "FuseMountJob makes a URL reachable through a local path using kio-fuse. This class was introduced in Qt 6.33."
---

# KIO::FuseMountJob Class

[FuseMountJob](kio-fusemountjob.md) makes a URL reachable through a local path using kio-fuse. This class was introduced in Qt 6.33. [More...](#details)

- **Header:** `#include <KIO/FuseMountJob>`
- **Since:** Qt 6.33
- **CMake:** `find_package(KF6 REQUIRED COMPONENTS KIO)`  
  `target_link_libraries(mytarget PRIVATE KF6::KIOCore)`
- **Inherits:** [KJob](../kcoreaddons/kjob.md)

[List of all members, including inherited members](kio-fusemountjob-members.md)

## Public Functions

- [FuseMountJob(const QUrl &url, QObject \*parent = nullptr)](#FuseMountJob)
- [QString localPath() const](#localPath)
- [void setTimeout(int msecs)](#setTimeout)
- [void start()](#start)
- [QUrl url() const](#url)

## Detailed Description {#details}

This is useful for handing files from any KIO location to code that only understands local paths, e.g. a library that expects a file name.

The job asks the kio-fuse service to mount the URL and returns the local path where it is reachable. The service is started on demand if it is installed. A local file URL is returned as its path without mounting.

If kio-fuse is not available, the job fails with KIO::ERR\_UNSUPPORTED\_ACTION, which lets callers fall back to another approach, e.g. copying the file. This is also the case when KIO was built without D-Bus support.

```cpp
auto *job = new KIO::FuseMountJob(url, this);
connect(job, &KJob::result, this, [job]() {
    if (!job->error()) {
        const QString path = job->localPath();
        ...
    }
});
job->start();
```

## Member Function Documentation {#member-function-documentation}

### \[explicit\] FuseMountJob::FuseMountJob(const QUrl &*url*, QObject \**parent* = nullptr) {#FuseMountJob}

Creates a [FuseMountJob](kio-fusemountjob.md) for `url`.

### QString FuseMountJob::localPath() const {#localPath}

Returns the local path where [url](kio-fusemountjob.md#url)() is reachable.

Call this in a slot connected to the [result](../kcoreaddons/kjob.md#result)() signal, and only after making sure no error happened.

### void FuseMountJob::setTimeout(int *msecs*) {#setTimeout}

Sets how long to wait for kio-fuse, in milliseconds, before failing with KIO::ERR\_SERVER\_TIMEOUT.

By default there is no timeout, since mounting can involve asking the user for a password. Kill the job to stop waiting.

Must be called before [start](kio-fusemountjob.md#start)().

### \[override virtual\] void FuseMountJob::start() {#start}

Reimplements: [KJob::start()](../kcoreaddons/kjob.md#start).

Starts the job.

### QUrl FuseMountJob::url() const {#url}

Returns the URL the job was created for.
