# rabov design notes

These design notes explain why rabov keeps its sep mixed report sorted, small and free of runtime dependencies.

Goal: sep mixed for file paths. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Reserved names like CON and NUL cannot be files on Windows, so this case is handled explicitly.
