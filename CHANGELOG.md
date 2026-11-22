# What changed in each version

The three newest versions are in [README.md](README.md#whats-new); each release moves the oldest of them here.

### 0.5.17: bigger game messages, and no silent refusals

- **A game can send Koetama up to 256 KB at once** (was 64 KB). Games with several AI characters send long
  descriptions of them, and four characters were already over the old limit.
- **A message that's too big is now reported** in Koetama's log, with its size. Before, it was refused without a
  word, and the characters it carried simply never answered.

### 0.5.16: fewer wasted requests for AI characters

- **A game can end a character's turn with its action.** When a character starts something long ("gather 6 grass"),
  the game can mark the action's result as final, and Koetama no longer asks the model to say something more about
  it. That second request was usually empty words, and it cost tokens from your monthly limit. In a test with three
  village characters, about half of all requests were such follow-ups.
- **A cap on requests per turn:** a game can say how many times a character may go back to the model in one turn.
- **Fixed: a character that once said nothing stopped answering.** If the model's reply had no words and no action,
  DeepSeek refused every later request for that character for the rest of the session.
- **For mod makers:** `agent_results`' `"final": true`, agents' `max_rounds` (1 to 16), and `tokens_in`,
  `tokens_out` and `tokens_cached` on each reply; the hello names `agent_final` when they're available. PROTOCOL.md,
  "Large language models: agents".

### 0.5.15: more room for AI characters

- **A game's characters can have up to 32 actions** (functions), up from 16, so a mod can give them more to do:
  trading, giving items, judging what they meet.
- **For mod makers:** when the language model is on, the hello has `"agent_functions": 32`. Without it (Koetama
  0.5.14 and older) the limit is 16, and an agent with more is left out, so send more than 16 only when the hello
  says so. PROTOCOL.md, "Large language models: agents".

### 0.5.14: characters that choose when to answer

- **A game's characters can listen to everything said near them** and answer only what concerns them. A mod gives
  a character a few things to look for ("is it about the dog?", "treats or the ball?", "is someone in danger?"). A
  very short request to the language model rates what was said on each, and the mod decides from those scores and
  what it knows of the game whether the character answers. What it lets pass is still remembered, so the character
  knows what went on when it does speak.
- **The second request is cheap:** the rating request is the reply's own request with one question added, so when
  the character does answer, your provider has most of it cached already (DeepSeek and OpenAI by themselves,
  Anthropic through a cache mark Koetama adds).
- **No thinking:** the language model answers straight away instead of thinking first (DeepSeek thought by default),
  and no model's thinking ever reaches a game mod, whatever the server.
- **For mod makers:** agents' `criteria`, `to_agent`'s `context` (an event that is only for the agent to know),
  `agent_scores`, the feed's `agent_decisions`, `agent_reply`'s `skipped`, and `agent_scores` in the hello's features:
  PROTOCOL.md, "Large language models: agents", "Scores".

### 0.5.13: cards that fold and switch

- **Every card folds:** click its title to fold or unfold it. Koetama remembers which cards you folded.
- **A clear on/off switch on each card:**
  - **Voice chat** (was "Sound"): off, your voice isn't sent and other players' voices aren't played.
  - **Speech to text:** off, nothing you say is written and no speech model loads. Voice chat still hears your
    microphone.
  - **Translation:** off, your chosen language is kept for when you turn it back on.
  - **Large Language Models:** the switch lets the game's mod use your model (it was a checkbox).
- **No more cut-off text:** a long note (such as the quiet-microphone warning) or a long model row no longer makes
  the cards wider than the window. The speech model list now shows each model's languages on a small line under
  its name.

### 0.5.12: language model limits in tokens

- **Limit by tokens, not dollars.** The Large Language Models card now sets how many tokens in and out the mod may use
  each month (5 million in and 500,000 out by default), and shows this month's use: "267,106 in, 9,800 out". These
  are the same counts as on your provider's usage page. Koetama's dollar estimates could be far off (once about 90
  times too high), so they're gone, and Koetama no longer downloads a price list.
- **Reset** sets this month's count back to zero.
- **Streamed replies are counted exactly** with DeepSeek and OpenRouter too, not estimated from their length.
- **For mod makers:** `agent_status` now has `tokens_in`, `tokens_out`, `limit_in` and `limit_out` instead of `spent`
  and `budget`. The `budget` state and error mean the month's tokens are used up.

### 0.5.11: language model fixes

- **A model's short name finds its price:** "deepseek-flash" at DeepSeek's address is now priced as DeepSeek's newest
  Flash model. Before, it counted at the $3 / $15 fallback, so the budget ran out about 30 times too early.
- **A new model starts clean:** switching the API, address, model or key clears the last model's error from the
  status.
- **Long errors wrap:** the status says "failed", and the reason shows in full underneath.
- **Clearer price row:** Koetama only reads prices from OpenRouter's public list. Your requests go to the address you
  set, with your key.

### 0.5.10: game characters that talk

- **Large language models for game mods.** A host can let a game mod use a large language model, so its characters
  (or anything else the mod wants, like a director that plans the next wave) answer what players say, by voice or
  typed, and act in the game through functions the mod checks. Open the new **Large Language Models** card, pick the
  API (OpenAI-compatible, which covers OpenAI, DeepSeek, OpenRouter and others, or Anthropic), the model and your key,
  set a monthly budget, and tick "Let the ... mod use my language model". It's off unless you turn it on, for each
  game, and only the host needs it. **Try it** sends the model a message and shows the answer.
- **Your key stays on your PC,** sealed by Windows, and goes only to the API you chose. What a mod sends goes to that
  service with your key and costs you: Koetama counts the cost with OpenRouter's public price list and stops at your
  budget.
- **Updates are checked at start, and you see it:** "You have the latest version." (or the update) shows by itself, so
  there's no need to click.
- **For mod makers:** agents, their lines, function calls and replies (streamed word by word if you like) are in
  PROTOCOL.md, "Large language models: agents", with a how-to in docs/agents-guide.md.

### 0.5.9: louder voices

- **Voices are louder.** Players heard each other too quietly next to a game. Koetama now evens every microphone out
  to a louder level (-14 dBFS, was -20), and a voice right in front of you is no longer played 3 dB under its level:
  about 6 dB louder in all.
- **Quiet microphones are raised all the way** (up to +40 dB, was +30). A very quiet microphone's speech used to be
  taken for silence and not raised at all. If yours is that quiet, the window now says so and where to turn it up.
- **Mic boost does what it says:** it now makes your voice louder than everyone else's (up to +10 dB). Before, it came
  before the automatic gain, which mostly took it back.
- **The microphone test sounds like the real thing:** it no longer raises the noise in your room between words.
- **For developers:** `tools/mic_levels.py` and `cargo run -p kd-voice --example mic_check` measure a real
  microphone's levels; a very quiet simulated microphone (`--sim-mic very-quiet`) is in the tests.

### 0.5.8: your models, in plain sight

- **See what's in memory and what's on disk.** The Speech to text and Translation cards now list every model the
  same way: whether it's in memory, on disk or not downloaded yet, and its size, with totals at the top ("about 680
  MB in memory · 1.2 GB on disk"). Translation models you downloaded before are listed too, not only the ones in use
  this session.
- **Free memory and delete, per model.** "Free memory" lets go of a model now; it loads again the next time it's
  needed. The bin deletes its files to free disk space (after asking); it downloads again if it's needed later.
- **Game mod cards are easier to read:** the mod, "by" its author, then the game, each on its own line, and a
  community mod's bin is set apart from its mod page link.

### 0.5.7: noise suppression

- **Noise suppression for the voice you send.** A new "Noise suppression" setting under Mic boost takes typing, mouse
  clicks, fans and other room noise out of your voice before other players hear it:
  - **Standard** (the default) uses RNNoise: it takes out steady noise (fans, hum, a vacuum cleaner) and some keyboard
    clicks, for about half a percent of one core and 10 ms.
  - **Strong** uses DeepFilterNet 3: it takes out keyboard and mouse clicks too and keeps your voice natural, for about
    8-10 % of one core and 30 ms. Its model (8 MB) downloads the first time you pick it.
  - **Off** sends your microphone as it is.

  "Hear yourself" plays your voice with it, so you can compare. Speech to text still listens to your raw microphone:
  in our tests, fully cleaned audio helped it with typing but hurt it with steady noise like a fan.
- **The game list is tidier:** each game mod's author shows in its card, after the mod's name, and a community game
  mod's Remove button (a bin) sits on the same line, next to its mod page link.
- **For developers:** `--noise off|standard|strong` on the command line; the benchmarks behind these choices are in
  `docs/noise-suppression.md`.

### 0.5.6: every microphone heard

- **Headsets heard far too quietly: fixed.** Some headsets send their voice in two channels with one of them
  inverted. Koetama averaged the two and the voice cancelled itself out: a player could yell into the microphone and
  still be barely heard, though other games heard them fine. Koetama now averages a microphone's channels only when
  they carry the same signal, and otherwise uses the one with the voice. The log at the bottom of the window says what
  it does with your microphone, and shows its format when it opens.
- **Quiet and loud microphones evened out.** The automatic gain on the voice you send now raises a quiet microphone by
  up to 30 dB (was 18) and holds a clipping one back by up to 20 dB (was 6), so both come through within about 1.5 dB
  of a normal one (they were about 10 dB under and 9 dB over). It follows your voice over a second or two instead of
  each syllable, and is set from your first words. A normal microphone sounds as before; Mic boost is still there for
  one quieter than even that.
- 0.5.5 was not released on its own: its changes (below) come with this version.
- **For developers:** simulated microphones (`--sim-mic`, `--list-sim-mics`) and `--out-wav` on the command line;
  every kind of microphone is tested through the voice chat on every pull request; `tools/voice_e2e.py` runs two
  Koetamas voice to voice on one PC.

### 0.5.5: safer voice chat

- The game list shows who made each game mod.
- Safer voice chat: a changed Koetama can no longer make its voice heard across the whole map (a range beyond the
  game's farthest is ignored), and a web page can no longer talk to a game's connection on this PC.
- Games that send big requests over HTTP no longer get their data a second late.
- **For mod makers** (see [PROTOCOL.md](PROTOCOL.md)):
  - The feed's new **`max_range`**: the farthest any player's voice can reach in your game (your loudest mode's
    `far`). A range another player's Koetama announces beyond it is ignored. Without it the limit is the farthest
    `range` your feed gives, else 30, so a game whose players whisper and shout should send it. A hub passes the
    host's on to its players.
  - The **HTTP connector** answers `Expect: 100-continue` with `100 Continue` (libcurl sends it with any body over
    1 KB). A client that sends that header must accept the interim reply; nothing changes for one that doesn't.
  - The **socket connector** closes a connection that speaks HTTP (a request line or a `Host:` header): any web page
    can make the browser connect to 127.0.0.1. A mod sends JSON lines, so it is not affected.
  - A profile's **`author`** now shows in Koetama's window.

### 0.5.4: Proximity Comms

- Teardown's **Proximity Babble Chat** mod is now **Proximity Comms (Text and Voice Chat)**: the game list shows the
  new name (your choice of game is kept).
- The game list: a game mod's page is a link symbol right of its row.
- The update button no longer turns a see-through colour while the update downloads.

### 0.5.3: test your microphone

- **Test microphone**, under Microphone in the window: the microphone opens for 30 s with no game needed - watch the
  level bar and see what the speech to text makes of you. **Hear yourself** plays your voice back as the other players
  will hear it (with the automatic gain and Mic boost; use headphones). Nothing is sent anywhere.
- **Per-player volume** for games: a speaker's `volume` (0..2) in the feed scales that player's voice and their
  devices ([PROTOCOL.md](PROTOCOL.md)); Proximity Babble Chat uses it for its new per-player sliders.

### 0.5.2: live words keep up

- **Live words while you talk again.** After one slow moment (a game loading, say) Koetama read the line less and
  less often, up to every 4 s, for the rest of the session: words then showed up only after you finished. It now
  follows the average, speeds back up once the PC has room, and never waits more than 2 s.

### 0.5.1: louder quiet microphones

- **Quiet microphones fixed.** Many headset and USB mics are offered to Windows as two channels with the voice in only
  one; Koetama averaged them, which halved those voices. It now uses the channel that carries the voice.
- **Automatic gain** on the voice you send, as other games' voice chat has: quiet voices are raised toward a normal
  level, shouts held back, and a soft limiter keeps peaks clean. The new **Mic boost** slider (under Microphone) adds
  up to +20 dB on top.
- **Translate your own languages too:** the Translation card's new "Don't translate" row lists the languages you speak;
  untick one to have it translated like any other.
- **Korean, Japanese or Chinese speakers** who speak only one of them: SenseVoice is told that language instead of
  guessing, so lines no longer drift into another one.
- "Join a hosted game" only shows for games whose mod needs it.

### 0.5.0: translation, set once in Koetama

- **Translate chat into: one setting in Koetama's window**, the same in every game. Lines in the languages you
  speak are left alone; anything else is translated into the language you picked. Off until you choose one.
- **No pairs to set up.** The model for a language downloads the first time someone writes in it (or turn
  downloads off and use only what is on your PC). Up to four languages stay loaded at once.
- **Better on short lines.** Accented letters and common little words now decide what language a short line is in,
  so "¿Dónde estás?" is no longer taken for English, while "ok" and "gg" stay yours.
- **For mod makers:** games no longer send translation settings. They send the chat lines they show (`to_translate`)
  and may pause translation with `"translate": false`; `translations_status` says which language the player reads
  (`into`). See [PROTOCOL.md](PROTOCOL.md). Joined players in hosted games use their own setting.

### 0.4.0: translation, more games, walkie-talkies

- **Chat translation.** Lines in another language are translated on your own PC (Mozilla's offline models,
  downloaded the first time a language needs them), so you can read players you share no language with.
- **Built for more games.** One simple JSON API for every game, over a local socket, HTTP (for games whose mods can
  only make web requests) or files. Example mods for Valheim, Godot and Tabletop Simulator show how
  ([PROTOCOL.md](PROTOCOL.md)).
- **Positions instead of maths.** A game can give player positions and voice ranges; Koetama works out direction,
  loudness and who hears whom. Player ids can be Steam ids or names, and a shared `room_seed` makes the voice room.
- **Hosted games.** For games whose mods run only on the host, each player joins with a short code the game shows
  them, and their Koetama works through the host's.
- **Walkie-talkies, loudspeakers and PA systems.** A voice can also come out of devices, each with a realistic sound
  (static and squelch, a horn's ring, a hall's echo), and games choose their own effects: pitch, wobble, robot,
  echo, reverb and more.
- **For game screens.** Games are told who is talking, who is in the voice chat, and whether speech is ready.
- **Safer.** Updates must carry a signature from the release key; nobody can push a player out of a voice room by
  taking their number; join codes work once; plus the fixes from a full security audit.
- **Fixed:** on Windows, a voice connection could drop for a second at random.

### 0.3.1: Koetama

The app is now called **Koetama** (声魂, "voice spirit"). It was Kotodama ("word spirit"), a name other voice apps
already use.

- **Smoother voices.** Each voice starts playing with a small cushion, so a packet that arrives a little late no
  longer leaves a gap, and your voice is sent in smaller steps (20 ms instead of 50), so it leaves sooner.
- **Check for updates** says when it finds no releases at all, instead of "you have the latest version".

### 0.3.0: real voice chat

You can now hear the other players, not just their words. Your voice goes to the players close enough to hear you,
through a small relay server, encrypted end to end.

- **Real voices.** Koetama sends your voice (Opus, about 3 KB/s while you talk) to the players in range of your
  speaking mode, and plays theirs where they stand. Whispers reach only the players near you.
- **Push to talk.** Hold the game's talk key to talk (the Teardown mod: B, rebindable), or choose always on. The
  first syllable is not cut off, and a line ends a quarter second after you let go.
- **Voice rooms.** Each game session gets its own room and key, made by Koetama from your PC's secure random
  numbers. The host can choose the region the room lives in (Auto: near the first player to join).
- **Status for the game.** Koetama tells the game which feed versions it reads, so a mod can ask an outdated
  Koetama to update, and whether the voice server can be reached.
- **Uninstalling** asks whether to remove the downloaded speech models and your settings too (yes by default).
- **Self-test** now also sends a packet through the voice relay.

### 0.2.0: the Rust app

A rewrite of the whole app in Rust: a smaller download, no Python, and a window that works on any PC.

- **Languages I speak.** Tick the languages you speak; only their speech models load (about 0.9 GB of memory for
  one language). The list shows which languages are fully supported, in beta or experimental.
- **Game mod profiles.** Games connect through profile files anyone can write (files or a local socket), added from
  the window after a safety preview. Mods can use voices, speech to text, or both.
- **A smaller language detector:** 43 MB instead of 86, with the same results.
- **The Ember look:** a dark theme, the voice-wave icon, and an installer to match.

### 0.1.0: the first version

The first app, in Python, made for Teardown's Proximity Babble Chat mod: a window with a game picker, live words
while you talk and the finished line when you stop, word times so a player who walks up mid-sentence sees only what
they heard, test voices placed around you in the game, and a Windows installer with an updater.
