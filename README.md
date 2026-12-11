# Badoogi 0.6 — private online play

Two players only; no accounts, matchmaking, or in-game wagering. The server owns the deck and validates every move. Opponent hole cards are not transmitted until a hole-card tiebreaker, and discarded cards are never transmitted. Keep invitation links private. After the second player joins, the invite is invalidated. Both players must approve a rematch; first player alternates.

## Mobile play
Open the same hosted URL in Safari on iPhone or Chrome on Android. Tap a hole card, then a highlighted row; tap Discard selected card to discard. On supported phones, Share invite opens the native sharing menu. Copy invite link is also available. The board adapts to portrait and landscape, with a sticky hand area on narrow portrait displays. No app installation is required.

## Publish on Replit
1. Visit https://replit.com/import and choose ZIP import. Upload the ZIP as-is.
2. Run the project (`npm start`). The server listens on `0.0.0.0:3000` or the environment PORT.
3. Open Publishing; choose a single-instance web server (Reserved VM), public app access, run command `npm start`, and publish. Check hosting costs before confirming. Do not choose static hosting or multiple instances. The site is reachable publicly, but each room is invitation-only.
4. Open the published URL, select Create private room, copy invite link, and send it to your friend. Your friend opens the link and selects Join private room. Keep the tab or browser storage for reconnecting.

Alternative: upload the extracted files to a Git repository and create a single Render Node Web Service (https://render.com/docs/web-services), build command `npm install`, start command `npm start`.

## Local test
Install Node.js 20 or later. Extract ZIP, open a terminal in the extracted folder, and run `npm start`. Visit http://localhost:3000. To simulate two players on one computer use an incognito window or separate browser profile for the invite. A localhost link cannot reach a remote friend.

`npm test` runs 35 complete API games and checks auth, privacy, discard, turn order, stale moves, scoring and rematches.

## Limits
Rooms and scores live in server memory. Server restarts and host sleep can clear rooms. Inactive rooms are purged after 24 hours on new room creation. The project is a casual prototype, not audited or intended for real-money play. Current rule assumptions are inherited from v0.4: 20 replacement draws per player; use hole-card comparison whenever neither player wins three rows. Sound effects retained from v0.4; browsers may require an interaction before playing sound.
