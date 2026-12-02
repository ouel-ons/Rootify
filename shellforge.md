# ShellForge
Learn Linux by doing. A local, unprivileged training CLI for Ubuntu or WSL with Python 3.10+.

## Install
From this repository: `uv tool install .` (if uv is installed), or create a virtual environment with `python3 -m venv .venv`, activate with `source .venv/bin/activate`, and run `python -m pip install .`. Alternatively, without installing anything, run `PYTHONPATH=src python3 -m shellforge list` from the repository (use the installed CLI for convenience in workspaces).

## Play
Run `shellforge list`, then `shellforge start 02`. Copy the printed cd command into your shell. Use normal Linux commands to solve the exercise. Run `shellforge hint` for help, `shellforge check` for state challenges, or `shellforge submit 'SHELLFORGE{...}'` with the actual flag for flag challenges. `shellforge status` displays progress. `shellforge info` repeats the objective. `shellforge reset` starts the active challenge again and preserves the previous workspace. `shellforge where` prints its location. Starting an existing challenge resumes it. XP is awarded only once.

All data lives in ~/.shellforge. No sudo needed. Use a dedicated Linux account or VM for workshops; this is not a security sandbox or tamper-proof competition. The process exercise only observes a student-owned sleep process; students stop their own process manually. Use the Linux filesystem in WSL, not /mnt/c, for permissions exercises.

## Development
`PYTHONPATH=src python3 -m unittest discover -s tests -v`
Challenge definitions live in src/shellforge/challenges.py. The engine creates fixtures and validates outcomes; the CLI handles commands. No runtime third-party dependencies. Installing via pip or uv may need build dependencies downloaded.

## Workshop
Use challenges 01–07 for terminal and files, 08–10 for pipes, 11–12 for system basics, and 13 for the final treasure hunt. Select a subset for a two-hour session. Package management is a separate live demonstration.
