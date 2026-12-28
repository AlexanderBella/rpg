# TP2 – Modules

*(English translation of [modules.md](../modules.md). Function names, dictionary keys and in-game text stay in French, because the code must use them.)*

The general rules are in the [assignment](assignment.md). The functions of Menu and game loop and of Hero are required as written. The others are **suggestions**: you can change them, as long as each function has a single responsibility and the module's behavior and data structure are respected.

- Each chosen module is reachable during the game, and all its functions are used.
- The tests and dictionary keys are examples to adapt, but all entries of the same list have the same keys.
- In a team, do not change a function called by a teammate without agreeing on it.
- For a module you did not choose, remove its calls and its `import`s.
- Avoid circular imports (two modules importing each other): the program would crash. Go through the game loop instead.

## Menu and game loop (2 points, mandatory)

`main.py` contains the main menu, the game loop and the end of the game (with the option to play again). `menu.py` contains the functions reused by every module. This part must work on its own, no matter which modules are added.

```
=== Nom de votre jeu ===            (Your game's name)
1. Nouvelle partie                  (New game)
2. Charger une partie               (Load a game)
3. Tableau d'honneur                (Hall of fame — only with the Hall of fame module)
4. Quitter                          (Quit)
-> Votre choix:                     (Your choice)
```

- `indiceDans`: sequential search. Returns the index of the first cell of the list containing the given value, or `-1` if it is not there, without `in`, `index` or any other search function. Tests: `['1', '2', '3']` and `'2'` give `1`; `['o', 'n']` and `'z'` give `-1`; `[]` and `'a'` give `-1`.
- `demanderChoix`: shows a question and asks it again as long as the answer is not a valid choice, uppercase and lowercase accepted. Validates with `indiceDans` (no `in`) and returns the choice in lowercase. Reused by every menu in the game. Tests: with `"Rejouer? (o/n)"` and `['o', 'n']`, typing `z` then `O` gives `'o'`; with `"Votre choix:"` and `['1', '2', '3']`, typing `4`, `abc`, nothing, then `2` gives `'2'`.
- `afficherSucces` and `afficherErreur`: show a message in blue (positive) or red (negative), then reset the normal color.

### Game loop

It can be written directly in `main.py`, or in a `jouerPartie` function in `main.py` (not in `menu.py`, which is imported by every module: that would be a circular import). `jouerPartie` receives `partie`, `ressources` (only if your modules need it, like NPCs or the Map) and the save file, and returns `"victoire"` (win), `"defaite"` (loss) or `"abandon"` (quit). The loop repeats the action menu, which shows only the actions of your modules:

```
=== Que voulez-vous faire? ===      (What do you want to do?)
1. Explorer                         (Explore — Bestiary, Events or Quests)
2. Explorer la carte                (Explore the map — World map)
3. Inventaire                       (Inventory)
4. Boutique                         (Shop)
5. Parler à un PNJ                  (Talk to an NPC)
6. Consulter le bestiaire           (View the bestiary)
7. Affronter le boss                (Fight the boss)
8. Voir le héros                    (View the hero)
9. Sauvegarder                      (Save)
10. Quitter la partie               (Quit the game)
```

- "Explorer" randomly picks, depending on your modules, a fight against a Bestiary monster, an event or a gathering zone.
- The loop passes results from one module to another: after a won fight, it gives the XP (Progression) and advances the quest (Quests). After each action, it checks whether the quest is complete (`terminerQuete`).
- "Explorer la carte" calls `explorer` (World map). When leaving the map, the player comes back to this menu: the team can therefore play and test the other modules even if the map is not finished.
- After quitting, what happens next is your choice: back to the main menu, game summary, or asking to play again.

`main.py` cannot be tested with pytest: importing it in a test starts the game. `jouerPartie` therefore has no test, but must follow this behavior: "Quitter la partie" returns `"abandon"`; HP at 0 after an action returns `"defaite"`; a win or loss on the map also ends the game.

## Hero (1 point, mandatory)

File `heros.py`.

