---
title: Runners in their own program
description: Write a KRunner plugin that runs as a separate program, started on demand and reached over Sonic IPC.
source_authors: [SonicDE contributors]
license: CC BY-SA 4.0
license_url: https://creativecommons.org/licenses/by-sa/4.0/
checked_against: "sonic-frameworks-runner (src/ipcrunnerservice.h, src/ipcrunner.cpp, src/kpluginmetadata_utils_p.h, autotests/ipcrunnertest.cpp), sonic-workspace (runners/filesearch/); written from the code and its tests"
---

# Runners in their own program

A runner can run as its own program instead of inside the launcher. That keeps slow or crash-prone work,
such as walking folders or opening files, out of KRunner and the launcher menus. The program is a
[Sonic IPC](../../libraries/sonic-ipc.md) service: the launcher starts it the first time it searches,
it runs once per user, and it may exit when it's idle. No D-Bus or service manager is involved.

The launcher's **File Search** runner in sonic-workspace (`runners/filesearch/`) is a complete example.

## The program

Subclass `KRunner::IpcRunnerService` (`#include <KRunner/IpcRunnerService>`, `KF6::Runner`), call
`listen()` and run the event loop:

```cpp
#include <KRunner/IpcRunnerService>

#include <QCoreApplication>

class ExampleRunner : public KRunner::IpcRunnerService
{
public:
    ExampleRunner()
        : KRunner::IpcRunnerService(QStringLiteral("org.sonicde.runners.example"))
    {
    }

    QList<Match> match(const QString &query) override
    {
        if (!query.startsWith(QLatin1String("hello"))) {
            return {};
        }
        Match match;
        match.id = QStringLiteral("hello");
        match.text = QStringLiteral("Hello, world");
        match.iconName = QStringLiteral("face-smile");
        match.relevance = 0.8;
        return {match};
    }

    void run(const QString &matchId, const QString &actionId, const QString &activationToken) override
    {
        // matchId is the Match::id the user chose; actionId is empty or one of actions()
    }
};

int main(int argc, char **argv)
{
    QCoreApplication app(argc, argv);
    ExampleRunner runner;
    if (!runner.listen()) {
        return 1; // another copy is running
    }
    return app.exec();
}
```

- `match(query)` returns the results. Each `Match` carries the usual text, subtext, icon, category,
  URLs and relevance, and an `id` that comes back to `run()`.
- `actions()` lists the actions offered on results; a `Match` can limit them with `actionIds`.
- `teardown()` is called when the user closes the launcher, to drop anything kept while they typed.
- Requests are answered one at a time, so keep `match()` quick. The launcher waits 1.5 s for each reply.

## Metadata and installation

The launcher finds the runner through a `.desktop` file in the `krunner/ipcplugins` data directory:

```ini
[Desktop Entry]
Name=Example
Comment=Says hello
Type=Service
Icon=face-smile
X-KDE-PluginInfo-Name=example
X-KDE-PluginInfo-EnabledByDefault=true
X-Plasma-API=SonicIpc
X-Sonic-Ipc-Service=org.sonicde.runners.example
X-Plasma-Runner-Min-Letter-Count=3
```

Install it, the program and its service file:

```cmake
add_executable(examplerunner main.cpp)
target_link_libraries(examplerunner KF6::Runner)
install(TARGETS examplerunner DESTINATION ${KDE_INSTALL_LIBEXECDIR})
install(FILES plasma-runner-example.desktop DESTINATION "${KDE_INSTALL_DATAROOTDIR}/krunner/ipcplugins")
sonic_ipc_install_service(NAME org.sonicde.runners.example EXECUTABLE ${KDE_INSTALL_FULL_LIBEXECDIR}/examplerunner)
```

`sonic_ipc_install_service()` comes from `find_package(SonicIpc)`. The service name in
`X-Sonic-Ipc-Service`, the constructor and the CMake call must be the same.

The [metadata keys](metadata.md) for C++ runners apply too, such as `X-Plasma-Runner-Min-Letter-Count`,
`X-Plasma-Runner-Match-Regex`, `X-Plasma-Runner-Unique-Results` and `X-Plasma-Runner-Weak-Results`.

## Waiting for a pause in typing

A runner that does real work per query can ask the launcher to hold its queries back until the user
stops typing:

```ini
X-Sonic-Runner-Debounce-Ms=1000
```

The launcher then waits that many milliseconds before it sends a query. If the user types again
meanwhile, the older query is dropped and never reaches the program, which isn't even started for it.
Other runners keep answering at once.

## Testing

`autotests/ipcrunnertest.cpp` in sonic-frameworks-runner shows a test that writes a service file and a
`.desktop` file into a temporary data directory, starts the runner through `KRunner::RunnerManager`
and checks matches, actions, runs and the pause in typing.
