# Odin scores

A free, ad-free score keeper for the card game Odin, made to share and play with family and friends.

## How to play

1. Tap **Make a group** and add the players. Their names are remembered.
2. Tap the players in the order they sit, clockwise (2 to 6), and choose the point limit: 1 hand, 10, 15, 20 or any number.
3. After each hand, tap how many cards each player has left. The app moves on to the next player by itself.
4. Tap **Finish hand**. The app shows who starts the next one.

Each card left in hand is 1 point. The game ends when someone reaches the limit, and the lowest score wins. Ties share the win.

Made a mistake? Tap any score to correct it, or undo the last hand.

## For developers

A static page with no build step, based on [Flip 7 scores](https://github.com/julioo/flip7group).

- `index.html` is the app, `store.js` syncs it with Firestore and `vendor/` holds the Firebase SDK.
- `config.js` points to the same Firebase project as Flip 7 scores, with the same `firestore.rules`. Groups are separate: Odin invite links use `#odin=`. With `window.FIREBASE = null`, scores stay on one phone.
- The same `index.html` also runs as a Claude artifact, where it uses the artifact's own database.

Unofficial fan project, not affiliated with the makers of Odin.

## License

[MIT](LICENSE). The Firebase SDK in `vendor/` is by Google and keeps its own Apache 2.0 license.
