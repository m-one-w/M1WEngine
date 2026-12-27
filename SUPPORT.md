# Support

This guide explains how to get help with M1WEngine, answers common questions, and lists first checks for installation and runtime problems.

## Getting support

Read the README and the documentation in `docs` first, then search existing issues. When you open an issue, include your operating system, Python version, M1WEngine version or commit, the exact command you ran, and the full error text. A small example that reproduces the problem is more useful than a full game project.

For general discussion, use the community link in the README. For contribution questions, read CONTRIBUTING.md.

## FAQ

### What is M1WEngine?

M1WEngine is an open source game engine built on pygame. It provides engine features and tools for building games in Python.

### Which Python version should I use?

The README states that the project was developed with Python 3.11.1. Other versions may work, but include your exact version in bug reports so differences are clear.

### How do I install dependencies?

From the repository root, run `pip install -r requirements.txt`. A virtual environment is recommended so project dependencies do not conflict with other Python work.

### How do I build a wheel?

Use the provided `wheel_builder.sh` script as described in the README. If the build fails, include the script output and your operating system in the report.

### Where are examples and feature notes?

Check the `docs`, `features`, and `test` folders. They show intended behaviour and can help narrow down whether a problem is in your game code or in the engine.

## Troubleshooting

### `ModuleNotFoundError` when starting a game

Confirm the virtual environment is active, then reinstall dependencies with `pip install -r requirements.txt`. Check that the Python interpreter running the game is the same one used by pip.

### pygame cannot open a window

Update your graphics drivers, try running from a local desktop session rather than a headless shell, and note any display or SDL error text. On Linux, check that the required system libraries for pygame are installed.

### The game runs slowly

Reduce window size and asset sizes for a test, profile the main loop, and check whether large images or sounds are loaded every frame instead of once at startup.

### Tests or linting fail locally

Run the failing command again from a clean checkout to confirm the failure is repeatable. Include the command, the first error, and whether you changed code before running it.
