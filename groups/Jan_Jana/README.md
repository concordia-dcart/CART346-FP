# Machine of the City || CART 346 OSaD | final composition, 10 minutes, 120 BPM, D minor | v6
**Group:** Jan & Jana
**Theme:** Machine of the city
**Members:** Jan Kruplewics, Jana Ammar

*All sections of this report were drafted by Jana Ammar & Yann Kruplewics and their notes, then summarised and structured by Anthropic’s Claude. Generative AI was used to assist with organization, grammar, clarity, and structure. All content was reviewed and verified by the author(s).*

Montreal's sounds (the street and its church bells, cars, bikes, car doors, a stove, kitchen machines, construction) and our own synths, turned into a 10-minute techno piece played by the room itself: the audience's phones and studio speakers, in four groups (A, B, C, D), through the IGR ensemble app. This is a guide of everything in the piece, from where each sound started to the file the score plays: credits, the tools and instruments, how our own sounds were synthesized and edited, every one of the 36 final sounds, and every recording we downloaded (with licences and links). Times are in the 10-minute score (CART346-FP/groups/Jan_Jana/score.json); A, B, C, D are the four groups.

## Process

The concept we imagined for the city machine is a techno-like song that uses sounds from the city, for example construction bangs as percussion. The idea was to create a 10-minute song that reflects a city atmosphere while still being rhythmic and musical. We were also inspired by the video game *Terraria*, where very different sounds transition over time as you discover the landscape.

Our sound sources came primarily from the Pixabay and Freesound sound libraries, alongside sounds we synthesized ourselves using a synthesizer (Akai Professional MPK Mini IV 25-Key). We also incorporated recordings of our own. Initially, our sound library consisted of approximately 20 sounds.

We then took these sounds in groups of 2 to 5 and synthesized new sounds by merging their tracks in Reaper and Ableton; while adding effects like EQ, reverb and delay. Some sounds were also made using Max. In the end, the sounds were imported into the app and placed on different parts of different tracks of the score, most of them multiple times.

Regarding the form, we used the same sounds on maximum 2 tracks at a time to give a more immersive and spatial experience overall. We faded some of the sounds in and out, especially at the beginning and the end, and to make smoother transitions between sounds.

## Files

- CART346-FP/groups/Jan_Jana/audio/: the 36 sounds.
- CART346-FP/groups/Jan_Jana/score.json: the score.
- CART346-FP/groups/Jan_Jana/README.md: every sound, what it's made from and how; notes, changes, and bookkeeping; sources & licences, credits.

## The plan after Initial Demo

### Time and key

- **Tempo 120 BPM.** Metropolis was made at 120 BPM, and spikey at 62.3 BPM (close to half of 120). At 120, one bar lasts exactly 2 s, so every even second in the score is a bar line. Phrases (4 bars) start on multiples of 8 s, and everything enters, changes or leaves on a bar line.
- **Key D minor.** Metropolis is in D minor. Spikey was in C♯ minor, so it's shifted up a semitone. The A-based sounds (bell-hit, bike bell) sit on A, the fifth of D. The bass uses only D and A overtones, the kitchen dings are retuned to notes of D minor, and the synth recordings were moved into D minor.
- **Everything on the grid.** The synth recordings were played freely over the click, so every note was quantized to the 120 BPM grid.

### Space: erasing between the lines

- **Few sounds on all four groups at once.** Most layers play on one or two groups and hand over around the room: the street from the edges (A, D), spikey from the middle (B, C), bells, bikes and cars on one group at a time, walking across the room.
- **The drops are in time everywhere, but not the same everywhere.** Two groups play the full beat and the other two only its kick; the tops join a phrase later. Drop 1 has the full beat at the edges, drop 2 flips it to the middle, the last drop puts it back at the edges.
- **Low end on two groups.** The bass always plays on two groups, so it doesn't pile up on the studio speakers.
- **Layers that are on all four groups lean.** Metropolis, the kitchen and the half-time beat are louder on one side or in the middle, and different layers lean different ways at the same time.

### Loudness and texture

