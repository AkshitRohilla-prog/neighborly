# 🍃 Neighborly

**Share leftover food with your neighbors before it spoils.**

**[Live app](https://akshitrohilla-prog.github.io/neighborly/)**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Three.js](https://img.shields.io/badge/Three.js-000000?logo=threedotjs&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)

## The problem

Someone in the building has extra food from a party or their garden, and there is no quick, trusted way to tell the neighbors before it goes off. Posts in the building's group chat get buried within an hour.

## What Neighborly does

Givers post the food, neighbors claim the portions they need, and both meet at a shared pickup spot in the building.

- **Shared live feed per building.** Join with a building code; the first person creates the building and becomes its admin
- **Safety first.** Ingredients are required, allergens are asked explicitly, every post shows when it was made and a countdown, and a "Safe for me" filter hides food that matches your allergies
- **Claim portions,** not the whole dish, and give a claim back if you can't make it
- **Chat per claim** between giver and taker
- **History** of what you shared and claimed
- **Privacy.** Only first names are shown, pickup spots instead of flat numbers, and guests can browse but need a verified account to post or claim
- **Report a post** button on every listing
- Animated 3D hero on the home screen, with a static fallback for reduced motion and low-data mode
- Works on phones (bottom tabs) and laptops (top menu and card grid)

## Tech

| Part | Used |
|---|---|
| Frontend | One `index.html` with HTML, CSS and plain JavaScript, no framework or build step |
| 3D hero | Three.js (`hero3d.js`), loaded lazily |
| Accounts | Firebase Authentication (email + password, verified email) |
| Database | Cloud Firestore, protected by `firestore.rules` |
| Hosting | GitHub Pages |

## Run locally

```bash
git clone https://github.com/AkshitRohilla-prog/neighborly.git
cd neighborly
npx serve .
```

Then open the address it prints. Opening `index.html` directly also works for browsing.

## Versions

| Version | What changed |
|---|---|
| 1 | Feed, share form, claims and profile, saved in the browser only |
| 2 | Accounts, buildings with join codes and a shared Firestore database |
| 3 | Changes from in-class user testing: chat per claim, typed allergies, food description and type, custom availability hours, history |

Design decisions and testing notes for each version are in [NOTEBOOK.md](NOTEBOOK.md).

## Roadmap

- Notifications when new food is posted in your building
- German language option
- Lighthouse performance pass

## Author

**Akshit Rohilla** · Built for the GUI Design & Web Optimization course, University of Europe for Applied Sciences
[Portfolio](https://akshit-rohilla.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/akshit-rohilla-956a173b9)
