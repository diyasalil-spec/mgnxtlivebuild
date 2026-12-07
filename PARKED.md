# Parked sections

Things hidden on the site on purpose, so they can be brought back later.

| Date | What | Where | Why | How to restore |
| --- | --- | --- | --- | --- |
| 7 Dec 2026 | RESTORED the same day: the advisor section is back as "Advisors" with Shiv Onkar, and its link in the People page hero is back | People page, `id="people-network"` | First advisor confirmed | Nothing to do. The three placeholder advisor cards were removed |
| 7 Dec 2026 | "Advisor type" row in the People page profile format, and the words "or advisor" in the voices placeholder | People page | Same reason | Remove `data-parked="advisors" hidden` and `display:none` from the row; add "or advisor" back to the line |
| 7 Dec 2026 | Founding video slot shows Sanjay's photo instead of the video | Home (founding idea block) and Philosophy page (Our foundation) | The video is not shot yet | Replace the photo with the video when it is ready |
| 7 Dec 2026 | "Investors and partners" voices section | People page, `id="people-voices"` | Only placeholder rows so far; no investor or partner quotes yet | In `index.html`, remove `data-parked="voices" hidden style="display:none"` from the section |
| 7 Dec 2026 | "Argue with me" section and its card in "From the collective" | Community page, `id="c-argue"` and the card linking to `#c-argue` | Not sure it belongs; removed for now | In `index.html`, remove `data-parked="argue" hidden style="display:none"` from both |

# To do later

- **Team photo for each founder quote on the landing.** Waiting on individual photos for every venture team. Once they are all in, build one team image per venture from the individual portraits and place it beside that venture's quote in the home carousel. (Noted 7 Dec 2026. VidyaAI photos received: Jaysheel plus three team members, names and roles still needed.)

# Theme trial

- **7 Dec 2026: solid colour base with white blocks.** The whole look lives in one block at the end of `index.html`, `<style id="v2-solid">`. Delete that block and the site returns to the cream version. The base colour and the three gradient colours are the variables at the top of the block (`--base`, `--g1`, `--g2`, `--g3`).
- **7 Dec 2026, later: violet replaced with aqua and mint.** Violet clashed with the logo. Base is now near-black `#06121A`; the gradient runs blue `#0062FF` (a corner only), aqua `#4CCFEA`, mint `#8FF3CF`, pale mint `#D2FFEC`, with dark text on gradient areas. The violet version is kept as a backup and can be restored.
- **7 Dec 2026, later still: dark base replaced with pale mint.** Black was too contrasting. Base is now `#E3F5F1` with dark text; white blocks and the gradient are unchanged. The dark-base version is kept as a backup.