- `validerNom`: returns true if the name matches the regular expression: 3 to 15 characters, starts with a letter, contains only unaccented letters, spaces or hyphens. Tests: `"Link"` and `"Jean-Guy"` give `True`; `"Li"`, `"R2D2"`, `"-Zelda"` and `""` give `False`.
- `demanderNom`: asks for the hero's name until `validerNom` accepts it, with a clear error message on each refusal.
- `creerHeros`: receives a name and returns a new hero with your game's starting values. It contains at least `nom` (name), `pv` (HP), `pvMax` (max HP), plus `attaque` (attack), `defense` and `or` (gold), used by Combat. Each optional module adds its own keys (`xp`, `niveau`, `ligne`, etc.). Test: with `"Link"`, gives for example `{'nom': 'Link', 'pv': 20, 'pvMax': 20, 'attaque': 5, 'defense': 1, 'or': 0}` (plus your modules' keys).
- `afficherHeros`: shows the hero's information, one per line. Test: with `{'nom': 'Link', 'pv': 12, 'pvMax': 20, 'attaque': 5, 'defense': 1, 'or': 0}`, shows the name, `PV: 12/20`, the attack, the defense and the gold.

## Combat (2 points, mandatory)

Turn-based fight: the player attacks or flees, then the monster strikes back if it still has HP. With the Inventory, the player can also drink a potion (as an action each turn, or automatically below an HP threshold, your choice), and equipment bonuses are added to the hero's attack and defense.

A monster is a dictionary, for example `{'nom': 'Slime', 'pv': 8, 'attaque': 3, 'defense': 0, 'xp': 5, 'or': 2}`. The boss is a private constant of this module (e.g. `_BOSS`): defeating it is the win condition in the example, and it is the only monster in the game without the Bestiary. Since a fight changes the monster's HP, it is always done on a **copy**.

- `copierMonstre`: returns a copy of the given monster, without the `copy` method (not seen in class). The Bestiary reuses it. Test: changing the copy's HP does not change the original monster.
- `monstreBoss`: returns a copy of the boss, using `copierMonstre`. Test: after a fight against the boss, a new call returns a boss with full HP.
- `calculerDegats`: receives an attack and a defense. Draws a random number between 1 and the attack, subtracts the defense and returns the result, minimum 1. Tests: with `5` and `2`, over several calls, you get `1`, `2` and `3`, never more; with `2` and `5`, always `1`.
- `afficherCombat`: shows the name and HP of the hero and the monster. Test: `Link 12/20 PV   vs   Slime 8 PV`
- `combattre`: receives the hero and the monster (and the inventory, with that module). Plays turns until the end and returns true if the hero wins. Each turn shows who hits, the damage and the remaining HP (blue for the hero, red for the monster). Tests: a very strong hero wins; a hero with 1 HP against the boss loses; fleeing returns `False` without crashing.
- `lancerCombat`: receives `partie` and the monster, and calls `combattre` with the hero (and the inventory, with that module). On a win, gives the monster's gold to the hero and updates the stats (`monstresVaincus`, `bossVaincu`). Returns true if the hero wins, so the game loop or the Map can give the other rewards (XP, quest). Tests: after a win against the Slime, the hero's gold goes up by 2 and `monstresVaincus` by 1; after fleeing, nothing changes.

```
Link frappe Slime : 3 dégâts. Il reste 5 PV à Slime.
Slime riposte : 1 dégâts. Il reste 11/20 PV à Link.
```
*(Link hits Slime: 3 damage. Slime has 5 HP left. / Slime strikes back: 1 damage. Link has 11/20 HP left.)*

## Bestiary (1 point)

The monsters the hero can meet while exploring, in a private list of dictionaries in `bestiaire.py` (e.g. `_BESTIAIRE`). At least 5 monsters, in the same shape as in Combat:

```
[
    {'nom': 'Slime', 'pv': 8, 'attaque': 3, 'defense': 0, 'xp': 5, 'or': 2},
    {'nom': 'Gobelin', 'pv': 12, 'attaque': 4, 'defense': 1, 'xp': 8, 'or': 5},
    ...
]
```

Other modules get a monster only through these functions, always as a copy (with `copierMonstre`). Write and test all these functions, even without Quests: `monstreParNom` and `monstreFavorise` can then stay unused in the game.

