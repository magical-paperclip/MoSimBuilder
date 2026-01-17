The purpose of Builder is to be a simple to use FRC robot creation toolset.

The project is in Beta, as such there may be bugs or features that seem missing.

## [Getting Started Documentation](Documentation/GettingStarted.md)
The team behind Builder has put together an extremely useful set of documentation to teach users the basics of the system and how to use it to its fullest.

## [Further Reading](Documentation/FurtherReading.md)
A quick link to the core documentation for those familiar with unity and project setup

## [Contributing](Documentation/Contributing.md)
The expectations when contributing as well as the Spirit of builder

For a step-by-step contribution guide and templates, see the contributing documentation: [Documentation/Contributing.md](Documentation/Contributing.md)

## Git LFS (Large File Storage)
This repository includes a `.gitattributes` that marks common Unity binary assets for Git LFS to keep the repository responsive.

Quick setup (macOS):
```bash
# install git-lfs if you don't have it
brew install git-lfs
git lfs install
# (first time) ensure .gitattributes is tracked and commit it
git add .gitattributes
git commit -m "Add .gitattributes for Git LFS"
```

If you already have large binary files committed and want to move them into LFS, consider using:
```bash
# Example: migrate PNG, FBX, prefabs, audio, video into LFS (run carefully)
git lfs migrate import --include="*.png,*.jpg,*.fbx,*.prefab,*.unity,*.wav,*.mp4"
```

### CI Check
A GitHub Actions workflow (`.github/workflows/check-large-files.yml`) runs on every push/PR to verify no large files (>10MB) are committed without Git LFS tracking.

## Beta 2 Plans
  - Improve Base Tooling
  - Clean up some messy spots

## Beta 3 Plans 
  - Top Down Event based input for no Code Solution

# Beta 4 Plans
  - field creation tools

## Pre Release 1 plans
- Ship as an actual .exe game with the ability to share robots and fields
## Pre Release 2 Plans
- Robot Rules
- Game Piece Animations
- custom parts
- Motor Approximation
