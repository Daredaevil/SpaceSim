# Claude Code guidance for SpaceSim

## Project facts

- This is an early-stage Unity project, not a finished or currently playable game.
- Unity Editor version: `6000.6.0f1` (`ProjectSettings/ProjectVersion.txt`).
- Render pipeline: HDRP `17.7.0`; Input System package: `1.20.0` (`Packages/manifest.json`).
- `Assets/OutdoorsScene.unity` is a starter scene. `Assets/InputSystem_Actions.inputactions` contains action maps, but do not assume there is a runtime controller or gameplay implementation unless you verify it in the repository.
- The repository is MIT-licensed; that does not change licenses for Unity packages or third-party assets.

## How to make changes

- First inspect the relevant assets, package versions, and current project conventions. Keep changes small and explain the reason for them.
- Preserve Unity `.meta` files and stable asset GUIDs when creating, moving, or renaming assets. Avoid unrelated serialized scene or project-setting edits.
- Do not add packages, assets, or external services without a clear need. Check redistribution/license terms before adding third-party content.
- Never commit Unity-generated or machine-specific directories/files such as `Library/`, `Temp/`, `Obj/`, local settings, or build output.
- Do not claim a feature, successful build, test, or runtime behavior unless it has actually been implemented or verified. There is no documented automated Unity test command yet; state what could and could not be verified.
- For code changes, inspect the final diff for scope, correctness, and accidental generated files. For scene changes, describe the Editor steps needed for a human to validate them.
- Never request, print, or commit credentials, tokens, private keys, or personal data.

## Communication

In summaries, say what changed, why it changed, and how it was verified. Flag assumptions and any Unity Editor checks that remain for the maintainer. For larger gameplay or architecture proposals, recommend discussing the design in a GitHub issue before implementing it.