- `monstreParNom`: returns a copy of the monster with that name, or `None` if it is missing (check with `if monstre:`). Tests: `'Slime'` gives `{'nom': 'Slime', 'pv': 8, ...}`; `'Licorne'` (missing) gives `None`; after a fight against the returned monster, the bestiary's Slime has not lost any HP.
- `monstreParIndice`: returns a copy of the monster at that index, or `None` if the index is outside the list. Tests: `0` gives the 1st monster; `99` gives `None`.
- `monstreAleatoire`: returns a copy of a randomly chosen monster.
- `monstreFavorise`: receives the name of a monster to favor (e.g. the target of a combat quest). Has a 50% chance of returning that monster, otherwise a random monster. Tests: over 100 calls with `'Slime'`, the Slime comes out about half the time or more; with a missing name, always gives a random monster.
- `afficherBestiaire`: shows each monster with its details (HP, attack, defense, XP, gold). Reachable from the action menu.

## World map (5 points)

**Not recommended solo:** it is the longest module, and it makes the most sense with several other modules to place on the map.

- The map is a 2D numpy array of characters **read from a text file** (one line of the file per map row), loaded at the start of the game into `ressources["carte"]`.
- **This module must use blessed:** the map is redrawn on every move, and the player moves with `w`, `a`, `s`, `d` or the arrow keys, without pressing Enter.
- The hero is shown as `@`, walls as `#`. The `@` in the file gives the hero's starting position (keys `ligne` (row) and `colonne` (column)), then it is replaced by a `.` in the map.
- Every other chosen module has at least one symbol on the map, and each symbol's action is chosen in an `if` or a `match`. Cells trigger with no limit (e.g. a fight every time you step on a `C`), except the boss, defeated only once.

Example `carte.txt` (`@` start, `C` fight with the Bestiary, `D` boss, `$` shop, `P` NPC, `*` and `%` gathering zones):

```
######################
#@.....#.......*....##
#..C...#...%%..C.....#
#......#.............#
#..P......$....####..#
#......#.......#..D..#
#**....#..C....#.....#
#......#.......##.####
#.C........P.........#
######################
```

- `chargerCarte`: reads the given file and returns the map. Missing file: clear message, no exception. Test: with the example, the map has 10 rows and 22 columns, and cell `[2][3]` contains `'C'`.
- `afficherCarte`: shows the map with the `@` at the hero's position, without modifying the map.
- `lireTouche`: waits for a key without Enter and returns `w`, `a`, `s` or `d` for the arrow keys, otherwise the key in lowercase.
- `deplacer`: receives the map, the hero and a direction. Changes the position and returns true if the move is possible. Tests: towards a wall, returns `False` and the position does not change; with `x`, returns `False`.
- `activerCase`: receives the map, `partie` and `ressources`. Triggers the action of the symbol under the hero and, like the game loop, passes results to the other modules (XP, quest). Tests: on `C`, a fight starts; on `.`, nothing happens (or an event, with that module).
- `explorer`: receives `partie`, `ressources` and the save file. Shows the map, the hero's state and the quest, then reads a key (move, `i` inventory, `h` hero, `g` save, `q` back to menu). Returns `"victoire"` or `"defaite"` if the game ends on the map, or `"retour"` (back) if the player goes back to the action menu. Tests: `q` returns `"retour"` and the hero's position is kept; defeating the boss returns `"victoire"`.

## Quests (3 points)

A random quest is given at the start of the game, then a new one after each completed quest, which gives a reward. Two types of quests, depending on your modules:

- **Combat** (requires the Bestiary): defeat a number of monsters of one species. After each won fight, the game loop calls `avancerQuete` and shows the progress. It also passes the target to `monstreFavorise` (Bestiary), so it appears more often.
- **Gathering** (récolte): get items in gathering zones (map cells, or the result of "Explorer" without a map), each with a percentage chance. The progress is shown with the map or after searching.

Quests are a private list of dictionaries in `quetes.py` (e.g. `_QUETES`), with at least 5 quests, for example `{'titre': 'Gelée envahissante', 'type': 'combat', 'cible': 'Slime', 'quantite': 3, 'progression': 0, 'recompense': 15}` (titre = title, cible = target, quantite = amount, recompense = reward).

