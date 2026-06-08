# The Slop Detector

A red-pencil copy desk that runs in your browser. Paste any prose and it underlines every AI writing tell, scores the text on five dimensions, and tells you what to cut.

No build step, no server, no tracking. One HTML file, all the logic runs locally, nothing leaves the page.

## What it catches

- Throat-clearing openers ("Here's the thing", "It turns out")
- Adverb crutches and empty emphasis
- Business jargon ("lean into", "double down", "deep dive")
- Binary contrasts ("not X, it's Y") and negative listing
- False agency, where things act instead of people ("the data tells us")
- Vague declaratives that announce importance without naming it
- Em dashes, Wh- sentence openers, and metronomic rhythm

Red wavy underline means cut it. Blue dotted means look again. Hover any mark for the reason. The scorecard grades you on Directness, Rhythm, Trust, Authenticity, and Density, then stamps a verdict against a 35/50 threshold.

## Use it

Open `index.html` in any browser. That's the whole setup.

It loads with a deliberately awful sample so you can see the pencil work right away. Clear it, paste your own writing, and it re-scans as you type.

### Host it as a live page

Drop the file in a repo named `index.html`, turn on GitHub Pages in Settings, and you get a public link anyone can open on their phone.

## How it works

Plain HTML, CSS, and vanilla JavaScript. No dependencies except Google Fonts for the type. The detector runs phrase lists, word lists, and regex patterns over your text, then measures sentence-length variance to catch metronomic rhythm that the eye misses. The passive-voice and three-item-list checks are heuristics, so they flag candidates rather than certainties. A human still makes the call.

## Credits and license

Built by [Md. Muntaha Islam](https://www.linkedin.com/in/muntaha-islam0019/).

The detection rules are adapted from the stop-slop skill, used under the MIT License. See [LICENSE](LICENSE).
