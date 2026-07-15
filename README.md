# The Argument Settler

**All rise. The Honorable AI Judge presiding.**

A courtroom-themed web app that settles arguments between two people. Each person types their side, the AI judge delivers a dramatic verdict complete with gavel bangs and legal humor, then proposes a compromise neither person thought of.

Built to be genuinely fun to use with a friend, roommate, partner, or coworker — especially for those arguments that have been going on for way too long.

## How It Works

1. **Person A** (the Plaintiff) types their side of the argument on the left
2. **Person B** (the Defendant) types their side on the right
3. Both can add "Evidence" — supporting points for their case
4. Click **"Call the Judge"**
5. Watch the dramatic gavel animation (with sound effects!)
6. The judge delivers a verdict with:
   - A clear winner (no wishy-washy "both sides" cop-outs)
   - Scores for each side on Logic, Persuasiveness, and Fairness (1-10)
   - Legal humor and personality ("OBJECTION!" to weak arguments)
   - A creative compromise proposal

## Setup

Just open `index.html` in a browser. That's it. No build step, no dependencies, no framework.

### With Claude API (Personalized Verdicts)

1. Click the "API Key" button in the top right
2. Paste your Claude API key (`sk-ant-...`)
3. Optionally change the model (defaults to claude-sonnet-4-20250514)
4. Every verdict will now be custom-generated based on the actual arguments

### Without API Key (Still Fun!)

The app includes 5 pre-built funny verdicts for common arguments:
- **Dishes** — who should wash them
- **Thermostat** — temperature wars
- **Food** — what to eat tonight
- **TV Remote** — what to watch
- **Generic** — catches everything else with randomized scores

These are keyword-matched to the arguments, so if you're arguing about dishes, you'll get the dishes verdict.

## Features

- **Courtroom UI** — dark wood textures, gold trim, dramatic lighting
- **Gavel animation** — CSS rotation + scale keyframes with precise timing
- **Sound effects** — Web Audio API generated (gavel bang, crowd murmur) — no audio files needed
- **Scoring** — each argument rated 1-10 on Logic, Persuasiveness, and Fairness with animated score bars
- **Evidence system** — add supporting points to strengthen your case
- **Court Records** — past cases saved to localStorage (up to 50)
- **Share verdict** — copies a styled text summary to clipboard
- **Responsive** — works on mobile (stacks vertically)
- **Sound toggle** — for when you're arguing at 2 AM

## Technical Notes

- Single file, zero dependencies — pure HTML/CSS/JS
- Web Audio API for procedurally generated sound effects (no audio files to load)
- CSS animations for the gavel and verdict reveal
- localStorage for API key, model preference, and court records
- Claude API called directly from the browser (uses `anthropic-dangerous-direct-browser-access` header)
- The judge prompt is carefully tuned to actually pick a side — without explicit instructions, LLMs tend to hedge and say "both have valid points" which defeats the entire purpose

## The Judge's Personality

The AI judge is modeled as a mix of Judge Judy and a stand-up comedian who went to law school. It:
- Uses real legal terminology in absurd contexts
- Says "OBJECTION!" to logically weak points
- References specific details from both arguments
- Always commits to a winner
- Delivers the compromise with the same theatrical energy

## File Structure

```
argument-settler/
  index.html   -- the entire app (HTML + CSS + JS in one file)
  README.md    -- you're reading it
```

## License

Do whatever you want with it. Settle some arguments.