- **A gentle start, the kitchen fullest, the drops held back, a long fade at the end.** Measured on the preview (studio speakers): morning −15.7 dB, commute −12.1, drop 1 −11.3, kitchen −9.8, drop 2 −11.4, breakdown −12.3, last drop −11.0, dawn −12.7, sunrise −14.2 then −17.3.
- **Beat and bells in the background.** The beat kit is soft (on phones every kick used to come through as a "BAM"), and the bells and bike bells are well below the pads.
- **Synths fade.** Every synth clip fades in over 10–16 s and out over 10 s.
- **Every reverb on.** All bell-hits are the reverbed one, and the one-shots share one hall.

### Ensemble moves

- **Unison:** the drops at 2:08, 4:48 and 6:40, the whole room in time.
- **Drift inside groups:** metropolis A plays at ratio 1.002, and the kitchen's second voice at 0.7492 (a fourth lower and slower: 3 against 4).
- **Drift across groups:** spread at 3:16 and 6:08 lets the groups slide apart, then snap back at the next section.
- **Crossfades:** between the pads, from the street to metropolis, from the last drop into the dawn, from the city into Yann's synths in the sunrise.
- **Movement across groups:** bike bells, bikes, cars, bells and wind walking A -> D (and the wind back D -> A).
- **One-shots:** bells, passes, builds and the door slam.

## Tools and instruments

