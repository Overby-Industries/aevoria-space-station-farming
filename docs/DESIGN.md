# Design

## The idea

A hydroponics bay on an Aevoric hab ring has to feed the crew inside hard limits: a power budget for the
lights, a water tank that is recycled but never quite closed, a nutrient stock, and a clock that does not stop.
The player plants, tends and harvests; the loop is zero-waste (a harvest returns some nutrient concentrate to
the stock, and the dehumidifier returns most of the water the plants transpire).

This is the real-time cousin of the Greenhouse Bay in Aevoria Simulator, where banked water turns into food at
the press of a button. Here the food takes weeks of game time, and how well you run the bay decides how much
there is and how good it is.

## What exists

**The simulation** (`core/`, plain C++17, tested without Godot):

- **Crops** (`species.hpp`): 29, sorted for the pickers into five groups (leafy greens, roots and tubers, fruit and vegetables, grains and
  seeds, beans, peas and lentils). The first four are the original crops (butterhead lettuce, Cherry Belle radish, dwarf tomato, dwarf potato);
  the other 25 follow them in the table, so no id changes: lentil, quinoa, chickpea, soybean, wheat, rice, maize, barley, oats, bean, pea,
  peanut, sweet potato, sunflower, carrot, beet, onion, cabbage, broccoli, pepper, cucumber, zucchini, spinach, kale and strawberry. Their
  food energy, growing time, yield and light come from published figures (USDA FoodData Central, FAOSTAT, growing guides, NASA's dwarf-crop
  trials; the sources and the scaling to a 0.09 m2 slot are in the comment at the top of the file). Each has
  days to mature, preferred light (PPFD, umol/m2/s), a light ceiling, a temperature trapezoid, water use,
  nutrient use, yield and, for the bushes, the grains and the legumes, when flowering and fruiting begin.
- **A plant** (`plant.hpp`) gets four growth factors between 0 and 1 each hour: light, temperature, water,
  nutrients. They multiply, and progress only advances in lit hours. Under ideal conditions on a 16-hour
  photoperiod a plant reaches Ready in exactly `days_to_mature` days; a test pins that down for every crop.
  Shortage of water or nutrients, or the wrong temperature, costs health (a plant with no water dies in about
  three days); good conditions let it recover. Stages: Seed, Sprout, Growing, Flowering, Fruiting, Ready,
  Overripe, Dead. A Ready crop keeps full value for a few days, loses value as it goes Overripe, and spoils
  after three times that window.
- **A bay** (`bay.hpp`) holds beds, a light schedule, LEDs with a power budget (over-demand dims every bed),
  an optional sun with a dust optical depth and a shade, a day/night temperature swing, a water tank
  (recycled at 90%), a nutrient stock, optional automatic irrigation, and an event list the game turns into
  signals. It advances in steps of at most an hour, deterministically for a given seed.
- Yield is `yield_kg x health x (0.5 + 0.5 x quality) x freshness`, where quality is the plant's average growth
  factor over its life.

**The game slice** (`godot/scenes/greenhouse.tscn`): four beds of eight slots on two benches, a grow light over
each (hung 1.55 m above the bench, clear of every crop, and faded to a ghost when it would hide a slot), a water tank, a
window onto Earth, and a crew astronaut on the walkway looking over the beds. The room is brushed steel, graphite and
aluminium with amber trim and warm-white light; blue is a small accent. Over every slot floats a **button** that says what its
plant needs next (`+` to sow, the growth percentage, Water, Feed, Harvest or Clear) and does it when pressed
(`scripts/slot_buttons.gd`; what a button says is one function of the plant and its bed, `SlotButtons.state_of`, which the tests and the
voice read too). Select a slot, pick what to sow (a kind of crop, then a crop: `scripts/crop_picker.gd`), sow it or the bed, water, feed, harvest, clear. HUD: day and clock, temperature, power, water,
nutrient stock, harvest totals, LED brightness, automatic irrigation, time controls from pause to 64x, Ask crew and How to play.

