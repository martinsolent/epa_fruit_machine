
# EPA Fruit Machine

![EPA Banner](/EPA_Game_banner.png)

A fruit machine style game that demonstrates how End-Point Assessment (EPA) grading works for apprenticeships in England. Pull the lever, watch the two reels spin, and see how the two assessment grades combine into one overall result.

## What is an End-Point Assessment?

Most apprenticeship standards in England end with an End-Point Assessment. An independent assessor checks the apprentice against the standard, separate from the training provider and employer. Many standards use two components to make this judgement. Examples include a knowledge test paired with a practical observation, or a portfolio paired with a professional discussion.

Each component gets its own grade first. The two component grades then combine into a single overall grade for the apprenticeship.

## The component grades

Each assessment component gets one of three grades:

- Fail
- Pass
- Distinction

## How the components combine

The overall grade depends on both component grades together, not just one on its own. This app uses the following combination rules:

| Component 1 | Component 2 | Overall grade |
|---|---|---|
| Fail | Fail | Fail |
| Fail | Pass | Fail |
| Fail | Distinction | Fail |
| Pass | Pass | Pass |
| Pass | Distinction | Merit |
| Distinction | Distinction | Distinction |

Three rules explain the logic:

- A fail on either component gives an overall fail. You cannot pass the apprenticeship if one assessment falls short, regardless of how well you did on the other.
- Two matching grades of Pass or Distinction carry straight through as the overall grade.
- A Pass paired with a Distinction lifts the result to a Merit. This sits between the two component grades rather than matching either one.

## Why this matters to apprentices

The combination rules mean apprentices need consistency across both components, not just one strong result. A brilliant portfolio will not save an overall grade if the professional discussion fails. Equally, a distinction in one area combined with a solid pass in the other still lifts the result to a merit rather than capping it at a pass.

## About this repo

This repo contains a single self-contained HTML file with the fruit machine game. Open `index.html` in a browser to play. There are no build steps and no dependencies to install.

The game includes:

- Two spinning reels showing Fail, Pass, or Distinction
- A spin button that lands both reels and calculates the overall grade
- A jackpot effect when both reels land on Distinction
- A combinations table on the page for reference

## Note on accuracy

Grading rules vary between apprenticeship standards. Check the specific standard and assessment plan for the apprenticeship you are working with before treating this as a definitive guide. This app is for teaching and demonstration purposes.

## Licence

MIT licensed. See [LICENSE](LICENSE).
