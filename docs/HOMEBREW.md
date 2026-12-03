# Homebrew Distribution

git-shelf is distributed via a [Homebrew tap](https://docs.brew.sh/Taps) at `Thingstead/homebrew-tap`.

## Installing

```bash
brew tap thingstead/tap
brew install git-shelf
```

## Updating

```bash
brew update
brew upgrade git-shelf
```

## Uninstalling

```bash
brew uninstall git-shelf
brew untap thingstead/tap
```

---

## Release process (maintainers)

### 1. Tag a release

Releases are driven by [Conventional Commits](https://www.conventionalcommits.org/). Push to `main` with a qualifying commit message and the release workflow creates a GitHub Release automatically:

| Commit prefix | Version bump |
|---|---|
| `feat:` | minor |
| `fix:`, `docs:`, `perf:`, `refactor:` | patch |
| `feat!:` or `BREAKING CHANGE:` | major |
| `test:`, `chore:` | no release |

### 2. Update the formula

The Thingstead tap checks the latest stable GitHub release daily. To publish sooner, run the **Sync git-shelf formula** workflow in [Thingstead/homebrew-tap](https://github.com/Thingstead/homebrew-tap/actions/workflows/sync-git-shelf.yml). The workflow verifies the archive checksum and tests the formula before publishing updates.

---

## Tap structure

The `Thingstead/homebrew-tap` repository can host multiple formulas:

```
Thingstead/homebrew-tap/
├── Formula/
│   ├── git-shelf.rb
│   └── other-tool.rb   # add more tools here
└── README.md
```

Users install any formula from the tap after a single `brew tap thingstead/tap`.
