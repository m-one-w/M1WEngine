# Documentation style guide

This guide helps contributors document M1WEngine, a Python game engine built with pygame, in a clear and consistent way.

## Write for game developers

- Start with what the reader can build or change.
- State the Python and pygame versions needed for an example.
- Explain engine terms such as scene, entity, component, and game loop on first use.
- Separate beginner tutorials from reference material for experienced users.

## Structure a tutorial

1. Describe the finished result.
2. List the files and assets the reader needs.
3. Build the example in small, runnable steps.
4. Explain why each important setting or method is used.
5. End with a way to test the result and ideas for extending it.

## Code examples

- Keep examples complete enough to run without hidden setup.
- Use names that match the current `m1wengine` package.
- Put file paths, class names, and commands in code formatting.
- Note where an example depends on an image, sound, or font asset.

## Diagrams and screenshots

- Give diagrams a short caption that states what they show.
- Update the system design diagram when documented architecture changes.
- Use descriptive alternative text for screenshots and diagrams.

## Review checklist

- Run new or changed examples where possible.
- Check links to `README.md`, `CONTRIBUTING.md`, and feature documentation.
- Confirm that installation steps match `requirements.txt` and `setup.py`.
- Remove references to removed classes, methods, and assets.
