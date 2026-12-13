# Sonder v7.25.0 / Hosted Wrapper v7.30.0 — Discord Release Notes

Ready to paste into `#update-reports` (`https://discord.com/channels/1491742865284530236/1498271490553151519`):

---

just pushed another big update to Sonder (game v7.25.0 / hosted wrapper v7.30.0) at https://kvnaust.falcontechnix.com/ .. whole backend is now running on our compiled Rust server (`sonder-server`) and the social/chat side got a massive overhaul.

whats new:
- **Video-Backed Bingo + Community Tape Check**: daubing any non-free bingo square now requires attaching a real YouTube link/ID (auto-fills from your current round or recent finds so it takes 1 click). Click anyone in the Sonder chat roster to open their social profile card, watch their attached bingo tapes, and hit **Cosign** (or flag a mismatch) right in the game space.
- **Full Social Sonder Chat**: roster now shows BOTH online and offline players with their chosen icons (**animated GIFs supported**, magic-byte validated server-side), play stats, streaks, rarest find year, session count/avg duration, member-since date, and last online (relative + exact date/time).
- **Unlockable Profile Backgrounds + Achievements & Easter Eggs**: play 3 games to unlock custom chat profile background images (GIF/PNG/JPG/WEBP), plus new unlock badges and a hidden Konami Easter egg.
- **Live Gameplay Interop in Chat**: see what online players are actively spinning/daubing right in the roster, plus an opt-in **Share Alerts** toggle in the chat header that auto-posts your Bingo wins and 0-view finds as compact inline status strips (NOT chat spam).
- **Real Retro Messenger SFX + AIM-Style Toasts**: authentic classic AIM, MSN Messenger, and ICQ 99a sound packs right in chat (with sign-on / sign-off corner toasts when people hop online or drop off) plus customized Welcome Back cards that tell you exactly how long you were away.
- **Quick Randomizer + Corrupted Video Hunter**: added a game-free Quick Randomizer mode (also in the public AGPL-3.0 GitHub repo at https://github.com/sworrl/KVN_AUST) and a hosted Corrupted Video Hunter mode right on the start screen.
- **Group Bingo & Blackout**: still live for <@1338046920337395836> and <@1414826626616918026> in <#1491746915359002645> with Co-op and Race rooms, PNG card export, and anchored saves.
- **Passkeys / Windows Hello + Username Filter**: logins now survive page refreshes properly with Passkey / Windows Hello support, and slur usernames are blocked on signup/rename (regular swear words are still fine lol).

as always, DM me if you hit any bugs/errors or have feature requests you wanna see added!
