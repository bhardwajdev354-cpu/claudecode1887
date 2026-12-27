# Never have I ever

A two-player Never Have I Ever game. No accounts, no build step.

- **Two seats per room.** The host's browser holds one guest seat and turns everyone else away. The seat frees when the guest leaves, or two minutes after they lose connection.
- **Secret answers.** Neither player sees the other's answer until both are in.
- **Mild, Flirty and Spicy (18+) decks.** Only decks both players pick get dealt. Any card can be skipped.
- **Your own cards**, plus a one-phone mode.

## Put it online

Repository Settings → Pages → Deploy from a branch → choose the branch and `/ (root)`.
Open the resulting link, create a room and share the invite.

## Run it locally

`npx serve .` or `python3 -m http.server`

## How it connects

Browsers talk directly over WebRTC. The free public PeerJS server introduces them (and can relay
traffic on awkward networks), so both players need internet. Some strict networks block this;
switching one phone to mobile data usually helps. Answers are not stored on any server.

Edit `questions.js` to change the cards.
