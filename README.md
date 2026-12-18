# FIFA World Cup Fan Site

A single-page fan site about the FIFA World Cup, built with plain HTML, CSS, and JavaScript.

Live site: https://farooqashar.github.io/fifa-world-cup-website/

## Features

- Hero section with animated stat counters (tournaments, different winners, FIFA members)
- Tournament History timeline of World Cup finals since 1930
- World Cup Champions grid listing each winning nation and its title years
- Legendary Records (most goals, most appearances, most goals in one tournament, youngest winner)
- Next World Cup preview (2030, hosted by Morocco, Portugal, and Spain)
- Sticky navigation with smooth scrolling, active-link highlighting, and fade-in animations on scroll

## Tech Stack

HTML, CSS, vanilla JavaScript. No build step or dependencies.

## Running Locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
# then open http://localhost:8000
```

## Project Structure

```
index.html    Page markup and content
styles.css    Layout, responsive styles, and animations
script.js     Smooth scrolling, scroll animations, counters, active nav state
favicon.svg   Site icon
```

## Updating After a Tournament

A comment in `index.html` lists what to update after each World Cup: the hero counts, a timeline entry, the champions grid, the Legendary Records, and the Next World Cup section.
