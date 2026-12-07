# Parked sections

Things hidden on the site on purpose, so they can be brought back later.

| Date | What | Where | Why | How to restore |
| --- | --- | --- | --- | --- |
| 7 Dec 2026 | "Expert network" advisor section, and its link in the People page hero | People page, `id="people-network"` and the door linking to `#people-network` | Advisors are not confirmed yet | In `index.html`, remove `data-parked="advisors" hidden style="display:none"` from both elements |
| 7 Dec 2026 | "Advisor type" row in the People page profile format, and the words "or advisor" in the voices placeholder | People page | Same reason | Remove `data-parked="advisors" hidden` and `display:none` from the row; add "or advisor" back to the line |
| 7 Dec 2026 | Founding video slot shows Sanjay's photo instead of the video | Home (founding idea block) and Philosophy page (Our foundation) | The video is not shot yet | Replace the photo with the video when it is ready |

# To do later

- **Team photo for each founder quote on the landing.** Waiting on individual photos for every venture team. Once they are all in, build one team image per venture from the individual portraits and place it beside that venture's quote in the home carousel. (Noted 7 Dec 2026. VidyaAI photos received: Jaysheel plus three team members, names and roles still needed.)

# Theme trial

- **7 Dec 2026: solid colour base with white blocks.** The whole look lives in one block at the end of `index.html`, `<style id="v2-solid">`. Delete that block and the site returns to the cream version. The base colour and the three gradient colours are the variables at the top of the block (`--base`, `--g1`, `--g2`, `--g3`).