**The crew voice** (`scripts/crew_voice.gd`) turns the same states into words: what to do next (in this order: a harvest waiting, a dead
plant, a dry bed, a hungry bed, the water and nutrient stores, the power budget, news, empty slots, a round of the plants), a
description of whatever is selected, and an answer to Ask crew. It is spoken by the operating system's text-to-speech and
captioned, and the astronaut looks at what it is talking about. The player can pick a male or a female voice (the gender is read from a voice's name, and only the
genders the PC has a voice for are offered). **The training** (`scenes/training.tscn`, `scripts/training.gd`) hosts the
real game with a coach panel and plays it through in six lessons (sow, grow, dry, harvest, select, ask), using the same helpers
(`scripts/training_driver.gd`) as the test that drives the real scene through those steps (`tests/crew_ui_test.gd`).

## The colony: food, hunger, three endings, a score

The bay feeds a colony (`core/colony.hpp`, started with `start_colony(difficulty)`; without one the bay is a sandbox). Food is counted in kcal: each crop has
its energy per kilo in `species.hpp` (lettuce 150, radish 160, tomato 180, potato 770), a harvest adds `kg x kcal_per_kg` to the colony's store, and the
crew eats its day's need a little every hour. With the store empty the crew goes hungry, and a hungry spell ends the moment it eats in full again; hungry
for the whole grace period and the colony fails; kept fed for the goal period and it succeeds.

| | Easy | Intermediate | Difficult |
|---|---|---|---|
| Crew | 4 | 8 | 12 |
| Food asked of the bay | 24 kcal a day | 50 | 66 |
| Food in store at the start | 100 days | 60 | 95 |
| Hungry days before it fails | 14 | 10 | 7 |
| Days to keep them fed | 120 | 200 | 300 |
| If it fails | all evacuated home: failed | half taken home, half lost: failed | nowhere to go: extinct |
| Score multiplier | x1 | x1.5 | x2 |