- `queteAleatoire`: returns a **copy** of a randomly chosen quest.
- `afficherQuete`: shows the title and the progress. Test: `Gelée envahissante (Slime) : 1/3`
- `avancerQuete`: receives the quest and the last action (name of the defeated monster or the gathered item). If the action matches the target and the amount is not reached, increases the progress. Tests: with `'Slime'`, goes from `1` to `2`; at `3/3`, stays at `3`; with `'Gobelin'`, nothing changes.
- `estTerminee`: returns true if the progress reaches the amount. Tests: `3/3` gives `True`, `2/3` gives `False`.
- `terminerQuete`: receives `partie`. If the current quest is complete, adds the reward to the hero, increases `quetesTerminees` by 1 and gives a new quest. Called by the game loop and the Map after each action. Tests: at `3/3`, gold goes up by 15 and a new quest is given; at `2/3`, nothing changes.
- `recolteReussie`: receives the zone's percentage chance and returns true if the item is obtained. Tests: with `100`, always `True`; with `0`, always `False`.
- `explorerZone`: receives `partie` and the zone's chance. If the current quest is a gathering quest, searches the zone with `recolteReussie` and, if the item is obtained, advances the quest with `avancerQuete`. Otherwise, shows that there is nothing useful.

**Optional variant: quests in order.** Quests can be given in list order to tell a story. Each quest then has a `histoire` (story) key, a short text shown when the player receives it. `queteAleatoire` is replaced by:

- `queteSuivante`: receives the number of completed quests (`partie['stats']['quetesTerminees']`, which also works after loading) and returns a copy of the next quest. Tests: with `0`, gives the 1st quest; with `2`, the 3rd.

When all the story's quests are completed, you choose: win, or a message saying there are no more quests and the game continues. In that case, `terminerQuete` no longer gives a reward or a new quest.

**Option: locked boss.** The boss is reachable only after a number of completed quests of your choice (e.g. 3), checked in the game loop or the Map. If the player tries too early, a red message says how many quests are left.

## Shop (2 points)

Requires the Inventory. The player buys equipment and potions with their gold. A piece of equipment replaces the one in its slot. A potion (slot `potions`) adds 1 to the number of potions: it replaces nothing, and code `2` of `acheter` does not apply.

Items are a private list of tuples in `boutique.py` (e.g. `_ARTICLES`), in the format `(nom, emplacement, valeur, prix)` (name, slot, value, price), for example `('Casque de cuir', 'tete', 1, 8)` (leather helmet, head). At least 5 items.

- `afficherBoutique`: receives the hero and shows the numbered items, their price and the hero's gold.
- `acheter`: receives the hero, the inventory and an item. Returns `0` if the purchase is done, `1` if there is not enough gold, `2` if the current equipment is just as good. Tests: not enough gold gives `1` and nothing changes; a helmet of 3 with a helmet of 1 gives `0`; the opposite gives `2`.
- `visiterBoutique`: receives `partie`. Shop menu until the player leaves, with a clear message for each code of `acheter`.

## Non-player characters (2 points)

The player chooses which NPC to talk to. Each line of dialogue is tied to a range of values (e.g. from level 1 to level 2), based on a value of your choice: hero level (with Progression), completed quests, monsters defeated, gold, etc.

Dialogue lines are **read from a text file** in the format `Nom|minimum|maximum|réplique` (Name|min|max|line), one per line, bounds included. NPCs are a dictionary: name → list of tuples `(minimum, maximum, réplique)`.

```
Aubergiste|1|2|Bienvenue, voyageur! Une soupe chaude?
Aubergiste|1|99|On raconte qu'un dragon dort à l'est.
Aubergiste|3|99|Ah! Le héros dont tout le monde parle!
Ermite|1|99|La fleur de lune préfère les jardins.
```
*(Innkeeper: "Welcome, traveler! A hot soup?" / "They say a dragon sleeps to the east." / "Ah! The hero everyone talks about!" — Hermit: "The moon flower prefers gardens.")*

