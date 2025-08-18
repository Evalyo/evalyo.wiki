Evalyo should be
- Platform-independent and runnable on major operating systems (Linux, Windows, macOS), with production deployments typically on Linux.
- Implemented primarily in Python and Django, with worker components supporting multiple languages (e.g. C++, Java, Python).
- Integrated with common deployment tools (Docker/container orchestration, systemd, etc).
- Runnable from the command line for both server and judge workers, or run as background service.
- Have minimal runtime dependencies; additional language toolchains may be required to compile user submissions.
- Developed under a liberal open-source license, with all required dependencies compatible with open-source distribution.
- Operable in environments with limited or no internet connectivity during contests, to ensure fairness and security.