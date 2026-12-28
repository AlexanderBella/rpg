# TP2 – Modular RPG

*(English translation of [enonce.md](../enonce.md))*

Due before 12:00 on December 15, 2026, alone or in a team of 2 or 3.

## Goal

A console role-playing game (RPG): the player creates a hero and leads them to a goal of your choice (defeat the boss, find the treasure, complete 3 quests, etc.). The game ends with a win or a loss, shows a summary, and then the player can start again without closing the program.

The game world is up to you, within the college's rules: no bullying, no sexual content, no graphic violence. Fights stay sober ("Slime perd 4 PV" / "Slime loses 4 HP", with no description of injuries).

## Choosing modules

The game combines three mandatory modules (Menu and game loop, Hero and Combat, for 5 points) and optional modules. Their functions are described in [modules.md](modules.md): those of Menu and game loop and of Hero are required as written, the others are suggestions.

| Format | Mandatory modules | Optional modules (minimum) | Total | Per member |
| --- | --- | --- | --- | --- |
| Solo | 5 | 3 | 8 | 8 |
| Team of 2 | 5 | 8 | 13 | 6 or 7 |
| Team of 3 | 5 | 15 | 20 | 6 or 7 |

| Module | Points | Requires | Concept | File |
| --- | --- | --- | --- | --- |
| Menu and game loop (mandatory) | 2 | — | sequential search | — |
| Hero (mandatory) | 1 | — | regular expression | — |
| Combat (mandatory) | 2 | — | dictionary (monster and boss) | — |
| World map | 5 (not recommended solo) | — | 2D array (numpy) | yes |
| Quests | 3 | Bestiary for combat quests | list of dictionaries | — |
| Shop | 2 | Inventory | list of tuples | — |
| Non-player characters (NPCs) | 2 | — | dictionary of lists of tuples | yes |
| Hall of fame | 2 | — | list of tuples, sorting | yes |
| Bestiary | 1 | — | list of dictionaries | — |
| Inventory | 1 | — | dictionary | — |
| Progression | 1 | Bestiary | — | — |
| Character classes | 1 | — | `match` | — |
| Random events | 1 | — | `match` | — |
| Custom module | set by the teacher | approval required | depends on the module | — |

Examples of optional modules when working solo:

- Bestiary (1) + Progression (1) + Character classes (1) = 3
- Bestiary (1) + NPCs (2) = 3
- Bestiary (1) + Inventory (1) + Random events (1) = 3

In a team, each module, mandatory or optional, is assigned to a single member in the `README.md`. The difference between members is at most 1 point, and the split must show in each person's commits.

Example for a team of 3 (20 points):

| Member | Mandatory modules | Optional modules | Points |
| --- | --- | --- | --- |
| A | Menu and game loop (2) | Quests (3) + Progression (1) + Character classes (1) | 7 |
| B | Hero (1) + Combat (2) | Bestiary (1) + Hall of fame (2) + Random events (1) | 7 |
| C | — | World map (5) + Inventory (1) | 6 |

You can go beyond the minimum, but only the modules listed in the `README.md` are graded, even if incomplete.

## Game data

The data is grouped in two dictionaries, created in `main.py` and passed to the functions that need them.

**`partie`** (the game) holds what changes during the game and is saved. Each section is a dictionary of `int`, `bool` or `str` (never a list). Its types `Heros` and `Partie` (`TypedDict`) are provided in `src/lib/types.py`: complete them with the keys and sections of your modules.

```py
partie = {
    "heros": {"nom": "Link", "pv": 20, "pvMax": 20, "attaque": 5, "defense": 1, "or": 0, ...},
    "stats": {"monstresVaincus": 0, "bossVaincu": False, ...},
    "inventaire": {...},   # only with the Inventory module
    "quete": {...},        # only with the Quests module
}
```

**`ressources`** (resources) holds the data read from files at the start of the game, never saved. Other fixed data (monsters, quests, shop items) are private lists inside their module.

```py
ressources = {
    "pnjs": {...},       # NPCs
    "carte": ...,        # World map (numpy array)
}
```

The provided file `sauvegarde.py` must not be modified:

- `sauvegarder(partie, "donnees/sauvegarde.txt")` writes each value on its own line, in the format `section.cle=valeur` (e.g. `heros.pv=12`);
- `charger("donnees/sauvegarde.txt")` returns the loaded game, or an empty game if the file does not exist: check it with `if partie:` before using it.

