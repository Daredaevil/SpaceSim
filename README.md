# SpaceSim

A Unity space-simulation project built as an experimental playground for space, exploration, and interactive systems.

## Project status

SpaceSim is an early-stage public project. It currently serves as a foundation for experimentation and is expected to change significantly as gameplay systems, scenes, and content are developed.

## Current foundation

- Unity `6000.6.0f1`
- Input System actions asset
- An outdoor scene for experimentation
- Project settings and reusable asset organization
- Editor tooling space under `Assets/Editor`

## Getting started

### Requirements

- Unity `6000.6.0f1`
- Git with Git LFS support if future project assets require it
- A desktop platform supported by the installed Unity version

### Open the project

Clone the repository:

```bash
git clone https://github.com/Daredaevil/SpaceSim.git
cd SpaceSim
```

Open the repository folder in Unity Hub using the Unity version listed in `ProjectSettings/ProjectVersion.txt`. After the project imports, open the available scene under `Assets` and press Play.

## Repository structure

- `Assets/` — scenes, input actions, editor tools, and project content
- `Packages/` — Unity package manifest and lock file
- `ProjectSettings/` — Unity editor and project configuration

Generated directories such as `Library/`, `Temp/`, `Obj/`, and `Builds/` should not be committed.

## Roadmap

The initial direction is to grow the project into a coherent space-simulation experience. Near-term areas include:

- Defining the core player and simulation loop
- Expanding navigation and input systems
- Building a more complete space environment
- Adding documentation and reproducible test scenes
- Establishing performance and content contribution guidelines

Ideas and proposals are welcome in GitHub Issues.

## Contributing

Contributions are welcome, especially for focused improvements to project tooling, documentation, input, and reusable gameplay systems. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

## License

SpaceSim is released under the [MIT License](LICENSE). Third-party Unity packages, assets, and other dependencies remain under their respective licenses.
