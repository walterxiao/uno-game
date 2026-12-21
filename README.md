# UNO — Family Card Game

Multiplayer UNO-style card game for phones. Single self-contained `index.html`,
no build step. Host it on GitHub Pages (public link, no accounts — anyone with
the link/code can join, which is the point for family play).

## How to play

1. One person taps **Create a game** and shares the 5-letter room code, the
   join link, or the lobby QR code.
2. Everyone else opens the link (or scans / types the code), picks their name
   chip (Walter/Kelly/Rachel/Rylee/Ronan) or types a name, and joins.
3. Host can add up to 3 scripted bots (🤖 Congee, 🤖 Noodle, 🤖 Ayako).
   2–6 players total. Host taps **Start game**.
4. Match the top card by color, number, or symbol — playable cards glow and
   lift. Tap one to play. Wild / Wild +4 opens a color picker. All players sit
   around the table on screen (you at the bottom, piles in the middle), with
   card counts, scores, and a gold glow on whose turn it is.
5. No playable card? Tap the draw pile. If the drawn card is playable you may
   play it or tap **Pass**; otherwise your turn passes automatically.
6. **Stacking (house rule):** tap a number card, then tap more cards with the
   **same number** in other colors to play them all in one move — at least one
   must match the top card/color. Cards land in tap order; the **last card
   tapped is on top and sets the color** to match next. Tap **Play N cards**
   to confirm (tap a selected card again to deselect). Action/wild cards
   still play one at a time. A stack can leave you at one card (UNO rules
   apply) or empty your hand (you win the round).
7. The **UNO!** and **Catch!** buttons are **always on screen** during play.
   Down to one card? Tap **UNO!** anytime — until you call (or your card
   count changes), anyone can tap **Catch!** and you draw 2. No timer.
   Tapping UNO! when you're not at one card just shakes playfully, no
   penalty. Bots usually call UNO but sometimes forget, so kids can catch
   them whenever they spot it.
8. Empty your hand to win the round and score everyone else's leftover cards
   (numbers = face value, Skip/Reverse/Draw Two = 20, Wilds = 50).
   First to **300** wins the match. Dealer rotates each round.

Cards also carry a shape + letter per color (●R ▲Y ■G ◆B) for colorblind-friendliness.

## Bots

Scripted, not live AI. Bots run on the **host's phone** (keep the host in the
game; if the host leaves/sleeps, bots pause). They attack with action cards
when the next player is down to ≤2 cards, save wilds, shed big numbers, pick
their most common color for wilds, stack same-number cards (leaving their
most-held color on top), and play a drawn card when possible.

## Sync / privacy notes (honest limits)

- State syncs via Firestore REST (same Firebase project as the Thermodynamics
  Formula Trainer and Taboo), at `rooms/UNO-<code>/profiles/state`, polling
  every 800ms, last-write-wins with a version counter.
- Each phone only *renders* its own hand, but the full state (including all
  hands) is client-synced — this is a family game, **not cheat-proof**.
  Don't put anything private in names.
- Rejoin: same device, or joining again with the exact same name, reclaims
  your player slot mid-game. The host can remove a stuck player (lobby or
  mid-game host controls).
- The lobby QR image comes from `api.qrserver.com`; if it fails to load, the
  code + copyable join link still work.

## Rule simplifications

- Wild Draw Four has no "challenge" rule and no restriction on when it can be
  played (kid-friendly).
- No stacking Draw Two / Wild Draw Four (same-number stacking above is the
  only stacking).
- Starter card: Wild Draw Four is reshuffled; Wild = first player picks the
  color; Skip/Draw Two skip (and draw) the first player; Reverse flips
  direction and play starts before the dealer.
- Reverse with 2 players acts as Skip (same player goes again).
- UNO penalty is a flat draw 2 when caught; there is no timeout — an uncalled
  one-card player stays catchable until they call or their count changes.