## Game requirements

- **End of game:** win (goal reached) or loss (HP at 0 or another condition of your choice). The game shows the result and a summary (hero stats and at least one other piece of data: monsters defeated, items gathered, quests completed, etc.), then asks whether to start again (`o`, `O`, `n` or `N` — French for yes/no): yes goes back to the main menu, no closes the game.
- **Validation:** no input, key, or missing or badly formatted file may cause an exception. Menus accept lowercase and uppercase, and an invalid choice shows a message and asks the question again.
- **Feedback:** every action gives clear feedback. A positive event (successful hit, item obtained, quest completed) is shown in blue, a negative event or an error (damage taken, invalid input, not enough gold) in red.

```py
# Constants declared globally (couleurs.py):
ANSI_RESET: str = "\u001B[0m"
ANSI_RED: str = "\u001B[31m"
ANSI_BLUE: str = "\u001B[34m"
```

- **[blessed](https://blessed.readthedocs.io) library:** the only external library allowed. Optional, but **mandatory with the World map**. Its colors (`TERM.red`, `TERM.blue`) can replace the ANSI constants, with the same logic, and the `Terminal` object can be declared globally in `couleurs.py`.

## Project structure

The root of `src/` contains only `main.py`, which starts the game. Each module is in its own file in `src/lib/`, imported with `from lib import combat` (or `import lib.combat`), and tested in `tests/<module>_test.py`. A module you did not choose has no file. Start the game from the project folder (`python src/main.py`), so that the `donnees/...` paths work.

```
tp2/
├── src/
│   ├── main.py            # only file at the root: starts the game (main menu, game loop, end of game)
│   └── lib/
│       ├── menu.py        # mandatory: indiceDans, demanderChoix, messages
│       ├── heros.py       # mandatory: validerNom, demanderNom, creerHeros, afficherHeros
│       ├── combat.py      # mandatory: combat and boss
│       ├── sauvegarde.py  # provided: sauvegarder, charger
│       ├── types.py       # provided, to complete: Heros, Partie
│       ├── couleurs.py    # ANSI constants (and blessed Terminal)
│       ├── bestiaire.py   # one file per chosen module
│       └── carte.py
├── tests/
│   ├── menu_test.py   # one test file per module
│   ├── heros_test.py
│   └── combat_test.py
├── donnees/           # carte.txt, pnj.txt, sauvegarde.txt, honneur.txt  (donnees = data)
├── pytest.ini         # provided
└── README.md          # name of each member and their modules (in a team, including mandatory modules)
```

## Teamwork

- **Shared files:** `main.py`, `types.py`, `couleurs.py` and the `README.md` are edited by the whole team. To avoid Git conflicts, edit them preferably in class, one person at a time: `git pull` before, then `commit` and `push` right after. If a conflict still happens, Claude's `git` skill can guide you through it.
- **Personal launch file:** to test your modules without getting in the others' way, especially early in the project, create your own launch file at the root of `src/`, for example `src/main_phil.py`. Remove it before handing in: only `main.py` may stay at the root of `src/`.

## AI help

Claude Code can help you without writing your code for you: hints, grade estimates, tests, docstrings and Git. The available tools are described in [ai-help.md](ai-help.md).

## Specifications

- Any instruction not seen in class (break, continue, more than 1 return in a function, etc.) is removed from the code before grading.
- No global variable used in a function, except the colors (and the blessed `Terminal` object).
- All functions are typed, documented with docstrings, used in the final result and tested with pytest (except those in `main.py`, the World map and the provided `sauvegarde.py`).
- The code follows the [department's programming standards](https://cours.techinfojoliette.ca/docs/normes/Programmation/Python) (see [standards.md](standards.md)) and uses the right instruction for each case (foreach, for or while; if or match; etc.).

## Submission and grading

- Submit on the following Git repository: https://classroom50.org/Cegep-Joliette-Phil/prog-1-2026/assignments/tp2/accept. No other method is accepted, and compressed files are refused. The repository contains only the TP2 files and follows the standards seen in class.
- In a team, one repository per team, and each member makes their own commits. Commits are used to evaluate each person's contribution: the individual grade can vary depending on what they show.
- If you are late, let the teacher know. Otherwise, projects are downloaded at the deadline.
- The grading grid is in [grading.md](grading.md), and the filled-in grid will be on Moodle. Each module, mandatory or listed, is graded separately, in proportion to its points.
