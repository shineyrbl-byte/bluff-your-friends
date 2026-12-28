# Bluff Your Friends

The truth is strange. Your lies must be stranger.

**Play it: https://shineyrbl-byte.github.io/bluff-your-friends/**

![Bluff Your Friends](screenshot.png)

## How to play

You see a true sentence with a hole and write a lie that fits. Then all the lies and the truth come on the table, and everybody chooses. The truth gives 100 points, and every friend who believes your lie gives you 50. Two to eight people.

## How it works

The server mixes the answers and does not say which one is yours to anybody else. If you write the truth by accident, it asks you for a lie.

Plain HTML, CSS and JavaScript. No build step and no accounts. The rules are in `rules.js`, the rooms in `rooms.js` and the screen in `app.js`. `npm run dev` runs the whole game on your computer. The public page uses a small function on Vercel with a Turso database, in the [raja-mantri](https://github.com/shineyrbl-byte/raja-mantri) project.

## Run it

```
npm run dev
npm test
```

Then open http://localhost:4190.
