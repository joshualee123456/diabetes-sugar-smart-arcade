<img src="images/cover.png" alt="Sugar Smart Arcade. Eleven touchscreen games that teach people about diabetes." width="100%">

# Sugar Smart Arcade

Eleven short games that teach people about diabetes, made for a touchscreen.

### [Play it here](https://ds-games-theta.vercel.app/)

| | |
|:--|:--|
| **When** | October to November 2026 |
| **For** | Diabetes Singapore |
| **Team** | Two: Vivian Liem and me |
| **My part** | I built eight of the games, improved the other three, and designed the scoring and the home screen |
| **Built with** | React, JavaScript, SVG art, Web Audio |
| **Code** | Private, in a repo we share |

## In short

Most health advice arrives as a poster or a leaflet, and it's easy to walk past both. A game asks you to do something.

Each game here is short and teaches one thing: how much sugar is in a drink, what a healthy plate looks like, or how diabetes affects the body. They use local food, local places and local words, from siu dai to kai lan. Nouri the bear keeps you company.

## The games

| Game | What you do | What you learn |
|:--|:--|:--|
| **Jungle Climb** | Guess a number. The closer you are, the higher Nouri climbs | Sugar in drinks, diabetes facts |
| **Snack Attack!** | Catch the healthy food and let the treats fall | Better everyday choices |
| **Plate It Right!** | Sort hawker food onto a plate | What a balanced meal looks like |
| **Body Detective** | Tap where a symptom happens | How diabetes affects the body |
| **Find the Four** | Sort 16 tiles into four hidden groups | Food, symptoms and kopi orders |
| **Hawker Trail** | Draw one path past every stall | How to order a healthier drink or meal |
| **Word Splash** | Type every related word you know in 90 seconds | Diabetes, food and exercise words |
| **Nouri's Day Out** | Find a real place in Singapore from a photo | Health facts and local places |
| **Map Quest** | Name hospitals, sport centres and polyclinics | Where to get help and stay active |
| **Clue Quest** | Fill in the missing letters | Key words |
| **Sugar Showdown** | Answer a quick quiz | The basics |

It works in English, Chinese, Malay and Tamil.

<table>
<tr>
<td width="50%"><img src="images/trail.jpg" alt="Hawker Trail, a path puzzle on a six by six grid"></td>
<td width="50%"><img src="images/body.jpg" alt="Body Detective, asking where blurred vision happens"></td>
</tr>
</table>

## Decisions that shaped it

**Less maths, more curiosity.** Jungle Climb used to include sums from food labels. After playtesting, I swapped them for general knowledge questions, such as when insulin was discovered.

**Close guesses should feel close.** An early scoring rule was harsh. You could be five years off on a question about history and get 29 points. I changed the curve so a near miss still feels good, while only an exact answer gets full marks.

<img src="images/scoring.png" alt="Scoring curve before and after. A guess five years off went from 29 points to 88." width="100%">

**Every puzzle has one answer.** Hawker Trail makes a new puzzle each time. I start from a finished path so it can always be solved. Then, on the harder levels, the game solves its own puzzle, finds any other way through and adds a wall to block it, until only one path is left.

**Never blame the player.** No character gets ill or changes shape when you make a mistake. In the plate game, a wrong guess gets a hint and another go.

**Made for the next person in line.** At an event, people come and go. There are no accounts, and the screen resets itself when someone walks away. The monthly top ten stays on that device.

**Leave out what we can't back up.** The plate game skips potato and corn because the HealthHub guide we used doesn't say which group they belong to. Facts link to a source, mostly HealthHub, MOH and WHO.

## What makes it different

Before building, we looked closely at games people already play every day, like Connections, Zip and GeoGuessr, and asked what makes them work. Then we rebuilt those ideas around diabetes and Singapore. In Find the Four, "kosong", "siu dai" and "gah dai" look like they belong with "teh", but you need them for a different group.

## Who did what

Vivian started the project, built the first versions of Sugar Showdown, Snack Attack! and Clue Quest, and added the translations. I built the other eight, then added levels, scoring and new artwork across the set. We used AI coding tools along the way, and 120 automated tests check the rules, scoring and puzzles.

## Limits

- The translations started as machine translations and should be checked by native speakers.
- We tested in a browser. A long day on a real event screen is a different test.

## Skills this shows

| Skill | Where |
|:--|:--|
| Design thinking | Playtest, notice what's dull, change it |
| Algorithms | Making puzzles with exactly one answer |
| Front-end building | Eleven games, one look, touch and keyboard |
| Clear communication | Medical facts in words anyone can follow |

[Back to my profile](https://github.com/joshualee123456)
