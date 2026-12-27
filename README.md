<p align="center"><img src="icon-512.png" width="112" alt="Undercover"></p>
<h1 align="center">Undercover</h1>
<p align="center">A hidden-role word game for friends: one phone, passed around the table, playable offline.</p>
<p align="center"><a href="https://locnguyenphu107.github.io/undercover-game/"><b>Play now</b></a> · <a href="https://locnguyenphu107.github.io/undercover-game/#rules">Rules</a></p>

<p align="center">
  <img src="docs/1-setup.png" width="19%" alt="Setup">
  <img src="docs/2-deal.png" width="19%" alt="Deal">
  <img src="docs/3-play.png" width="19%" alt="Play">
  <img src="docs/4-reveal.png" width="19%" alt="Reveal">
  <img src="docs/5-result.png" width="19%" alt="Result">
</p>

## The game

Everyone gets a secret word. **Civilians** share one word, **Impostors** have a similar one, and **Mr. White** has none. Take turns describing your word, then vote out whoever sounds suspicious.

| Side | Wins when |
|---|---|
| Civilians | Every Impostor is out |
| Impostors | Impostors left equal Civilians left |
| Mr. White | Voted out, but guesses the Civilians' word |

## Features

- 3 to 30 players, with suggested roles for every group size.
- 849 word pairs in 28 categories, in Vietnamese and English. 18+ categories are off by default and ask before turning on.
- Hidden roles: Civilians and Impostors do not know which side they are on.
- Add your own words, or copy a prompt, ask any AI and paste the answer.
- A scoreboard that adds itself up: Civilians +2, Impostors +3, Mr. White +4.
- "Odd twins" pairs for a change of pace: unrelated things that share a few traits (Jellyfish / Plastic bag).
- Challenge cards that add one extra rule, such as describing with a single word: one per game, a new one after each vote, or only the cards you pick. You can add your own.
- Rate each pair Good or Bad after the game. Bad pairs are not dealt again on that phone, and the ratings can be copied to send as feedback.
- Undo a wrong vote. Reloading the page keeps the current game.
- No account, no ads, no tracking. Player names and your own words stay on your phone.

The app opens in Vietnamese. Tap **EN** at the top to switch the interface and the words.

## Install on a phone

1. Open the [game](https://locnguyenphu107.github.io/undercover-game/) while online.
2. Choose **Share → Add to Home Screen** (iPhone) or **Add to Home screen** (Android).
3. Open it from the icon once while still online. After that it works offline.

If an icon added from Chrome on iPhone does not open offline, add it again from Safari.

## How it is built

Plain HTML, CSS and JavaScript. No framework, no external libraries, no server.

| File | Purpose |
|---|---|
| `index.html` | The whole game: interface, rules, words and SVG art |
| `sw.js` | Keeps a copy on the device for offline play |
| `manifest.webmanifest`, `icon-*.png` | App details and icons for the home screen |

This repo holds the built version. To run it locally:

```bash
git clone https://github.com/locnguyenphu107/undercover-game.git
cd undercover-game
python3 -m http.server 8000   # open http://localhost:8000
```

## A vibe-coded project

This game was made in conversation with [Claude Code](https://claude.com/claude-code). A person brought the idea, chose the rules and reviewed the art and word lists; the AI wrote the code, drew the art and ran the tests.

- Suggested roles come from a simulation, with assumptions about how people vote.
- The rules have 94 automated tests. Over 300 random games were played by script through the real interface, looking for wrong winners and leaked words.
- Tested in desktop Chrome at phone sizes. If something breaks on a real phone, please open an [issue](https://github.com/locnguyenphu107/undercover-game/issues).

The rules are based on the party game Undercover (also known as Mr. White). This is a personal project and is not affiliated with any app of the same name.
