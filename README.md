# The Ultimate FIFA World Cup Database (1930 - 2026)

This repository contains the most comprehensive, up-to-date collection of FIFA World Cup data available, spanning nearly a century of football history (1930–2026). It includes the massive 48-team expansion of the 2026 World Cup!

## What's Inside?

### 1. `world_cup_2026_squads_new.csv` (The 2026 Expansion Rosters)
A complete, meticulously cleaned record of all 1,248 players called up for the historic 48-team 2026 FIFA World Cup. 
* **name:** The player's full name
* **age:** Player's age during the tournament
* **country:** National team represented
* **position:** Field position (GK, CB, CM, ST, etc.)
* **club:** The domestic club the player plays for
* **jersey_number:** Official squad number

### 2. `WorldCupMatches-selected-columns.csv` (All Matches: 1930 - 2026)
A complete historical log of exactly 1,074 World Cup matches, starting from the inaugural 1930 tournament all the way through the 2026 Final!
* **Year:** Tournament Year
* **Datetime:** Date and time of kick-off
* **Stage:** Group Stage, Round of 16, Quarter-finals, etc.
* **Stadium / City:** Where the match was played
* **Home Team / Away Team:** The competing nations
* **Home Team Goals / Away Team Goals:** Final score (excluding shootouts)
* **Win conditions:** Text descriptions of extra time or penalty outcomes

### 3. `wc_penshoototu_perfected.xlsx` (The Ultimate Penalty Log)
A deeply granular, kick-by-kick log of all 352 penalty kicks taken in World Cup shootouts from 1982 to 2026. Perfect for predictive behavioral modeling!

## Source / Provenance
Historical match data (1930-2022) and penalty shootout logs were aggregated from the open-source Fjelstul World Cup Database and official FIFA tournament archives. The expanded 2026 World Cup match results and full 48-team player rosters (1,248 players) were manually compiled, parsed, and cleaned from official post-match reports and national team announcements.

## License
[CC BY 4.0 (Creative Commons Attribution 4.0 International)](https://creativecommons.org/licenses/by/4.0/)
