# schranz-live

Live-coded schranz / tekno production using [TidalCycles](https://tidalcycles.org/) and [SuperCollider](https://supercollider.github.io/) / [SuperDirt](https://codeberg.org/musikinformatik/SuperDirt), targeting 169–171 BPM material for club performance and studio production.

This repo doubles as environment documentation: a from-scratch setup guide, a Tidal/Haskell syntax reference, and a log of the machine-specific issues encountered getting a reliable low-latency Linux audio pipeline running. If you're setting up an equivalent rig, the [Environment Notes](#environment-notes--known-issues) section below will likely save you the most time.

## Stack

| Layer | Tool | Role |
|---|---|---|
| Pattern language | [TidalCycles](https://tidalcycles.org/) (Haskell library) | Written/live-coded patterns |
| Interpreter | GHC / GHCi via [GHCup](https://www.haskell.org/ghcup/) | Evaluates Tidal code |
| Editor | VS Code + `tidalcycles` extension | Sends code to GHCi, evaluation feedback |
| Audio engine | [SuperCollider](https://supercollider.github.io/) (`scsynth`) | Synthesis and sample playback |
| Bridge | [SuperDirt](https://codeberg.org/musikinformatik/SuperDirt) | Receives OSC from Tidal, triggers SuperCollider synths/samples |
| Audio backend | PipeWire (JACK-compatible) | Routes `scsynth`'s audio to hardware |

### Signal flow

```
VS Code (edit) → GHCi (Tidal pattern evaluated) → OSC → SuperDirt (in SuperCollider)
    → scsynth (synthesis) → PipeWire (JACK graph) → audio interface → monitors/PA
```

## Setup

Tested on a stock Ubuntu 24.04 install. Run top to bottom.

### 1. System dependencies

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl git build-essential libgmp-dev libffi-dev libncurses-dev
```

### 2. SuperCollider

SuperCollider does not publish a prebuilt `.deb` for Linux — install from the Ubuntu repo rather than building from source (the official source tarball works too, but is unnecessary for this use case):

```bash
sudo apt install -y supercollider supercollider-ide sc3-plugins
```

**Always launch via the `pw-jack` wrapper** — see [Environment Notes](#environment-notes--known-issues) for why this is required, not optional, on Ubuntu:

```bash
pw-jack scide
```

### 3. SuperDirt

Inside the SuperCollider IDE (`scide`), open a new scratch document (**File → New**), evaluate the following, and wait for it to finish downloading and compiling:

```supercollider
Quarks.install("SuperDirt");
```

Fully quit and relaunch `scide` afterward so the new classes load.

### 4. Haskell toolchain + Tidal

```bash
curl --proto '=https' --tlsv1.2 -sSf https://get-ghcup.haskell.org | sh
```

Accept the defaults (GHC + Cabal, add to `PATH`). Open a new terminal, then:

```bash
cabal update
cabal v1-install tidal
```

### 5. VS Code

Install the **TidalCycles** extension (publisher: `tidalcycles`). It sends the current line/block to GHCi on evaluation and highlights what was just run.

### 6. Low-latency audio (PipeWire)

```bash
sudo usermod -aG audio $USER   # log out/in or reboot to apply
```

```bash
mkdir -p ~/.config/pipewire/pipewire.conf.d
cat > ~/.config/pipewire/pipewire.conf.d/99-lowlatency.conf << 'EOF'
context.properties = {
    default.clock.rate = 48000
    default.clock.quantum = 128
    default.clock.min-quantum = 128
    default.clock.max-quantum = 1024
}
EOF
systemctl --user restart pipewire pipewire-pulse wireplumber
```

128 samples @ 48kHz ≈ 2.7ms. Raise `default.clock.quantum` to 256/512 if you get xruns — stability under a full performance-length run matters more than the theoretical minimum.

### 7. Audio routing

```bash
sudo apt install qpwgraph
```

In `pavucontrol` → **Configuration**, set the audio interface's profile to **Pro Audio** (see notes below for why). Boot the SuperCollider server:

```supercollider
s.options.numOutputBusChannels = 2;
s.boot;
```

In `qpwgraph`, patch `SuperCollider:out_1`/`out_2` to the interface's `playback_AUX0`/`AUX1`, then save the patch layout (or enable auto-connect) so it persists across reboots.

### 8. Verify the full chain

```supercollider
SuperDirt.start;
```

In a `.tidal` file in VS Code:

```haskell
d1 $ sound "bd sn bd sn"
```

`Ctrl+Enter` on that line. You should hear a kick/snare pattern through the audio interface. `hush` stops all patterns.

## Daily startup sequence

Order matters — most of the issues below come from skipping a step or re-running one out of order.

1. `pw-jack scide` → `s.options.numOutputBusChannels = 2; s.boot;` → wait for boot confirmation.
2. Evaluate `synths.scd` if custom SynthDefs are defined.
3. `SuperDirt.start;` — **exactly once.** If it needs restarting mid-session, `s.freeAll; s.reboot;` first, then start once.
4. Confirm the `qpwgraph` patch is intact (SuperCollider → interface main outs).
5. Open the `.tidal` file in VS Code, confirm the extension shows a connected GHCi session.
6. `setcps (bpm/60/4)` for the session's tempo.

## Environment Notes / Known Issues

Ubuntu 24.04 + Behringer UMC204HD specific. Worth reading in full before a fresh install on similar hardware.

**SuperCollider must be launched via `pw-jack`, not directly.** Ubuntu installs both `jackd2` (a standalone JACK daemon) and `pipewire-jack` (a plugin routing JACK clients through PipeWire) side by side, with no `update-alternatives` entry to pick between them — unlike Fedora/Arch. Launching plain `scide` risks it linking against `jackd2`, which spawns its own JACK server and silently grabs the laptop's built-in soundcard (`hw:0`) instead of routing through PipeWire to the interface. No error is raised; audio simply comes from the wrong device. `pw-jack scide` prioritizes PipeWire's JACK implementation via `LD_LIBRARY_PATH` and avoids this entirely.

**The UMC204HD has no plain stereo output profile.** Behringer's driver exposes the interface's main outs and headphone out together as one 4-channel block, so PipeWire labels it "Analog Surround 4.0" by default — there is no "Analog Stereo Output" option. Use the **Pro Audio** profile instead, which exposes all 4 channels raw and lets the application (SuperCollider) pick the correct 2 (`playback_AUX0`/`AUX1` = main outs) rather than forcing an incorrect surround interpretation.

**`ServerOptions.devices` fails on Linux by design.** SuperCollider's Linux builds use a JACK backend, where device selection by string (`s.options.device = "..."`) and the `ServerOptions.devices`/`.inDevices`/`.outDevices` class methods are unsupported — attempting to call them raises `ERROR: Primitive '_ListAudioDevices' failed`. Routing is done via a JACK patchbay (`qpwgraph`) instead of a device name.

**`SuperDirt.start;` must only be evaluated once per running server.** Running it a second time without an intervening reboot produces a wall of `FAILURE IN SERVER /g_new duplicate node ID` errors, since it tries to re-claim buses/node groups already allocated by the first call. Recovery: `s.freeAll;` then `s.reboot;`, wait for the reboot to complete, then start once.

## Language reference

### Haskell essentials for reading/writing Tidal

Tidal patterns are Haskell expressions, but only a handful of syntax patterns matter in practice:

```haskell
sound "bd sn"                    -- function application: no parens, no commas
d1 $ sound "bd sn"                -- $ : "everything to the right is one argument"
d1 $ sound "bd sn" # gain 1.2      -- # : combine pattern parameters (like chained .with() calls)
(# crush 4) . (# room 0.3)        -- . : function composition, right to left
```

The double-quoted strings (`"bd sn"`, `"<0 1>"`) are Tidal's own **mini-notation** — a pattern DSL embedded in Haskell syntax, not a Haskell string in the ordinary sense. In practice, day-to-day Tidal work is almost entirely mini-notation plus `$`, `#`, and function names — not general-purpose Haskell.

### Mini-notation

```haskell
"bd sn hh sn"          -- 4 steps per cycle
"bd ~ sn ~"             -- ~ = rest
"bd*2 sn"               -- *N = speed up within the step
"bd/2"                  -- /N = slow down across cycles
"bd [sn sn]"            -- [ ] = subdivide a step
"bd(3,8)"               -- Euclidean rhythm: 3 hits over 8 steps
"bd(3,8,2)"             -- rotated by 2
"<bd sn>"               -- alternate per cycle
"{bd sn, hh hh hh}"     -- polymeter: different lengths, shared pulse
"bd!3 sn"               -- ! = repeat previous element
```

### Pattern slots and effects

```haskell
d1 $ sound "bd*4"                          -- d1-d16 = independent pattern channels
d2 $ sound "~ cp"
d2 silence                                  -- stop one channel
hush                                        -- stop all

d1 $ sound "bd:3 sn:1"                      -- :N = sample index within a folder
d1 $ n "0 3 5 7" # sound "superpiano"        -- n = note/sample index

d1 $ every 4 (fast 2) $ sound "bd sn"        -- every Nth cycle, apply a transform
d1 $ sometimesBy 0.3 (# crush 4) $ sound "hh*8"
d1 $ jux rev $ sound "bd sn hh sn"           -- rev on one stereo side only

# lpf 800 / # hpf 200 / # resonance 0.4      -- filters
# room 0.3 / # crush 4 / # distort 0.4        -- reverb / bitcrush / distortion
```

### Tempo

Tidal thinks in cycles per second (cps), not BPM. One cycle = one bar (4 beats in 4/4):

```
cps = BPM / 60 / beats_per_cycle
```

```haskell
setcps (170/60/4)   -- 170 BPM, straight 4/4 ≈ 0.708 cps
```

| BPM | cps (4 beats/cycle) |
|---|---|
| 169 | 0.704 |
| 170 | 0.708 |
| 171 | 0.7125 |

### Custom SynthDefs

Sounds are designed in SuperCollider and registered as playable SuperDirt sources by name. Example kick:

```supercollider
SynthDef(\schranzKick, { |out, gain=1, pan=0, freq=55, decay=0.35, click=0.02|
    var env = EnvGen.kr(Env.perc(0.001, decay), doneAction: 2);
    var pitchEnv = EnvGen.kr(Env([freq*4, freq], [0.05]), doneAction: 0);
    var sig = SinOsc.ar(pitchEnv) * env;
    var clickSig = HPF.ar(WhiteNoise.ar, 2000) * EnvGen.kr(Env.perc(0.0001, click));
    sig = (sig + clickSig) * gain;
    Out.ar(out, Pan2.ar(sig, pan));
}).add;
```

```haskell
d1 $ s "schranzKick(5,8)" # gain 1.1
```

Custom SynthDefs live in `synths.scd`, evaluated once per session.

## Project structure

```
schranz-live/
├── synths.scd            # custom SuperCollider SynthDefs (kicks, basslines, stabs)
├── sets/                 # live-performance pattern files
│   └── set1.tidal
├── tracks/               # EP track patterns, arranged post-performance
├── README.md
└── .gitignore
```

## Roadmap

- [x] Environment setup — Tidal, SuperCollider, SuperDirt, low-latency PipeWire routing
- [x] Verified end-to-end signal chain (VS Code → Tidal → SuperDirt → audio interface)
- [ ] Custom SynthDef palette (kick, bassline, stabs) in `synths.scd`
- [ ] Full-length pattern set for live performance
- [ ] MIDI controller integration (Launchpad, MiniLab) for performance control
- [ ] Hardware synth integration (Electribe, TX81Z) via MIDI out
- [ ] EP recording and mixdown

