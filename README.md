# SpaceSim

**SpaceSim is an early-stage, open-source Unity project exploring the foundations of a space-simulation experience.** It is currently a project scaffold, not a finished or playable game. The repository is being prepared in public so that its direction, implementation, and future contributions can be developed transparently.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

## Project at a glance

- **Engine:** Unity `6000.6.0f1`
- **Rendering:** High Definition Render Pipeline (HDRP) `17.7.0`
- **Input:** Unity Input System `1.20.0`
- **License:** MIT (see [third-party license note](#license-and-third-party-content))
- **Status:** Early prototype foundation; no complete gameplay loop or release build yet

## What is here today

The repository currently contains a small Unity HDRP project foundation: project settings and package lockfiles, a starter scene (`Assets/OutdoorsScene.unity`) with camera/lighting/sky setup, and an Input System actions asset with player and UI action maps. These are starting points for development; the presence of action definitions does not mean a complete playable controller or simulation is implemented.

There is not yet a published game build, feature-complete simulation, or automated Unity test suite. We will update this section as those become available rather than implying they already exist.

## Direction

The goal is to grow SpaceSim into a space-simulation project through small, reviewable milestones. The initial priorities are:

1. Define and document the core experience and first playable milestone.
2. Build a minimal, reproducible gameplay loop and explain how to try it.
3. Develop simulation and navigation systems in focused, testable increments.
4. Add screenshots, builds, and verification instructions when there is something useful to showcase.
5. Keep the project approachable to contributors through clear issues and pull requests.

Have an idea? [Open an issue](https://github.com/Daredaevil/SpaceSim/issues) to discuss it before taking on a large change.

## Getting started

### Requirements

- Unity Hub and Unity Editor `6000.6.0f1` (see `ProjectSettings/ProjectVersion.txt`).
- Git. Git LFS is only needed if assets added in the future require it.
- A desktop system supported by this Unity Editor version.

### Open in Unity

```bash
git clone https://github.com/Daredaevil/SpaceSim.git
cd SpaceSim
```

In Unity Hub, choose **Add > Add project from disk**, select the cloned folder, and open it with the specified Unity version. Allow package resolution and asset import to finish. The starter scene is `Assets/OutdoorsScene.unity`.

This repository is currently a development foundation, so opening the scene is not the same as launching a finished game.

## Repository map

```text
Assets/             Unity scenes, settings, input actions, and project content
Packages/           Package manifest and lockfile
ProjectSettings/    Unity project and editor configuration
.github/            Issue and pull request templates
CLAUDE.md           Project-specific instructions for Claude Code and contributors
CONTRIBUTING.md     Contribution workflow and repository conventions
LICENSE             MIT license for the repository's original code
```

Unity-generated folders such as `Library/`, `Temp/`, `Obj/`, and local build output should remain untracked. Keep Unity `.meta` files with their assets.

## Working with Claude and other AI assistants

AI assistance is intended to help the maintainer move this project forward responsibly—not to claim features or testing that do not exist. Planned useful tasks include exploring design alternatives, implementing small Unity/C# changes, reviewing diffs, improving documentation, and helping create focused tests as the project gains testable systems. The maintainer remains responsible for decisions, code review, licensing, and validating changes in Unity.

AI-generated changes should be treated like any other contribution: keep them scoped, review the complete diff, and verify them in the Editor where appropriate. Do not provide private credentials, secrets, or personal data to an assistant. See [`CLAUDE.md`](CLAUDE.md) for repository-specific working guidance. This section describes intended use; it does not claim that Claude has already been used to build the current project.

## Contributing

Contributions and constructive feedback are welcome. Start with [CONTRIBUTING.md](CONTRIBUTING.md), check existing [issues](https://github.com/Daredaevil/SpaceSim/issues), and use the repository's issue and pull request templates. For larger gameplay or architecture proposals, please discuss the approach in an issue first.

## License and third-party content

Original repository code and documentation are provided under the [MIT License](LICENSE). Unity, packages, templates, and any third-party assets remain subject to their own terms and licenses; the repository's MIT license does not relicense those materials. Please document the source and license of any third-party content added to the project.