- `chargerPnj`: reads the file and returns the NPCs, with lines from the same name in the same list. Badly formatted lines are ignored: wrong number of fields, non-integer bounds, or minimum greater than maximum. Missing file: clear message, empty dictionary. Tests: with the example, gives `{'Aubergiste': [3 tuples], 'Ermite': [1 tuple]}`; the line `Ermite|deux|5|Bonjour` is ignored.
- `afficherPnj`: shows the NPC names, numbered.
- `choisirPnj`: receives the NPCs, shows them and makes the player choose with `demanderChoix`. Returns the chosen name.
- `filtrerRepliques`: receives an NPC's lines and a value, and returns those whose range contains the value. Tests: for the Innkeeper, `1` gives the first 2 lines; `3` gives the last 2; `0` gives `[]`.
- `repliqueAleatoire`: returns a randomly chosen line from a list.
- `afficherDialogue`: shows the name and the line inside a box.
- `parler`: receives `partie` and the NPCs. The player chooses an NPC, who says a random line among those matching the chosen value. No NPC: clear message. No line for that value: the NPC says they have nothing to tell.

## Hall of fame (2 points)

At the end of each won or lost game (not quit), the result is added to the file `donnees/honneur.txt` in the format `nom;score;resultat`. How the score is calculated is your choice (e.g. gold, monsters defeated, level), explained in the docstring of the function that calculates it. The ranking, from best to worst score, is shown from the main menu. Read games are a list of tuples `(nom, score, resultat)`.

- `ajouterScore`: adds a line at the end of the file, without erasing the old ones.
- `lireScores`: returns the list of games. Missing file: empty list, no exception.
- `trierScores`: sorts the list in decreasing score order, with **bubble sort or selection sort**, without `sort`, `sorted` or `max`. Tests: `[('A', 10, ...), ('B', 30, ...), ('C', 20, ...)]` becomes `B, C, A`; an empty list or a list with one game stays unchanged.
- `afficherScores`: shows the numbered ranking, with 1st place highlighted. No game: clear message.

## Inventory (1 point)

A dictionary with one slot per key, for example `{'tete': 2, 'torse': 0, 'arme': 3, 'potions': 2}` (head, torso, weapon, potions). Each equipment slot holds its bonus (0 = nothing equipped), and `potions` holds the number of potions.

- `creerInventaire`: returns the starting inventory.
- `afficherInventaire`: shows each slot and its bonus.
- `utiliserPotion`: gives back 10 HP without going over `pvMax` and returns true, or returns false if there are no potions left. Test: hero at `15/20` with one potion gives `20/20`.
- `bonusAttaque` and `bonusDefense`: return the total equipment bonus, used by Combat. The `arme` (weapon) adds to attack, and the other equipment slots (except `potions`) add to defense. Test: with `{'tete': 2, 'torse': 1, 'arme': 3, 'potions': 0}`, give `3` and `3`.
- `ouvrirInventaire`: receives `partie`, shows the inventory and offers to drink a potion.

## Progression (1 point)

Requires the Bestiary. The hero gains experience by defeating monsters and levels up. Keys added to the hero: `xp`, `niveau` (level).

- `xpRequis`: returns the XP needed to reach the next level (e.g. `niveau * 20`). Test: with `3`, gives `60`.
- `gagnerXp`: receives the hero and the defeated monster's XP. Adds the XP, levels up as many times as needed and returns the number of levels gained. Tests: `0` XP gives `0`; enough XP for 2 levels gives `2`.
- `monterNiveau`: increases the hero's stats and restores their HP to the maximum.

## Character classes (1 point)

At creation, the player chooses a class, in a `match`, which changes their starting stats. Key added to the hero: `classe`.

- `afficherClasses`: shows at least 3 numbered classes with their stats.
- `appliquerClasse`: receives the hero and the chosen number, applies the class's stats and restores HP to the maximum. Test: with the mage, the hero has `pvMax` at 16.

## Random events (1 point)

An event can happen while exploring (a healing spring, a tree root, a forgotten purse). At least 4 events, chosen in a `match`.

- `tirerEvenement`: returns an event number, or `0` if nothing happens (e.g. 10% chance). Test: over 100 calls, you get both `0`s and events.
- `appliquerEvenement`: receives the hero and the number, and applies the effect without going over `pvMax` or below 0. Test: hero at `18/20` and `+5 HP` gives `20/20`.

## Custom module

Have an idea (crafting, companion, fishing, day-night cycle)? Propose it in writing as early as possible, with the list of its functions. The teacher sets its value in points.
