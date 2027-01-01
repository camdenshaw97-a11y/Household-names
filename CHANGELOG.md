# Changelog

## 1.8.0 — January 1, 2027

- The launcher's "Manage running games" panel can now watch this game: with the admin PIN it opens the TV's
  view of a room, without sound and without any controls. A watcher doesn't count as a TV or a player.

## 1.7.0 — January 1, 2027

- Game Night's launcher can now end a game that was left running. With the admin PIN, its "Manage running
  games" panel lists the rooms open here and ends any of them. Every TV and phone in an ended room shows
  "This game was ended" and forgets it, so the room can't come back by itself. Saved games are kept.
- The same panel shows who is connected right now, by name.

## 1.6.0 — December 26, 2026

**A walkthrough for first-time hosts**
- The TV now walks people through the start, one step at a time: whoever is in charge scans in first, then everyone else joins,
  and it says who has to tap start. It leaves by itself when the game starts.
- On the phone in charge, a card says what to do next, with a start button when the game is ready.
- "Skip the walkthrough" (TV) and "Hide" (phone) are remembered. A small button brings it back.
- Opening the TV page on a phone now offers to set that phone up as the TV, full screen, from Game Night.
- It is the same file, guide.js, in every game. It only reads the lobby and presses its buttons.

## 1.5.0 — December 19, 2026

- **Phones only.** No TV needed any more. On the join screen, type your name and tap **No TV? Start a phones-only game**: that phone starts the room and joins it, and everyone else joins with its code as usual.
- In a phones-only game every phone gets a **Board** button that shows the TV screen right on the phone, full size and turned sideways. The phone that started the game sees the real TV screen there, so its settings and buttons work; everyone else sees a view-only copy with the sound off.
- The starting phone keeps the TV screen running out of sight, so the room keeps its big-screen controls, sound and backup: a refresh, or a server restart, brings the game back from that phone.
- A game started on a TV works exactly as before; the Board button only shows in phones-only games.
- Shared code: `phones.js` (the same file in every TV-led game), a few lines in `tv.html` (`?frame=own|view`), and a `phones` flag on the room in `server.js`.

## 1.4.0 — December 17, 2026

- **Player profiles.** A phone with a Game Night profile now shows a "Play as" switch on the join screen: Guest (the default) or the player's own profile. Phones without a profile get a small "Track your stats" link to the hub.
- When a game ends, the results of everyone who played as their profile are saved to their stats on the Game Night hub (win or loss, score, and a few numbers from this game). Guests and bots are never saved, and nothing is sent when nobody played as a profile.
- Saving needs `RESULTS_KEY` on Render (the `game-night-profiles` env group). Without it the game plays exactly as before.
- Shared code: `profiles.js` (the server side) and the "Game Night profiles" block at the end of `common.js`. Master copies live in the Game-Night repo under `profiles/`.

## 1.3.0 — December 17, 2026

**Back to Game Night**
- Every phone and TV page now has a way back to the Game Night page (friendgamenight.onrender.com) to switch games. It is the same in every game on Game Night.
- Phone: a small house button in the top bar, next to the **?** and **menu** buttons while you're in a game, and in the top-left corner on the join screen.
- TV: a "Game Night" tab at the top. It fades away after a few seconds so it stays off the screen, and comes back when you move the mouse.
- If the page is in a room it asks first ("Switch games?"), since leaving takes this phone out of the game, or takes the big screen away. On the join screen it goes straight back.

## 1.2.1 — December 11, 2026

**Join a game list**
- The Game Night page's "Join a game" list no longer offers a room that everyone has left. The `/rooms` list now counts only the phones connected right now, and leaves off a room with no phone and no TV open. Before, a finished or abandoned game stayed on the list, with its old player count, for up to 45 minutes.

## 1.2.0 — December 11, 2026

**Join from the Game Night page**
- Every room code now starts with this game's own letter, **H** (for example HKMT). The other
  three letters are still random. That first letter is how the Game Night page
  (friendgamenight.onrender.com) knows which game a code belongs to, so a friend can tap
  "Join a game" there, type the code, and land in this room without being sent this game's link.
- New `/rooms` address: lists the rooms open right now (code, how many people are in, and whether
  the game has started; no names) for that "Join a game" button. Only the Game Night page may read
  it from another site. Rooms quiet for 45 minutes are left off the list.
- Nothing else changed: same rules, same screens.

## 1.1.0 — November 26, 2026
**Fixes**
- The "How to play" pop-up on phones couldn't be closed and couldn't be scrolled: it was taller
  than the screen, so its button and the backdrop ended up off-screen, and swiping scrolled the page
  behind it. Every pop-up now fits the screen, scrolls inside itself, keeps the page behind still,
  and has a ✕ in the corner. Tapping the backdrop or pressing Escape also closes it.

**Admin controls**
- New "Admin controls" button in the phone menu (≡), unlocked with a PIN. The PIN is set on the
  server as the `ADMIN_PIN` environment variable (on Render: the service's Environment tab) and is
  never in the code. Without it set, the button says admin isn't set up.
- Five wrong tries locks that phone out for a minute; twenty wrong tries in one game locks the whole
  game's PIN pad for ten minutes.
- Once unlocked, that phone gets everything the host and the TV can do, plus:
  - **Players:** move to another team, make host, rename, kick, or kick and block the name from
    rejoining (with an unblock list). Works mid-game: kicking the clue-giver ends their turn and the
    cards they already got still count; kicking the next person up hands the turn to a teammate.
  - **Game:** pause or resume the clock, end this turn now, next clue-giver on the same team, skip
    to the next team, end this round now, end the game.
  - **Scores:** +1 / −1 for any team.
- The admin phone stays unlocked through a reconnect or a server restart. "Lock admin controls"
  locks it again.
- `npm test`: 87 checks (16 new ones for admin controls, run with a stand-in PIN).

## 1.0.0 — November 26, 2026
First version.
- TV + phones, joined by QR code or a four-letter code. 2–4 teams, up to 20 players.
- Three rounds on the same deck (Say Anything, One Word, Charades) and an optional fourth (Freeze Frame).
- 418 original cards: 328 family-friendly and 90 After Dark (PG-13), each with points for difficulty.
- The clue-giver's phone gets the card, Got it, Skip, Undo and Pause. Nobody else is sent the card.
- The team that is behind starts each new round. Awards at the end.
- Rejoin by reopening the page or typing the same name. The TV keeps a sealed backup, so a game
  survives a server restart.
- `npm test`: 71 checks over two whole games.
