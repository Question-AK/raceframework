# Race Framework

Release **1.6.0** for Vintage Story **1.22.6**. Orc pass 2: the Orc no longer drains hunger faster and keeps its big stomach. The Halfling and the Gnome, as eighth and ninth playable races, and the Frog still need Racial Equality Expanded. See CHANGELOG.md for earlier releases. Live multiplayer testing is still limited; expect bugs and balance changes.

**Summary:** Racial strengths, drawbacks and class choices for humans, dwarves, elves, orcs, goblins and half-giants, plus frogs, halflings and gnomes with Racial Equality Expanded.

### Development and AI use

**I've been a developer for about five years, and for the last two years I've worked closely with advanced AI models.** C# is a language I have much less experience with, so I use LLM coding tools to supplement my knowledge of the language and Vintage Story's modding API.

That includes generating and explaining code and data, researching implementation options, investigating errors and helping with documentation. AI has a substantial role in this project's development. I choose what goes into the mod, playtest as development progresses, and handle release decisions and maintenance. That does not mean every situation has been tested. The source is available for anyone who wants to inspect it, contribute or make their own version.

### What it does

Race Framework makes race a meaningful part of your character. Humans, dwarves, elves, orcs, goblins, half-giants, frogs, halflings and gnomes have different strengths and limitations, affecting gathering, movement, combat and food capacity.

Your race and class remain separate choices, with available classes configured for each race. Character models and customization are supplied by **Racial Equality**, **Racial Equality Expanded** (Frogs, Halflings and Gnomes) and **Player Model Library**. Race Framework provides the traits and class setup around those projects.

### Companion mods

This release pairs with **RF Mechanics 1.10** and **Diet Setup 1.6**.

- **RF Mechanics** adds the active abilities and ongoing mechanics: elven climbing, dwarven Ore-Song and Stonebrace, orc protein bands, Rend and Hunt, goblin scavenging with spit, Frog wading, jumps and Bog stance, halfling appetite and gnome tricks.
- **Diet Setup** provides configurable food preferences and nutrition profiles, with optional bindings to these races.

Both companions are separate downloads. Install the parts you want to use.

### Installation

Install Racial Equality, Player Model Library and the dependencies required by their chosen versions, then add Race Framework. For Frogs, Halflings and Gnomes, also install Racial Equality Expanded 0.1.6. Multiplayer servers and clients should use matching mod versions.

If you also install Diet Setup, follow its instructions to enable the example race bindings. Installing both mods does not automatically activate race diets.

### Existing worlds — untested

I have not tested adding this mod to an existing world. No new-world requirement is currently known, but compatibility is not guaranteed.

**Installing on an existing save is at your own risk. I am not responsible for problems, lost progress or save damage resulting from doing so.** Make a full backup and test on a separate copy first. Keep the original backup: removing the mod does not necessarily undo saved changes.

Existing characters may need race/class reselection. Removing Race Framework can leave characters assigned to classes that are no longer available.

### No dwarf subraces

Race Framework 1.1.0 removes the dwarf subraces; no race has subraces. Dwarves now choose the six vanilla classes: commoner, hunter, malefactor, clockmaker, blackguard and tailor. Race Framework defines no dwarf subrace classes or marker traits.

Existing worlds with Mountain or Hill Dwarf characters need RF Mechanics 1.2.0, which resets the retired class to `commoner` at login. Without it, Player Model Library's trait application raises an `ArgumentException` for the missing class when those characters load.

### Elves

- **Sylvan Grace:** the positive trait. Elves forage and harvest wild crops well, walk a little faster, fall softly, climb tree trunks, pass through branchy leaves, and need less food. With Combat Overhaul they also load and draw a bow faster, hold a steadier aim and shoot more accurately, and they cast a fishing line well.
- **Slight Frame:** the negative trait. Elves mine slowly, carry less food, feel the cold and slow down in armour. With the crossbow mod they reload a crossbow more slowly.

