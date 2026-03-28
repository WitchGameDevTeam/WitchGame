# Witch-Game

Witch-Game is an RPG Maker MV project.

## Project Tree

```text
Witch-Game/
├── Game.rpgproject
├── index.html
├── package.json
├── audio/
├── data/
├── fonts/
├── icon/
├── img/
├── js/
└── movies/
```

- `data/` game database and map JSON files
- `js/` engine scripts and plugin configuration
- `img/` image assets
- `audio/` sound assets
- `movies/` movie assets
- `fonts/` fonts used by the game
- `icon/` app icon files

## Getting Started

1. Open the project in RPG Maker MV using `Game.rpgproject`.
2. Edit maps/events/database in the RPG Maker editor.
3. Run a playtest from RPG Maker MV.

## Version Control Notes

- Keep project content tracked (`data`, `js`, `img`, `audio`, and other asset folders).
- Save files and local build artifacts are ignored in `.gitignore`.

## Team Workflow

1. Pull latest changes before editing.
2. Commit focused changes with clear messages.
3. Avoid committing generated save data.