| Tool | Used for |
| --- | --- |
| Ableton Live 12 (12.4) | playing and recording every synth part as MIDI, editing, effects, exporting |
| Akai Professional Studio Instrument Collection (AU plug-in) | every synth: the instruments AIR Jura, Fabric XL, OPx-4, Solina, Vintage Memorymoog, Hype and Mini D, Moog Mariana and WayOutWare Odyssey, with their factory presets (named below) |
| Ableton Reverb and Delay (preset Dotted Eighth Note) | the reverb and delay sends on spikey and SoulsBottle |
| Max (Cycling '74) | the FM synth: C08-02-FM (from the course), extended in C10/C10-fm.maxpat; the presentation patch MOC-demo-v1.maxpat |
| IGR ensemble app (course) | playing the score on phones and speakers, four groups |
| Claude (Anthropic) | helped with tracking and writing progress, the documentation and reviewing of the score versions; used also with Ableton to figure out the interface, and finding the specific settings necessary to achieve our goals – working from Jana's direction, notes and listening. No AI was used for any of the creative processes, just used as assistance to navigate and pin point issues. |

## How our own sounds were made

### metropolis, spikey, SoulsBottle and the FM sounds

| Sound | Instrument and preset | Played | Edited and exported | In the piece |
| --- | --- | --- | --- | --- |
| metropolis | AIR Jura, 0015 Arp Poly – Metropolis: an arpeggiated polysynth; the arpeggio gives it its pulse | one take at 120 BPM, 407 notes, D2–F♯5, dry | cut into six sections with three stretches taken out, joined into 190 s; syth-jana/metropolis.aif | MOC-02, 03, 04: three 26 s stretches made into 24 s loops. It's in D minor, which is why the whole piece is |
| spikey | Moog Mariana, Burrrble | 62.3 BPM, 288 notes, C♯3–E4, in C♯ minor | doubled on two tracks with different reverb and dotted-eighth delay sends; syth-jana/spikey.aif, 249.6 s | MOC-05: up 1 semitone into D minor, each chord cycle stretched to 8 s |
| SoulsBottle | AIR Fabric XL, 2000 FX – Souls In A Bottle | 120.2 BPM, 124 notes, A♯3–D♯4 | turned up 6 dB, reverb and delay sends at −7 dB; syth-jana/SoulsBottle.aif, a 2 s beating drone | the grain inside MOC-06 bass, filtered to D and A |
| FM bell and metro call | Max: C08-02-FM from the course (a carrier oscillator wobbled by a modulator at carrier × harmonicity), extended in C10/C10-fm.maxpat | sequenced in Max in the C10 study the city clocks in (160 BPM): a bell on A5, a hum on A2, the metro call 220 -> 440 -> 660 Hz, a bike bell on A6 | five sounds in C10/: S01 bellhit, S02 streetbeat, S03 hum, S04 departure, S05 streetbells | the FM bell in MOC-13, the metro call in MOC-14 (now on D), S02's beat patterns in MOC-07 to 10, S05's processing in MOC-01. The hum and the FM bike bell were replaced by metropolis and Irhouen's bike bell |

The C10 study also started the music theory of the piece: one note centre so unrelated sounds agree, bars landing on whole seconds, phrases of 4, 8 and 16 bars, the additive broken rhythm, slow drifts between groups.

### The synth recordings (Jana & Yann)

All played as MIDI over a 120 BPM click in Ableton Live 12, dry (no sends), one take after another along each set's timeline. The sets weren't edited: they were copied into abelton/MOC copies/ and each track was exported from the copy.

| Sound | Instrument and preset | Played | In the piece |
| --- | --- | --- | --- |
| synth, track 1 | AIR Solina, 000 Back To The 80s | 101 notes, F♯3–A4, in E major | MOC-32, 33 (bright) |
| synth, track 2 | AIR Vintage Memorymoog, 038 Bass – Azid | 136 notes, F♯3–A4, in E major | MOC-30, 31 (warm) |
| synth, track 3 | AIR Fabric XL, 1041 Synth Bass Drone – Dirty Brass | 251 notes, B4–E6, in E major | MOC-34, 35 (high) |
| synth, track 4 | AIR Hype, 0685 Pad Warm – Bend Voice String | 358 notes, F2–G♯4, in E major, then B♭ minor from 34 s | MOC-36, 38 (wide) |
| synth, track 7 | AIR Hype, 0382 Bells – Bellish Vox Pad | 1,925 notes, A♯2–F♯4, in three takes, in B♭ minor | MOC-42, 43 (line) |
| synth Copy, track 1 | AIR Jura, 0015 Arp Poly – Metropolis (metropolis's patch) | 506 notes, D♯2–F♯4, in B♭ minor | MOC-44 (low) |
| composure, track 1 | AIR OPx-4 (FM), 0074 Atmos – Composure | 60 notes, F♯3–A♯4, on the black keys | MOC-48 (composure) |

Recorded but not in the final piece: synth tracks 5 (Fabric XL, 2000 FX – Souls In A Bottle), 6 (Fabric XL, 0774 Pads Warm – Heavenly) and 8 (WayOutWare Odyssey, 109 Synths – Jumping Synth), and synth Copy track 2 (Fabric XL, Souls In A Bottle).

## The 36 sounds

36 files, all mono WAV, 44.1 kHz, 16-bit, 3–29 s, −17 LUFS-I, true peak −1 dBTP or lower.

| File | What it is | Made from | How it was made | Where it plays |
| --- | --- | --- | --- | --- |
| MOC-01-street | texture, 24 s loop | BoilingSand, Montreal street scene with bells | car-free stretches joined into a 12-bar loop, high-pass 200 Hz; dips 1 semitone and 2 dB on every 4-bar line. Church bells around G4–A4 | 0:00–1:44 A D (fades in over 16 s) · 6:24–9:56 A D |
| MOC-02-metro-a | pad, 24 s loop | metropolis, 2–28 s | 2 s crossfade loop, light saturation, high-pass 200 Hz. D minor (B♭, G minor, D minor chords) | 1:12–3:40 A B C D, louder towards D; played at ratio 1.002, so it drifts slightly ahead |
| MOC-03-metro-b | pad, 24 s loop | metropolis, 80–106 s | same | 3:32–4:56 A B C D, louder at the edges |
| MOC-04-metro-c | pad, 24 s loop | metropolis, 146–172 s (the bright part) | same | 4:48–7:28 A B C, louder towards A |
| MOC-05-spikey | pad, 24 s loop | spikey | up 1 semitone (C♯ minor -> D minor), stretched so each chord cycle is exactly 8 s (4 bars): D minor -> B dim -> G | 0:08–1:20 B C · 7:04–8:40 A D · 7:04–9:52 B C |
| MOC-06-bass | 4 s loop | SoulsBottle | rolling 16ths with octave jumps on D2/D3. The pitched core uses only overtones that are D or A, so it can't clash with D minor; SoulsBottle is run through filters tuned to D and A and mixed in as grain. Light saturation, top rolled off at 1.1 kHz | 2:08–3:34 B C · 4:48–6:26 A D · 6:40–7:18 B C (always two groups, so the low end doesn't pile up on the studio speakers) |
| MOC-07-beat-straight | full beat, 16 s loop | a soft sine kick with the cardoors1 thump (Kohnn's car door); the cardoors2 latch clap, the stove hats (FOSSarts), Irhouen's bike-bell dings | four on the floor, claps on 2 and 4, stove hats, a kick roll in bar 8, a ding every 4 bars | 2:08–2:56 A D · 4:48–5:20 B C · 6:40–7:12 A D (fades out group by group from 7:04) |
| MOC-07k-straight-kick | kick part, 16 s loop | a soft sine kick with the cardoors1 thump (Kohnn's car door) | MOC-07's kick and its low room only | 2:08–2:56 B C · 4:48–5:20 A D · 6:40–7:16 B C |
| MOC-07t-straight-top | top part, 16 s loop | the cardoors2 latch clap, the stove hats (FOSSarts), Irhouen's bike-bell dings | MOC-07's clap, hats and dings only | 2:24–2:56 B C · 5:04–5:20 A D (fading in over 8 s) |
| MOC-08-beat-bounce | full beat, 16 s loop | a soft sine kick with the cardoors1 thump (Kohnn's car door); the cardoors2 latch clap, the stove hats (FOSSarts), Irhouen's bike-bell dings | extra kicks off the beat, open hats pushed, a bike-bell ding every 2 bars | 2:56–3:34 A, 2:56–3:12 D · 5:20–5:52 B C |
| MOC-08k-bounce-kick | kick part, 16 s loop | a soft sine kick with the cardoors1 thump (Kohnn's car door) | MOC-08's kick and its low room only | 2:56–3:34 B, 2:56–3:12 C · 5:20–5:52 A D |
| MOC-09-beat-broken | full beat, 16 s loop | a soft sine kick with the cardoors1 thump (Kohnn's car door); the cardoors2 latch clap, the stove hats (FOSSarts); 150128's jackhammer | kicks in 3+3+3+3+2+2, the clap moved to beat 3½, a quiet jackhammer stutter (150128's recording) every 2 bars | 3:12–3:34 D · 5:52–6:26 B C |
| MOC-09k-broken-kick | kick part, 16 s loop | a soft sine kick with the cardoors1 thump (Kohnn's car door) | MOC-09's kick and its low room only | 3:12–3:34 C · 5:52–6:26 A D |
| MOC-10-beat-half | half-time beat, 8 s loop | a soft sine kick with the cardoors1 thump (Kohnn's car door); SecureSubset's footsteps, the cardoors2 latch clap, Irhouen's bike bell | one kick, SecureSubset's footsteps walking on 2-3-4, a big latch clap on 3, ring-ring | 1:04–1:56 A B, joined by C D at 1:20 · 3:48–4:36 A B C D, louder towards D |
| MOC-11-kitchen | melody, 8 s loop | two pitched clicks cut from Kohnn's car-door recording (the electrical ding and microwave ding clips), the stove clip (FOSSarts, turning on gas stove 1) | each ding retuned to a note: D6 F6 G6 A6 C7 E6 A5; stove clicks as a shaker | 3:32 A B C D (louder in the middle) · from 4:04 C D replay it a fourth lower and slower (ratio 0.7492: 3 against 4) · 5:36–5:56 A B |
| MOC-13-bellhit-verb | one-shot, 6 s | a soft kick, the FM bell on A4, puZZelZ's hard hat | the bell-hit (FM bell over a soft kick, with the hard-hat knock pitched down a fifth, low-passed and at under half its first level) in a 4 s hall, softer attack, darker reverb. Every bell-hit in the piece is this reverbed one | 0:32 B C (the first) · 0:40 A · 0:56 D · 2:48 D · 5:12 B · 5:28 D · 6:40 C · 7:44 B C · 9:46 B C (the last) |
| MOC-14-departure | build, 16 s | the stove clip and the cardoors2 latch clip, FM metro call, BoilingSand's street | the 8-bar build into a drop: a stove/latch roll speeding up (4, 8, 16, then 32 hits a bar), the FM metro call on D3, D4, A4, the street rushing up through a rising filter, the last beat silent. Version 4: the latch knocks 11 dB lower and darker | 1:52–2:08 B C · 4:32–4:48 B C |
| MOC-15-drift | riser, 4 s | Universfield's Microwave Timer (cardrifting is this timer's ding) | down 2 semitones to D7, through a hall, reversed: it swells up and stops dead on the drop | 2:04, 3:28, 4:44, 6:36, each on B C |
| MOC-16-carpass | gesture, 4 s | the carpassing clip (not matched to a download) | with a copy a fifth lower for body and a short tail | 1:04 A · 1:06 D · 1:28 B · 1:30 C · 3:04 C · 8:40 A · 9:00 D |
| MOC-17-bikepass | gesture, 4 s | the bikepassing clip (rsn267, bike passing by), Irhouen's bike bell | the bell rings as the bike arrives | 0:48 A · 0:52 D · 7:12 A -> 7:16 B -> 7:20 C -> 7:24 D (the bikes ride away) |
| MOC-18-doorslam | impulse, 4 s | a slice of flutie8211's muscle car driving left to right (cardoors3), Kohnn's car door (cardoors1), a soft kick | the drop hit. Version 3: darker (nothing above 3.2 kHz) and in the hall the one-shots share instead of its own big hall | 2:08 A D · 4:48 B C · 6:24 B C |
| MOC-19-bikebell | impulse, 3 s | the bikebell clip (Irhouen's Bike Bell) | as recorded: ring-ring on A6, which sits in D minor | 0:16 A · 0:26 D · 7:28 A B C D (louder at the edges) · 9:32 D · 9:38 A |
| MOC-20-construction | texture, 24 s loop | sbda, Construction Soundscape | saw, drill and hammer made distant: only 220 Hz–3.5 kHz kept, in the hall the one-shots share; 24 s loop | 0:48 C (fades in over 24 s) · 1:04 B · fades out 1:52–2:16 |
| MOC-21-wind | gesture, 16 s | synthesized | noise through a slowly moving band-pass filter, in gusts, swelling in and out | 5:20 A · 5:28 D · 6:24 D -> 6:26 C -> 6:28 B -> 6:30 A (blowing back across the room) · 8:52 B |
| MOC-30-synth-warm-a | synth phrase, 21.5 s | synth, track 2: AIR Vintage Memorymoog, 038 Bass – Azid; 0.0–21.5 s of the take | cut, moved +1 semitone into D minor, quantized | 3:32 A B · 3:40 C D · 7:52 A · 8:04 D |
| MOC-31-synth-warm-b | synth phrase, 25.2 s | synth, track 2: AIR Vintage Memorymoog, 038 Bass – Azid; 29.1–54.5 s of the take | cut, moved +1 semitone into D minor, quantized | 3:52 A B · 8:32 C |
| MOC-32-synth-bright-a | synth phrase, 24.3 s | synth, track 1: AIR Solina, 000 Back To The 80s; 0.0–24.3 s of the take | cut, moved +1 semitone into D minor, quantized | 4:00 C D · 8:48 A D |
| MOC-33-synth-bright-b | synth phrase, 20.4 s | synth, track 1: AIR Solina, 000 Back To The 80s; 26.0–46.4 s of the take | cut, moved +1 semitone into D minor, quantized | 9:24 B |
| MOC-34-synth-high-a | synth phrase, 26.0 s | synth, track 3: AIR Fabric XL, 1041 Synth Bass Drone – Dirty Brass; 0.0–26.0 s of the take | cut, moved +1 semitone into D minor, quantized | 4:16 A B |
| MOC-35-synth-high-b | synth phrase, 24.2 s | synth, track 3: AIR Fabric XL, 1041 Synth Bass Drone – Dirty Brass; 31.4–55.6 s of the take | cut, moved +1 semitone into D minor, quantized | 9:04 B C |
| MOC-36-synth-wide-a | synth phrase, 28.4 s | synth, track 4: AIR Hype, 0685 Pad Warm – Bend Voice String; 0.0–28.4 s of the take | cut, moved +1 semitone into D minor, quantized | 4:24 C D · 8:16 B |
| MOC-38-synth-wide-c | synth phrase, 28.6 s | synth, track 4: AIR Hype, 0685 Pad Warm – Bend Voice String; 55.9–84.5 s of the take | cut, moved +4 semitones into D minor (track 4 changes key at 34 s), quantized | 9:16 A D |
| MOC-42-synth-line-c | synth phrase, 26.7 s | synth, track 7: AIR Hype, 0382 Bells – Bellish Vox Pad; 124.0–150.7 s of the take | cut, moved +4 semitones into D minor, quantized | 5:04 C D |
| MOC-43-synth-line-d | synth phrase, 22.5 s | synth, track 7: AIR Hype, 0382 Bells – Bellish Vox Pad; 154.1–176.6 s of the take | cut, moved +4 semitones into D minor, quantized | 5:52 A B (fades out to 6:16) |
| MOC-44-synth-low-a | synth phrase, 25.7 s | synth Copy, track 1: AIR Jura, 0015 Arp Poly – Metropolis (metropolis's patch); 0.0–25.7 s of the take | cut, moved +4 semitones into D minor, quantized | 2:24 A B · 6:48 C D |
| MOC-48-composure-b | synth phrase, 27.8 s | composure, track 1: AIR OPx-4 (FM), 0074 Atmos – Composure; 35.0–62.7 s of the take | cut, moved −1 semitone into D minor, quantized | 5:36 C D |

### The beat kit

The kit: the kick's thump is the cardoors1 clip (Kohnn, car door opening and closing), the clap is the cardoors2 latch clip (cut from cardoors1), the hats are the stove clip (FOSSarts, turning on gas stove 1), the dings are Irhouen's bike bell.

### The synth clips

For each synth clip (MOC-30 to MOC-48):

1. **Cut** at a gap between notes, found from the MIDI, folded to mono, rumble below 110 Hz removed.
2. **Moved into D minor** with Rubber Band, same length: the E major parts up 1 semitone (F major has the same notes as D minor), the B♭ minor parts up 4, composure (black keys) down 1. Checked note by note against the MIDI: no notes outside D minor.
3. **Quantized**: the parts were played freely over the click, so every note was moved to the nearest 16th at 120 BPM (8ths for the slowest parts), as Ableton's Quantize does. Each clip keeps its speed and length.
4. In the score each one fades in over 10–16 s and out over 10 s, like the fade at 6:16.

## Found sounds

| Original sound | Author | Licence | Link | In which final sounds |
| --- | --- | --- | --- | --- |
| Montreal street scene with bells dec.wav | BoilingSand | CC BY 3.0 | https://freesound.org/people/BoilingSand/sounds/49599/ | MOC-01 street, MOC-14 departure |
| car door opening and closing | Kohnn | CC BY 4.0 | https://freesound.org/people/Kohnn/sounds/567469/ | the kick in MOC-07 to MOC-10 and in the kick parts MOC-07k, 08k, 09k; MOC-18 door slam; the two kitchen "dings" in MOC-11 (the clips electrical ding and microwave ding are both cut from this recording) |
| Construction Hard Hat Sounds.wav | puZZelZ | CC BY-NC 4.0 | https://freesound.org/people/puZZelZ/sounds/408887/ | MOC-13 bell-hit (the knock) |
| Construction Sounds (jackhammer) | 150128 | CC BY-NC 3.0 | https://freesound.org/people/150128/sounds/326646/ | MOC-09 broken beat (a quiet stutter) |
| Footsteps - Stone, Rock, Concrete, Cement | SecureSubset | CC0 | https://freesound.org/people/SecureSubset/sounds/813622/ | MOC-10 half-time beat |
| Construction Soundscape | sbda | CC0 | https://freesound.org/people/sbda/sounds/246171/ | MOC-20 construction |
| Bike Bell | Irhouen | Pixabay Content License | https://pixabay.com/fr/sound-effects/films-et-effets-sp%C3%A9ciaux-bike-bell-173588/ | MOC-19 bike bell; the dings and ring-ring in MOC-07, 07t, 08, 10 and 17 |
| muscle car driving left to right | flutie8211 | Pixabay Content License | https://pixabay.com/fr/sound-effects/films-et-effets-sp%C3%A9ciaux-muscle-car-driving-left-to-right-559148/ | MOC-18 door slam (the clip cardoors3 is this car going by) |
| Microwave Timer | Universfield | Pixabay Content License | https://pixabay.com/fr/sound-effects/m%C3%A9nage-microwave-timer-117077/ | MOC-15 drift (the clip cardrifting is this timer's ding, not a tire screech) |

### Licence notes

- **CC BY and CC BY-NC:** credit the author, which this file does. NC means non-commercial: fine for a class project and a performance, not for selling the track.
- **The Pixabay Content License is not a Creative Commons licence.** It allows free use and editing without attribution.

## The score file

///Jan_Jana/score.json: one line per event, each for a single group (A, B, C or D), so every group can have its own level. Each event has a time (at), the group, play or stop with the sound, and where needed level (0–1), ratio (playback speed), loop: false for one-shots and fade (seconds: fade in on a play, fade out on a stop). spread / glide events let the groups drift apart in speed and come back.

## The form of the score

| Time | Section | What happens |
| --- | --- | --- |
| 0:00 | I. Morning | the street fades in from the edges, spikey in the middle; bike bells on A then D; the first bell-hit (B C), echoes on A and D; bikes A then D; construction fades in on C |
| 1:04 | II. Commute | cars cross the room one group at a time; the half-time beat walks in from A B to C D; at 1:12 metropolis fades in over all four, louder towards D, as spikey leaves; the street goes; construction fades out; the build (departure) and the reversed ding from the middle |
| 2:08 | III. Drop 1 | door slam at the edges; full beat on A D, kick and bass on B C; the tops join on B C at 2:24 with low synth fading in on A B; 2:56 bounce, 3:12 broken on one side; the groups drift apart at 3:16 |
| 3:32 | IV. Kitchen + new sound | the kitchen melody over all four (fullest in the middle), metropolis b; synths fade in in turn (warm on A B, then C D, bright, high, wide); the half-time beat at 3:48; C D replay the kitchen slower and lower from 4:04; second build 4:32 |
| 4:48 | V. Night (drop 2) | flipped: full beat and door slam in the middle, kick and bass at the edges; bright metropolis on A B C; synth line on C D from 5:04; bounce at 5:20 with wind on A and D; the kitchen on A B and composure on C D at 5:36; broken at 5:52 with synth line on A B fading out to 6:16; drift apart at 6:08 |
| 6:24 | Breakdown | the beat stops; door slam in the middle, the street back at the edges, the wind blows back D -> A; reversed ding |
| 6:40 | VI. Last drop | full beat at the edges, kick and bass in the middle, one bell on C, metropolis and the street carry on; synth low synth fades in on C D at 6:48 |
| 7:04 | Dawn | the beat fades out group by group (A D, then B C), the bass and metropolis leave, spikey fades in over all four; bikes ride away A -> D; bike bells; a bell at 7:44 |
| 7:48 | Sunrise | synths come in from the back one at a time, each fading in (warm, wide, warm, bright, high, wide, bright), while spikey and the street thin out slowly; distant cars, wind and two far bike bells on top; the last bell at 9:46; silence by 9:56 |

| Section | A | B | C | D |
| --- | --- | --- | --- | --- |
| Morning 0:00 | street, bike bell, bell, bike | spikey, first bell | spikey, first bell, construction | street, bike bell, bike, bell |
| Commute 1:04 | street (until 1:44), half-time beat, car, metropolis | half-time beat, construction, car, metropolis, build, reversed ding | construction, half-time beat (1:20), car, metropolis, build, reversed ding | street (until 1:44), half-time beat (1:20), car, metropolis |
| Drop 1 2:08 | full beat, door slam, metropolis, low synth | kick -> kick + top, bass, metropolis, low synth, reversed ding | kick -> kick + top, bass, metropolis, car, reversed ding | full beat, door slam, metropolis, bell |
| Kitchen 3:32 | kitchen, metropolis b, half-time beat, warm / high synths | kitchen, metropolis b, half-time beat, warm / high synths, build | kitchen (slower from 4:04), metropolis b, half-time beat, warm / bright / wide synths, build | kitchen (slower from 4:04), metropolis b, half-time beat, warm / bright / wide synths |
| Drop 2 4:48 | kick (+ top), bass, metropolis c, wind, kitchen, line | full beat, door slam, metropolis c, kitchen, line, bell | full beat, door slam, metropolis c, line, composure | kick (+ top), bass, line, wind, composure, bell |
| Breakdown 6:24 | street, metropolis c, wind | door slam, metropolis c, wind, reversed ding | door slam, metropolis c, wind, reversed ding | street, wind |
| Last drop 6:40 | full beat, metropolis c, street | kick, bass, metropolis c | kick, bass, metropolis c, bell, low synth | full beat, street, low synth |
| Dawn 7:04 | street, spikey, bike, bike bell | spikey, bike, bike bell, bell | spikey, bike, bike bell, bell | street, spikey, bike, bike bell |
| Sunrise 7:48 | street, spikey (until 8:40), warm, bright, wide synths, car, bike bell | spikey, wide, high, bright synths, wind, last bell | spikey, warm, high synths, last bell | street, spikey (until 8:40), warm, bright, wide synths, car, bike bell |