### Frogs

Frogs need **Racial Equality Expanded 0.1.6**, which supplies the Frog (`amphitari`) model. It is a soft dependency: Race Framework's Frog patches apply only when Racial Equality Expanded is installed (`dependsOn`), so without it there are no Frogs and nothing else changes.

- **Wetskin:** swim speed +40%, jump height +90% (an ordinary jump reaches about 2.5 blocks), fall damage -50% and a higher safe fall height, drowning damage -70%, and Dwarf-style darkvision. With Hydrate or Diedrate, thirst rises 1.5× as fast on land; RF Mechanics lets a Frog refill it in water.
- **Coldblood:** walk speed -10%, max health -2.25, warmth -6 °C, frost damage +80% and slower dark adaptation. Hunger rate +20%, on the same racial hunger stat as the other races, so Diet Setup sees it. Stomach size -25% (1125 against a Human's 1500): a full stomach lasts about 0.34 days, close to a Goblin's.
- **Size:** model size 0.54, step height 0.6. Its collision box is 1.25 blocks tall and eye height 1.05 at every body size, with a lower eye when crouched, so the camera never ends up inside a block. A standing Frog does not fit through a 1-block gap; crouching gets it through.
- **Classes:** commoner, hunter, malefactor, clockmaker, blackguard and tailor.

### Halflings

Halflings need **Racial Equality Expanded 0.1.6**, which supplies the Halfling (`hobbit`) model. It is a soft dependency: Race Framework's Halfling patches apply only when Racial Equality Expanded is installed (`dependsOn`), so without it there are no Halflings and nothing else changes.

- **Hearth-Fed:** the positive trait. Its effects (halfling appetite) come from **RF Mechanics 1.10**, so they need it installed.
- **Light Head:** the negative trait. Hunger comes sooner and max health is lower.
- **Size:** a small body, model size 0.70.
- **Classes:** commoner, hunter, malefactor, clockmaker, blackguard and tailor.

### Gnomes

Gnomes need **Racial Equality Expanded 0.1.6**, which supplies the Gnome model. It is a soft dependency: Race Framework's Gnome patches apply only when Racial Equality Expanded is installed (`dependsOn`), so without it there are no Gnomes and nothing else changes.

- **Small Folk:** the positive trait. Its effects (gnome tricks) come from **RF Mechanics 1.10**, so they need it installed.
- **Soft Hands:** the negative trait. Gnomes have less health, mine slowly and, with Rustbound Magic installed, deal less spell damage.
- **Size:** a small body, model size 0.65. The character creator's size slider runs on a Gnome-specific range (0.385 to 1.0), so it covers small-body sizes, and the collision box follows the size you choose, but its width never goes below 0.40 blocks so the camera does not clip into terrain at small sizes.
- **Classes:** commoner, hunter, malefactor, clockmaker, blackguard and tailor.

### Planned races

I plan to keep developing the existing races and expand the roster with **Giants, Merpeople, Bugs and Dragon-kin**.

These are working names for future additions. They are not included in the current roster, and there is no fixed release order or timetable. Each should bring its own way of living in the world, with distinct capabilities, limitations and food preferences.

### Source, permissions and credits

Original work is MIT-licensed. You are welcome to fork it, tweak the balance and redistribute your changes without asking. Keep the included copyright and license notices. Third-party material remains under its applicable terms.

Thanks to **Tomoyuki** for Racial Equality and Racial Equality Expanded, and **Caliber** for work on Player Model Library. These projects supply the models and model system used here.

[Source code](https://github.com/Question-AK/raceframework) · [Report a problem](https://github.com/Question-AK/raceframework/issues)


## Build and contribute

Use `Build.ps1` to build/package locally without installing. See [RELEASING.md](RELEASING.md) for development branches, clean candidate builds, testing and the explicit publication gate. Original work is MIT; retain the [third-party notices](THIRD_PARTY_NOTICES.md).
