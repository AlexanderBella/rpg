# TP2 – Grading grid

*(English translation of [bareme.md](../bareme.md))*

| Category | Weight |
|---|---|
| How the modules work | 70% |
| Code quality | 30% |
| Penalties (French, lateness) | subtracted from the final grade |

Any instruction not seen in class is removed from the code before grading. How the program works is then evaluated on the remaining code.

In a team, each member is graded on the modules they are responsible for in the `README.md`. The project structure and the Git repository are shared by the team. Commits are used to evaluate each member's contribution: the individual grade can be adjusted based on what they show.

The provided file `sauvegarde.py` is not graded.

## How the modules work (70%)

Each module is graded by playing the game, reading its functions and running the tests. Only the mandatory modules and the modules listed in the `README.md` are graded. A listed but incomplete module is graded as is.

### Calculation

1. Each module gets a grade from 0 to 100%: the number of criteria met divided by the number of criteria for the module. A criterion met with a minor bug or a signature error is worth half.
2. The functionality grade is the average of the modules, weighted by their points:

```
Functionality = 70 × sum(module points × module grade) / sum(module points)
```

If the listed modules do not reach the minimum for the format, the missing points count as a module at 0%:

- in a team, a module assigned to a member but not done counts as 0% in that member's grade only;
- if the team listed fewer points than the minimum, the missing points are split equally between the members. For example, a team of 3 that lists 17 points instead of 20 adds 1 point at 0% to each member's grade.

Solo example (8 points): Menu and game loop (2) at 100%, Hero (1) at 100%, Combat (2) at 75%, Bestiary (1) at 100%, Progression (1) at 50%, Character classes (1) at 100%. The weighted sum is 2 + 1 + 1.5 + 1 + 0.5 + 1 = 7 out of 8, i.e. 87.5% of 70, so **61.25 / 70**.

### Criteria per module

The functions of the optional modules and of Combat are suggestions: a criterion is met if the required behavior is there, even with renamed, merged or split functions.

**Menu and game loop (2 points, mandatory)**

- a) The main menu allows a new game, loading a game and quitting the program (and the hall of fame, with that module).
- b) `demanderChoix` and `indiceDans` work: uppercase accepted, invalid choice asked again, search without `in` or `index`.
- c) The action menu shows only the actions of the chosen modules, and saving and loading work.
- d) The end of the game shows the result and a summary (hero stats and at least one other piece of data), then allows playing again (`o`, `O`, `n`, `N`) with a reset game.
- e) Positive messages are in blue and negative ones in red, and no input or missing file causes an exception.

**Hero (1 point, mandatory)**

- a) `validerNom` follows the regular expression and passes the assignment's tests.
- b) `demanderNom` asks for the name again with a clear error message on each refusal.
- c) `creerHeros` returns a hero with at least `nom`, `pv`, `pvMax`, `attaque`, `defense` and `or`.
- d) `afficherHeros` shows the hero's information, one per line.

**Combat (2 points, mandatory)**

- a) The fight is turn-based: the player attacks or flees, and the monster strikes back if it has HP left.
- b) `calculerDegats` respects the bounds (between 1 and the attack, minus the defense, minimum 1).
- c) Each turn shows who hits, the damage and the remaining HP, in blue for the hero and red for the monster.
- d) The fight is done on a copy: the original boss keeps all its HP.
- e) A win gives the gold and updates the stats. With the Inventory, equipment bonuses apply and potions can be used.

**Bestiary (1 point)**

- a) At least 5 monsters in a private list of dictionaries.
- b) `monstreParNom` and `monstreParIndice` return a copy, or `None` if the monster is missing (functions required even without Quests).
- c) `monstreAleatoire` and `monstreFavorise` follow the required randomness.
- d) The bestiary can be viewed from the action menu.

**World map (5 points)**

- a) `chargerCarte` reads the file into a 2D numpy array, with no exception if the file is missing.
- b) The map is redrawn with blessed on every move, with the hero as `@`.
- c) The hero moves with `w`, `a`, `s`, `d` or the arrow keys, without Enter, and walls block movement.
- d) Every other chosen module has a symbol on the map, and the cell triggers the right action.
- e) `explorer` handles `i`, `h`, `g` and `q` (back to menu), and a win or loss on the map ends the game.

**Quests (3 points)**

