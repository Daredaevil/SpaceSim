# Contributing to SpaceSim

Thanks for helping develop SpaceSim.

## Before you start

- Search existing issues and pull requests before opening a new one.
- Open an issue for substantial gameplay, architecture, or package changes before investing in implementation.
- Keep pull requests focused and avoid committing generated Unity folders.

## Development setup

1. Install Unity `6000.6.0f1` through Unity Hub.
2. Clone the repository and open it as a Unity project.
3. Let Unity finish importing assets before making changes.
4. Test the affected scene and systems in the Unity Editor.

## Pull requests

Please include:

- What changed and why.
- Which scene, asset, package, or editor tool is affected.
- Reproduction or verification steps.
- Screenshots or a short recording for visible changes when useful.

Do not commit `Library/`, `Temp/`, `Obj/`, `Builds/`, local settings, credentials, or machine-specific files. Preserve Unity `.meta` files when moving or adding assets.

## Reporting issues

Include the Unity version, operating system, reproduction steps, expected behavior, actual behavior, and any relevant Editor logs. Remove personal or machine-specific information from attachments.

## Asset and dependency licensing

Before adding third-party assets, packages, fonts, or code, confirm that their license permits redistribution and document the dependency where appropriate. Do not assume that the repository's MIT License covers third-party content.

By contributing, you agree that your contributions may be distributed under the repository's MIT License.