**Every number here is a design value.** One bay of 32 plants grows only 30 to 80 kcal a day (a person eats 2,500), so the colony asks the bay for a
fresh-food share scaled to what it can grow, and the rest of the diet is imagined to come from elsewhere. `tests/test_colony.cpp` plays simple strategies
against each mode and pins down who wins. On the station: doing nothing fails every mode (on days 114, 70 and 102); on Easy any farming with the first four crops wins; on
Intermediate all lettuce fails and two beds of lettuce with two of potato win; on Difficult potatoes are essential (the first harvest is on day 105) and
so is lettuce to carry the colony until then (one bed of lettuce and three of potato win). However large a reserve a game asks for, it is cut so that the
food runs out `kMinFailureMarginDays` before the goal: a colony that grows nothing always fails. The 25 crops added after the first four give the colony more to choose from, but not an easier hard level: a station that grows only wheat, or only lentils, feeds the Easy colony (rice comes too late), only beet, or lettuce with kale, feeds the Intermediate one, no new crop wins Difficult alone or beside a bed of lettuce or of potato, and the colony counts calories only, so a varied diet is no help in surviving; what it does is score (the diet, below). `tests/test_colony.cpp` pins all of it. A game whose bay grows less scales the colony with `demand_scale` and `reserve_scale` (the Mars dome does: see [mars-farming](https://github.com/Overby-Industries/mars-farming)).

**The score** (`Colony::score()`, shown live and ranked on the leaderboard): 3 points for each day the colony has lasted, 0.5 for each kcal grown, 150 for each
different crop harvested (up to 8), 10 for each day of food in store (up to 60), 1,000 for making it, less 40 for each plant lost and 25 for each hungry day,
plus the diet below, times the mode's multiplier, never below zero. The strategies above score about 3,500 for a win on Easy, 7,000 on Intermediate and 17,000 to
19,000 on Difficult, before the diet.

**The diet** (`kDietBalanceBonus`, `kDietProteinBonus`, `kGroupShare` and `kProtein*` in `core/colony.hpp`): survival counts calories only, but the score also
rewards what the farm grew, in two bonuses that are shares of the food points, so they grow with the harvest and with the difficulty multiplier: up to 30% for a
balanced menu and up to 10% for enough protein, so a complete diet makes the food worth 40% more. *Balance*: each of the five food groups (greens, roots, fruit,
grains, legumes) is asked for a share of the energy grown (5%, 10%, 5%, 20% and 10%; the other half is free), earns up to that share, and the bonus is scaled by
the average of the five. *Protein*: grams of protein per 1,000 kcal of everything grown, nothing at 15 g or less and in full at 30 g (about 12% of the energy).
Only crops of at least 600 kcal a kilo count towards it (the potato, the sweet potato and every grain, pulse and seed), because lettuce holds a lot of protein for its
calories but nobody can live on its calories; the energy of every crop still counts in what the protein is divided by. Each crop carries its protein
(`protein_g_per_kg`) from the same USDA entry as its energy. Both bonuses are worked out on what the farm grew, not on what the crew ate, and neither decides
whether the colony lives. On screen: the ending lists them and says what would have scored more, hovering over the score in the bar shows the menu so far, and
the crew remarks on a lopsided menu (once the farm has grown ten days of the crew's food, and at most every five minutes). `tests/test_colony.cpp` pins how they
work. A run scores more now than it would have before the diet existed, so older entries on the leaderboard are not comparable.

**The leaderboard** (`scripts/leaderboard.gd`): the ten best runs for each mode, in `user://leaderboard.json` on this PC only; nothing is sent anywhere. An
online board would need a server to send scores to, and `submit()` and `entries()` are all the game calls.

## The settlement: more greenhouses

The colony's food buys it room, and the rules are in `core/colony.hpp` (all design values, pinned by `tests/test_colony.cpp`):

| | |
|---|---|
| Housing | each greenhouse houses `ceil(crew x 1.5)` people: 6, 12 or 18 |
| Expansion offered | the store holds 30 days of food, the farm has grown at least 10 days of the crew's food, nobody is hungry, and a site is free (four) |
| What building costs | 10 days of the crew's food. The new greenhouse is a bay linked to the first (`Bay::link_colony`): what it harvests and the plants it loses count for the same colony, and the colony's clock is the first bay's alone |
| Arrivals | every 6 days of plenty: the store holds 40 days or more, the colony is at least 20 days old, and what the farm grew over the last 105 days (a growing season) is 1.5 times what the crew needed over them, and would still be counting the newcomers' appetite. As many as the housing allows, in batches of 2, 3 or 4 |
| Score | 20 points a colonist who has arrived, 400 a greenhouse built |

Why it is built like this. The first version let people arrive whenever the store was large, and the colony died of it: the reserve it starts with counts
as plenty, so the crew grew until the food ran out. Counting only what the farm itself has grown, over a whole growing season, and only for as many people as
that harvest would still have fed, keeps the calibrated strategies winning as they did: with nothing built they see few or no newcomers, and the same
strategies with a greenhouse built as soon as the colony may have one win too, only bigger (`play_grown()` in the tests). Building is also how a colony wins what
one greenhouse cannot: lettuce alone fails Intermediate and Difficult in one greenhouse and wins them in four.

**The settlement** is `scripts/settlement.gd`: a node under the window root that keeps every greenhouse's bay (so they go on growing while the player looks at the
overview or is in another greenhouse), one clock for all of them, and `build(site)`. The first time the player opens the overview, the farm scene hands its own bay
over as the first unit; a new game or the training clears it. **The overview** (`scenes/settlement.tscn`, `scripts/settlement_view.gd`) shows the sites, selects one with a
click, builds, and goes into a greenhouse; how it looks (the station, its arms and collars) is `scripts/settlement_look.gd`, the one part that differs between the games.
`tests/settlement_test.gd` plays it through: farm until the colony may build, open the overview, pick a site, build, harvest in the new greenhouse, walk into it and back.

## What does not exist yet

Equipment faults and events, an online leaderboard, a save file, sound effects and music (the crew speaks, but nothing else makes a noise), and any tuning beyond a first guess. The Blender-modelled props do exist (planter, light, tank, crate and wall
panel; see [GRAPHICS_GUIDE.md](GRAPHICS_GUIDE.md)). The Mars version lives in its own repository, started as a
copy of this core, and adds a sun, dust storms and a shade to the LEDs; the two share no library yet.

## Numbers are placeholders

All crop and equipment numbers are design values, chosen to sit inside the ranges used in controlled-environment
growing. They have not been validated and are meant to be changed while playing. The model, not the numbers, is
what the tests guarantee.
