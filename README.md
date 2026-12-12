# Riddle Me This

A little collection of brain teasers.

Play through 223 riddles in random order. Reveal the answer whenever you're ready, or skip ahead. The progress bar tracks your place. Each question appears once per round, and the next round starts with a different question.

## Run locally

From the repository directory, run

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [the game](http://127.0.0.1:8000/) in your browser. The page fetches `riddles.json` over HTTP. Press Ctrl+C in the terminal to stop the server.
