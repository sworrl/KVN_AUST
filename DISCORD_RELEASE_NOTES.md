## Sonder v7.25.0 (Wrapper v7.35.0) Release

[https://kvnaust.falcontechnix.com/](https://kvnaust.falcontechnix.com/) | [GitHub (AGPL-3.0)](https://github.com/sworrl/KVN_AUST) | [Changelog](https://github.com/sworrl/KVN_AUST/blob/main/CHANGELOG.md) | [Format Map 5.0](https://github.com/sworrl/KVN_AUST/blob/main/FORMAT-MAP.md)

I just pushed the full **v7.25.0** release to GitHub and deployed **Wrapper v7.35.0** to [kvnaust.falcontechnix.com](https://kvnaust.falcontechnix.com/). The entire hosted backend now runs on our compiled Rust service (`sonder-server`), and both the game and social layers received a full overhaul.

**Public Game Updates (v7.25.0, AGPL-3.0)**
- **1-Click Video-Backed Bingo**: Daubing any non-free Bingo square now requires attaching a real YouTube link or 11-character video ID. The picker surfaces thumbnail and title cards for your Current Round and Last Round first so stamping takes one click while keeping every card backed by real videos.
- **Quick Randomizer Mode**: Added a game-free randomizer on the start screen for instant Map 5.0 filename rolls without starting a full Bingo match.
- **Aligned Start Screen & Viewport-Dynamic Settings**: Reorganized the start buttons into a clean symmetrical grid aligned with Game Setup, fixed header banner centering, and rebuilt the Settings modal to scale cleanly across desktop and mobile viewports.
- **Gem-Score Sorting & Years-Old Badges**: Inline results and the View All list now score and sort finds by age, view count, and channel metrics, with explicit `YRS OLD`, `0 VIEWS`, and `1 VIEW` badges.
- **AGPL-3.0 Relicense & Official KVN AUST Listing**: The full public repository is now licensed under GNU AGPL-3.0 and calls out KVN AUST's official Format Map 5.0 endorsement.

**Hosted Edition & Social System (Wrapper v7.35.0)**
- **2,048 Early Adult Swim Animated Icons + 2,048 MW2-Style Calling Card BGs**: Every registered player is assigned a non-repeating animated early Adult Swim (2001-2006) icon and a wide MW2-style Calling Card background in Sonder Chat (512 animated GIFs and 1,536 bespoke static cards).
- **One-Time Starter Vault Picker**: New signups and returning players receive a one-time 3-choice picker for both their fallback icon and Calling Card BG. You can still upload your own animated GIF or image anytime (magic-byte validated, up to 1.2 MB), and clearing a custom upload falls right back to your chosen starter.
- **Dynamic BG Gradient Theming**: Your active Calling Card BG automatically generates a matching dark-safe gradient theme for your Account Hub, Settings modal, and site highlights (toggleable in the account menu).
- **Achievements & Exclusive Rare Vault**: Added 17 server-tracked achievements (including a hidden Konami code Easter egg) that unlock rewards from a separate pool of **512 Rare Animated Icons** and **512 Rare Animated Calling Cards** never used in the standard pools, equippable in one click from the Achievements & Rare Vault Locker.
- **Social Profile Cards & Community Tape Check**: Clicking any player in the online/offline roster opens their Social Profile Card with stats, unlocks, recent 0-view finds, and their video-backed Bingo board where other players can watch attached videos and **Cosign** (or flag a mismatch).
- **Retro Messenger SFX, AIM-Style Toasts, & Live Status Strips**: Added authentic AIM Classic, MSN Messenger, and ICQ 99a sound packs, sign-on/sign-off corner toasts, customized away-time Welcome Back modals, live gameplay pills in the roster, and an opt-in **Share Alerts** toggle that posts Bingo wins and 0-view finds as compact inline status lines rather than chat messages.
- **Corrupted Video Hunter & Group Bingo**: Added Corrupted Video Hunter on the hosted start screen. Group Bingo (Co-op and Race rooms), Blackout Bingo, and PNG card exports are also live in <#1491746915359002645> (thank you to <@1338046920337395836> and <@1414826626616918026> for bringing up Group Bingo).

**Backend & Account Stability**
- **Rust Backend (`sonder-server`)**: Migrated hosted API, SSE chat, sync, group bingo, profile, and keyless YouTube search routes to Rust (`142/142` tests passing).
- **Refresh-Safe Sign-In & Passkeys**: Fixed session token rotation races so logins persist cleanly across refreshes, with optional Windows Hello / Passkey support.
- **Active Playtime & Idle Detection**: Fixed playtime overcounting and added client/server idle detection (tab hidden or 3 minutes without input marks you Idle/Away and pauses playtime accumulation).
- **Username Filter**: Added a slur-only filter on signup and display-name changes.

Please DM me if you run into any bugs or errors, or if there are features you would like to see added next.

---

### Group Bingo Channel Post (`#bingo` — `1491746915359002645`)

## Group Bingo & Video-Backed Cards Live in Sonder v7.25.0

[https://kvnaust.falcontechnix.com/](https://kvnaust.falcontechnix.com/) | [GitHub (AGPL-3.0)](https://github.com/sworrl/KVN_AUST)

Thank you to <@1338046920337395836> and <@1414826626616918026> for suggesting Group Bingo. It is live now on [kvnaust.falcontechnix.com](https://kvnaust.falcontechnix.com/):

- **Co-op & Race Rooms**: Click **Group Bingo** on the start screen to create a shared-board Co-op room or a Race room with a room code and invite link.
- **1-Click Video-Backed Bingo**: Daubing any non-free square now links it to a real YouTube video (your Current Round and Last Round appear at the top with thumbnails and titles for one-click stamping).
- **Community Tape Check**: Click any player in Sonder Chat to inspect their Social Profile Card, watch the attached videos on their board, and **Cosign** them.
- **Blackout Bingo & PNG Export**: Enable Blackout in Game Setup to play all 25 spaces, and export clean PNG cards for sharing here.

Please DM me if anything breaks or if you have ideas for additional Bingo modes or tweaks.
