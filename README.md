# Buzz In

Family quiz night. The TV shows the questions and everyone's phone is their buzzer.

**Play:** https://jimmywilson1979-arch.github.io/buzz-in/

## Pip (platform game)
A Mario-style platformer starring Pip the robot: **https://jimmywilson1979-arch.github.io/buzz-in/pip.html**

- **Play** on its own with the keyboard, a game controller or on-screen touch buttons (phone or tablet).
- **📱 Co-op**: put it on the TV, press Co-op, and up to 4 players scan the QR code – their phone becomes the controller
  (thumb joystick and JUMP). Anyone can join or rejoin mid-game with the 📱 Join QR button; the TV keyboard/controller can play too.
- Level select on the title screen: ◀ ▶ picks a level, ▲ ▼ picks a world. Finishing a level unlocks the next one.
- World 1: 1-1 Sunny Springs, 1-2 Lights Out (night-time, Pip's light and lamp posts) and 1-3 Crystal Caves
  (falling stalactites, crumbling slabs) ending with the King Gloop boss.
- World 2 Sandy Shores: 2-1 Tide Pools (the sea rises and falls), 2-2 Barrel Bay (floating barrels sink when you stand on them),
  2-3 Bubble Dive (swim under the sea past jellyfish and urchins) and 2-4 Captain Clank, the pirate crab boss
  (dodge his barrels, let him charge into the wall, then stomp him while he's dizzy).
- World 3 Frosty Peaks: 3-1 Snowy Slopes (slippy ice, sliding penguin-bots, snowball-throwing snowmen, swooping ice bats),
  3-2 Avalanche! (the screen moves on its own – keep ahead of the snow), 3-3 Cable Cars (ride the gondolas over the chasms)
  and 3-4 Yeti-Bot (dodge snowballs and the ground-pound, then stomp him while he's dizzy). World 3 enemies were made with Sprixen.
- World 4 Junkyard Factory: 4-1 Conveyor Chaos (moving belts and crushers), 4-2 Laser Lab (timed laser beams and zapping spark drones),
  4-3 Magnet Mill (ceiling magnets lift Pip over the gaps) and 4-4 Scrap King (escape his magnet pull, dodge the fist slam, stomp him while he overheats).
- World 5 Cloud Kingdom: 5-1 Breezy Heights (wind gusts, bouncy clouds, balloon-bots you can stomp for a super bounce), 5-2 Beat Bridge
  (pink and blue blocks swap on the beat), 5-3 Stormy Skies (storm clouds drop lightning) and 5-4 Queen Buzz (dodge her stingers,
  let her dive-bomb the floor, then stomp her while she's dizzy). Worlds 3-5 characters were made with Sprixen.
- Special Stages: S-1 Goo Tower (climb a tall tower before the rising goo catches you) and S-2 Switch Squad (stand on switches to open
  gates; switches stay down for a few seconds so you can do it alone, or split up with friends in co-op).
- Secret bonus rooms: a purple ★ door is hidden in 2-2, 3-1, 4-3, 5-1 and S-2. Stand still on it to go in, grab the batteries, and use the door at the end to come back.
- Music: each world has its own track (plus a boss track), made with Sprixen and stored in `pip-art/music/`; the old beep tunes play while a track loads.
- Two players: nobody gets dragged off a ledge any more. If one player gets left behind off-screen, they float over to their partner (no heart lost).
- Pictures load as WebP, with PNG copies for older tablets and TVs that can't show WebP. If something ever goes wrong, a small red message appears in the bottom-left corner (handy for a screenshot).
- 🛠 Level Maker (title screen, or press L): pick a tool from the bottom bar and tap/drag on the map to build a level. Choose the
  look (Sunny, Night, Cave, Beach, Snow, Factory, Clouds; some add their own pieces like ice, conveyor belts or bouncy clouds), the
  length, and one of 3 save slots (it saves by itself). ▶ Play or 📺 Co-op play to try it, and 📱 Share shows a QR code/link that
  opens your level straight into play on any phone or tablet.
- 🏠 button (top right) goes back to the level menu at any time.
- Power-ups from ⚡ blocks: shield, rocket boots (big double jump and a hover), battery magnet and speed boost.
- Artwork comes from the art library (`pip/` folders). World 1 is built into `pip.html`; Worlds 2-5 art lives in `pip-art/` and loads when you start a level from that world.

## 🍷 Uncorked (blind wine tasting game)
**Play:** https://jimmywilson1979-arch.github.io/buzz-in/wine.html

Same set-up as Buzz In: the TV shows the game, phones are the scorecards. Bottles go in paper bags with numbered tags,
everyone tastes and guesses on their phone, then the TV reveals the wine with a Wine School card (grape, place, soil
and climate, how it's made and aged, how to spot it).

- **🗓️ Plan a tasting** (home page, on the host's phone): pick how the bottles arrive, the wine mix and a price cap, add guests,
  and **Send** each guest their secret instructions on WhatsApp. The game code stays the same so the printed tags work.
  - **🎯 App picks:** each guest is told exactly which wine to bring (any producer of that style works). The host bags and tags them,
    so nobody knows which number is theirs. **Spot your own bottle** blind for +3 (a wrong guess is −1).
  - **🛍️ Free choice:** guests bring anything (optionally with a brief like "a red from Italy"). The host snaps each label and
    Gemini reads it (uses Style Studio's saved key on the same phone, or paste one). When your own bottle comes up you write a
    clue instead (no naming the grape, country or region) and score the room's average.
  - **🎩 Host buys all:** a shopping list, everyone plays fully blind.
- **🎩 Host controls** (`wine.html?join=CODE&host=1`, or the small QR on the TV): check in each bottle as it's bagged and the
  app says which tag to put on. Then Start, Everyone's poured, Reveal, Next.
- **🙂 Casual or 🎓 Proper**, chosen by each player (and switchable mid-game). Casual: country, body, smells, price.
  Proper: grape, region, body, oak, smells, price. Both are out of 10 per wine, and everyone sees the full answers and Wine School notes.
  💡 buttons explain body, oak, Old/New World and the rest.
- **📓 Journal & levels** (Wine School on the home page): every wine you taste is saved on your phone with your star rating,
  your skills are tracked, and it tells you when you're ready to move up to Proper.
- **🏷️ Tags:** `wine-tags.html` prints 12 neck tags and 12 bag stickers, each with a join QR code. Colour runs past the cut line.
- End of game: final scores (winner picks a bottle to take home first), awards and the crowd favourite.
- Testing alone: **🤖 Add computer player** and **🧪 Demo bottles** in the lobby.
- The wines and Wine School notes live in `wine-data.js` (30 classic styles found in UK supermarkets, plus a glossary).

## Getting it on the TV
Step-by-step guides for each kind of TV (Chromecast, HDMI, Samsung, LG, Fire TV, Xbox, Apple TV, Android, Roku, Sky Glass):
https://jimmywilson1979-arch.github.io/buzz-in/?tvhelp

## How to run a game
1. On the laptop or Chromebook, open the link in Chrome and choose **This is the TV screen**.
2. Cast the tab to the TV (Chrome menu → Cast → Shield), or plug the laptop in with HDMI.
3. Press **Open the lobby**. Players scan the big QR code (or enter the 4-letter code).
4. The host scans the small QR code to get the controls on their phone.

## Rounds
General Knowledge, Kids' Corner (only players marked as a child can answer), Christmas Cracker,
Name That Tune (public-domain melodies played as generated notes), Emoji Films, Famous Lines,
True or False, Higher or Lower, Odd One Out, Closest Wins, Telly & Films, Music, Sport, Food & Drink,
Buzzer Round (after a buzz, the host can show the answer on the TV before marking it right or wrong; a wrong answer marked without showing the answer lets others steal for double), and the Anything Round (written by Claude,
needs an Anthropic API key saved on the TV device), and the Family Round.

## Family Round
Set it up on the phone you'll host with (home page → Set up the Family Round, or the host controls in the lobby).
Question types: Who's in the photo?, Guess the year (photo, closest wins), Question with choices, True or false.
Questions and photos stay on that phone and are sent to the TV over the live connection when you host.
Once played they're marked as used, so a second game skips the Family Round.

## Kids' game
Choose **Kids' game** under "Who's playing" in the lobby (TV or host phone). Every round is just for
the kids: only phones ticked "A child is playing" can answer, and only kids appear on the scoreboard.
Grown-ups can join to watch along, or just host. It defaults to a 30-second timer and has its own rounds:
Kids' Corner, Animal Antics, Christmas Elves, Nursery Rhyme Tunes, Cartoon Emojis, Kids' True or False,
Bigger or Smaller and Kids' Odd One Out.

## Christmas edition
Choose **🎄 Christmas edition** under "Edition" in the lobby (TV or host phone). Every round switches to
Christmas questions and the Christmas look comes on. It has its own round list, so the standard game's
questions aren't used up, and switching back to **Standard** brings your normal rounds back.

Default six rounds: Christmas Cracker, Festive Films (emojis), Carol Tunes (public-domain carols),
Christmas by Numbers (closest wins), Christmas Traditions (true or false) and a Christmas Buzzer Round.
Also available: Christmas Elves (kids only), Christmas Telly & Tunes, Festive Odd One Out, the Anything Round
and the Family Round.

Choose **Kids' game** as well for Christmas rounds just for the kids: Christmas Elves, Christmas Tunes,
Christmas Cartoon Emojis, Christmas True or False and Christmas Odd One Out.

## 🎨 Showtime look
Buzz In now looks like a TV game-show studio: sweeping spotlights, a shiny stage floor, a marquee of chasing light bulbs
around the logo and each round title, glossy answer buttons, a glowing timer, and lit-up score bars and podium.
In the Christmas edition the lights turn red, green and gold, a garland of twinkling lights hangs across the top and
presents sit on the stage. Switch back to the original look with **🎨 Showtime / Classic** in the lobby (under the
host QR code) or press **L** on the TV. The choice is remembered on that screen. All of it lives in `showtime.css`.

**Round title cards:** in the Showtime look each round opens with its own painted card on the TV, with the round number and name written in the middle (General Knowledge, Name That Tune, Famous Lines, Animal Antics, Carol Tunes and so on, 24 in all). Kids' and Christmas versions of a round share the matching card. The pictures are in `img/rounds/`, and the full set is in the [art library](https://jimmywilson1979-arch.github.io/art-library/) (`buzz-in/rounds/`). A round with no card keeps the marquee title.

## Extras
- One Joker per player to double their points on a round.
- Original background music, drumroll reveals and a winner's fanfare. Music and volume on the host phone.
- End-of-game awards: Fastest Finger, Best Guesser, So Close, Buzzer Champ, Joker Genius.
- Christmas look with falling snow (automatic in December, or pick it in the lobby).

Used questions are remembered on the TV device so replays get fresh ones.
Live sync runs over Supabase Realtime (broadcast only, nothing stored).

## 📱 Getting back in (every game)
Every TV screen (Buzz In, Doodle Gallery, Tap That Tune and Party) has a **📱 Join QR** button in the bottom-left corner. It shows a big QR code and the 4-letter code so anyone can scan in mid-game. If someone dropped out, they join again with the **same name** and get their old place back, with their score and turn. A new player only takes over a name if that player has been offline for 15 seconds or more, so two people with the same name won't swap places. The shared code is in `rejoin.js`.

## Doodle Gallery (drawing game)
**Play:** https://jimmywilson1979-arch.github.io/buzz-in/draw.html

Same set-up as Buzz In: the TV screen opens the lobby, phones scan the QR code to join.
Each player takes a turn to draw on their phone; the drawing appears live in a gold picture frame on the TV.
- **Guessing:** Type answers (marked automatically, close guesses get "So close!", letter hints appear as time runs down)
  or Buzz in (first to buzz says it out loud and the artist taps right or wrong).
- **Kids:** players who tick "A child is playing" pick a picture to draw (no reading needed) and guess by tapping one of four pictures.
- **Kids only:** only kids draw and guess, grown-ups watch.
- The first player to join is the host (settings, start, skip). The TV can also skip a drawing.
- End of game: The Exhibition, every drawing framed with a plaque. Click one on the TV to save it as a framed print.
- **🎨 Gallery look:** the TV is an art gallery, with damask wallpaper, wood panelling, a picture rail, carved gold corners on every frame,
  a brass picture light over the drawing and a velvet rope on brass posts. Switch back with **🎨 Gallery / Classic** in the lobby
  or press **L** on the TV (the same setting as Buzz In's Showtime look).
- **🖼️ Picture frames** (Picture frame in the lobby, Gallery look): eight painted frames, Gold, Wooden, Crayon, Holly, Silver, Seaside, Jungle and Space. **🎲 Mix** (the default) gives each drawing a different frame, or always Holly in the Christmas edition. Pick one to use it for every picture, or **Classic** for the original gold frame. Each drawing keeps its frame in The Exhibition and on the saved print. The frames are in `img/frames/`, and the full set (with see-through PNGs and `frames.json`) is in the [art library](https://jimmywilson1979-arch.github.io/art-library/) (`buzz-in/frames/`).
- **🎄 Christmas edition** (Edition in the lobby, on automatically in December): Christmas words and pictures for grown-ups and kids, falling snow, a bow on the frame, and prints dated "Christmas".
- Installs as its own home-screen app with its own icon (`manifest-draw.webmanifest`, `draw-icon-*.png`, `draw-og.jpg` for link previews).

## Tap That Tune (piano game)
**Play:** https://jimmywilson1979-arch.github.io/buzz-in/piano.html

Same set-up as Buzz In and Doodle Gallery. On their turn, a player's phone becomes a two-octave piano (shown sideways,
and turned round for you if the phone is upright). The notes play through the TV, and everyone else guesses the song.
- **Note guide:** Glowing keys (the next key lights up) or Note letters (the tune shown as letters, colour-coded by octave).
  Kids always start on glowing keys and can switch to letters on their phone. A strip above the keys shows the rhythm.
- **⏱ Tempo guide:** the next key only lights up when it's time to play it, so following the lights keeps you in time.
  The key you're holding shows a green bar that runs down for as long as the note lasts, and the strip above the keys
  fills it in too (longer bars = longer notes). Let go of a long note too early and it says "Hold that one longer".
  **👀 Show me** (left of the strip) has a light pulsing to the song's beat with Slow / Steady / Quick; tap it and the next
  few keys light up in yellow in the right rhythm, silently, with the rhythm tapped out on the phone's vibration
  (Android), so only the pianist knows.
- **Songs:** Built-in tunes (52 out-of-copyright songs: nursery rhymes, carols, folk, anthems and classical), From memory
  (the pianist gets only a song title, such as "Mr Brightside", and works it out by ear; no melody is stored),
  ⭐ Our songs (made in My songs, below), or 🎲 Mix of all.
- **🎼 My songs (song maker):** in the lobby on any phone. Play a tune on the sideways piano (the timing is recorded),
  undo, clear or play it back, then name it and pick a picture. Songs are saved on that phone and sent to the TV when it
  joins, so they come up in ⭐ Our songs and Mix, with glowing keys for whoever plays them. Made-up tunes, or songs you know.
  Or **📝 Type or paste notes**: letters with spaces (`E D C D E E E:2`), sharps/flats (`F#`, `Bb`), `:2`/`:0.5` for
  longer/shorter, `R` for a rest, a number for the octave (`C5`; plain letters are the middle octave), with a speed
  choice and a Listen button before saving. Bar lines, commas and dashes are ignored.
- **Guessing:** Type answers (marked automatically, close guesses get "So close!", letter hints as time runs down) or Buzz in.
  Kids guess by tapping one of four song pictures. Kids only mode works as in Doodle Gallery.
- Sound comes from the TV (click once to switch it on). Notes are scheduled a fraction of a second after they arrive so the
  rhythm survives the internet. The pianist can also turn sound on for their own phone.
- At the reveal the TV plays the real tune (built-in songs). End of game: The Concert, press ▶ to hear any performance again.
- **🎄 Christmas edition:** carols and Christmas songs, with falling snow.

## Buzz In Party (party games)
**Play:** https://jimmywilson1979-arch.github.io/buzz-in/party.html

Same set-up as Buzz In: the TV screen opens the lobby, phones scan the QR code to join. Fourteen mini-games (pick which ones in the lobby) played in a row with an overall leaderboard
(10 / 7 / 5 / 4 / 3 / 2 points for 1st to 6th in each game):
- **🐧 Penguin Sumo** – joystick + DASH, push everyone off a shrinking ice floe. 3 rounds.
- **💪 Tug of War** – two auto-balanced teams tap as fast as they can. Best of 3 (uneven teams are evened out).
- **🤠 Quick Draw** – wait for green, tap fastest. Red decoys and early taps knock you out of the round. 5 rounds. Reaction time is measured on the phone itself, so the connection speed doesn't matter.
- **🥌 Curling** – swipe up to throw (speed = distance, angle = aim), tap SWEEP to carry it further. Closest stone wins.
- **⛵ Blow Boat Race** – blow into the phone's microphone (or shout) to fill your sail; tap-to-paddle if there's no mic.
- **🎣 Gone Fishing** – swipe to cast, wait for a real bite (striking on a nibble scares it off), tap HOOK, wind your finger round the reel and stop when the fish fights or the line snaps. 100 seconds, most points of fish wins. Golden carp are worth the most; old boots are worth nothing.
- **🃏 Play Your Cards Right** – higher or lower on your phone, 3 rows of 6 cards. Aces high, a pair beats everyone.
- **🐱 Copy Cat** – remember the colour sequence on the TV and tap it back on your phone; one more colour each round.
- **🎯 Darts** – flick to throw (power = height, angle = aim), 3 darts × 3 rounds, proper dartboard scoring.
- **🎳 Bowling** – everyone bowls on their own lane at once, 3 frames, strike/spare bonuses; kids get bumpers.
- **🏀 Basketball** – flick to shoot as often as you like for 45 seconds; 2 a basket, 3 for a swish; the hoop moves at the end.
- **❄️ Snowball Fight** – joystick + THROW, hit someone to freeze them, hide behind snow walls; most hits in 60 seconds.
- **🎁 Catch the Presents** – run left and right to catch presents from Santa's sleigh; gold +3, coal −2.
- **🏇 Derby Day** – 100 pretend coins each, back a horse at fractional odds, 3 races. Results are drawn fairly from the odds shown. Most coins wins.

**Aiming in the flick games** (Curling, Gone Fishing, Darts, Bowling, Basketball): the aim comes from the direction of the whole swipe, start to finish. Straight up aims at the middle (in Basketball, at the hoop from wherever you stand). While you swipe, a dotted line shows the aim on the phone and on the TV; how fast the flick is at the end sets the power. Misses come with a tip, such as "It went left. Angle your swipe a bit more to the right."

Lobby settings: which games, Standard / 🎄 Christmas theme, **🤖 Computer players** (Auto adds 2 robot opponents when one person is playing alone, or choose 0–3), and **Kids boost** (players who tick "a child is playing" get heavier penguins,
stronger taps, a head start in Quick Draw and help with curling power). The first player to join is the host (start, next, skip from their phone).
The end screen has the settings and Play again, no rejoining needed.
Controls use a direct Wi-Fi link between phone and laptop (WebRTC) when possible, falling back to the cloud.

## Files
- `index.html` – the game page (TV, phones, Family Round set-up, TV guide)
- `party.html` – Buzz In Party mini-games (self-contained), with `manifest-party.webmanifest` and `party-*` icons
- `draw.html` – Doodle Gallery drawing game (self-contained)
- `piano.html` – Tap That Tune piano game (self-contained), with `manifest-piano.webmanifest`, `piano-*` icons and `piano-og.jpg`
- `pad-test.html` – controller test: phones as joystick, air pointer or touchpad, with a cloud vs direct (WebRTC) ping comparison
- `admin.html` – owner admin page; installs as its own home-screen app ("BI Admin")
- `app.js`, `app.css` – shared code and styles for both pages. Bump the `?v=` on both pages when they change.