- a) At least 5 quests in a private list of dictionaries, given as a copy.
- b) `avancerQuete` advances only the right target, without going over the amount, and `estTerminee` is correct.
- c) A completed quest gives its reward only once, then a new quest (or the end of the story, with the variant).
- d) Combat or gathering quests work depending on the chosen modules.
- e) The quest's progress is shown.

**Shop (2 points)**

- a) At least 5 items in a private list of tuples.
- b) The shop shows the numbered items, their price and the hero's gold.
- c) `acheter` returns the right code (0, 1 or 2) and changes nothing if the purchase is refused.
- d) The shop menu works until the player leaves, with a clear message for each code.

**Non-player characters (2 points)**

- a) `chargerPnj` reads the file, ignores badly formatted lines and does not crash if the file is missing.
- b) The player chooses which NPC to talk to, with `demanderChoix`.
- c) `filtrerRepliques` keeps only the lines whose range contains the chosen value.
- d) The line is picked at random and shown in a box, with a clear message if there is no NPC or no line.

**Hall of fame (2 points)**

- a) `ajouterScore` adds a line at the end of the file, without erasing the old ones.
- b) `lireScores` returns the list of games, or an empty list if the file is missing.
- c) `trierScores` uses bubble sort or selection sort, without `sort`, `sorted` or `max`.
- d) The ranking is shown from the main menu, with 1st place highlighted.

**Inventory (1 point)**

- a) The inventory is created and shown, one slot per line.
- b) `utiliserPotion` gives back HP without going over `pvMax`, and refuses if there are no potions left.
- c) `bonusAttaque` and `bonusDefense` are correct and used by Combat.
- d) The inventory is reachable during the game, with the option to drink a potion.

**Progression (1 point)**

- a) `xpRequis` is correct.
- b) `gagnerXp` levels up several times if needed and returns the number of levels gained.
- c) `monterNiveau` increases the stats and restores HP to the maximum.

**Character classes (1 point)**

- a) At least 3 classes are shown, numbered with their stats.
- b) `appliquerClasse` uses a `match`, applies the stats and restores HP to the maximum.

**Random events (1 point)**

- a) At least 4 events, chosen in a `match`.
- b) `tirerEvenement` sometimes returns `0` and sometimes an event.
- c) `appliquerEvenement` applies the effect without going over `pvMax` or below 0.

**Custom module**

The criteria are set with the teacher when the module is approved.

## Code quality (30%)

Quality is evaluated on all the code (in a team, on each member's modules).

| Criterion | Weight | Levels |
|---|---|---|
| **Programming standards**, including choosing the right instruction (for or while, if or match, etc.) | 15% | 0 errors: 15% · 1 or 2 errors: 12% · 3 or 4 errors: 9% · 5 or 6 errors: 6% · 7 or 8 errors: 3% · 9 errors or more: 0% |
| **Docstrings** (Google format, in French, for every function) | 5% | All complete: 5% · Missing or incomplete: 3% · None: 0% |
| **Function tests** (all of them, except those in `main.py`, the World map and `sauvegarde.py`) | 5% | All functions tested: 5% · Incomplete tests: 3% · No tests: 0% |
| **Project structure and Git**<br/>a) only `main.py` at the root of `src/` (personal launch files removed), modules in `src/lib/`, tests in `tests/`<br/>b) `README.md` filled in | 5% | 2/2: 5% · 1/2: 3% · 0/2: 0% |

The same error repeated in several places counts only once.

**Incomplete project.** The quality grade can be capped at the proportion of points done, i.e. modules whose code was written, even if it does not work. For example, with 4 points done out of 8, code quality cannot exceed 50%, i.e. 15% out of 30%. This rule is not applied systematically: the teacher can apply it when a large part of the project was not done.

## Penalties

Penalties are subtracted from the final grade.

| Criterion | Penalty |
|---|---|
| **French** | 1% per percent of mistakes (see below), maximum 10% |
| **Lateness** | 10% per day late |

The mistake rate is the number of language mistakes divided by the number of words in displayed text, docstrings, comments and the `README.md`. The penalty, as a percentage of the grade, equals that rate rounded down.

Example: 5 mistakes in 200 words give a rate of 5 / 200 = 2.5%, rounded down to 2%, so a 2% penalty. A grade of 80% becomes 78%.
