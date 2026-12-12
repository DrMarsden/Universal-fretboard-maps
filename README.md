# Fretboard Maps

**An app for learning the fretboard of any stringed instrument, up to ten strings, in any tuning: chords, double stops, full scales and tunes.**

**Open it: [drmarsden.github.io/Universal-fretboard-maps](https://drmarsden.github.io/Universal-fretboard-maps/)**

Fretboard Maps draws the neck of whatever instrument you set it to (guitar, bass, banjo, mandolin, bouzouki, ukulele, cavaquinho, charango, violin, a cigar box guitar, or something of your own) in any tuning, right- or left-handed, and puts names on what a player's hands already know. Fret a shape on the drawn neck and the page names it: the chord, its inversion, and what it does in the chosen key. Or start from the key and see every chord shape, every double stop on a pair of strings, and every scale and mode laid out on the neck, position by position. Paste a tune in ABC and step through it with every note named against the chord under it, double stops under the beats, and tab to copy. A drill tab tests note names, intervals, scale degrees and chords.

It is one self-contained HTML file. Nothing needs to be installed or run, and it works in any current desktop or tablet browser.

Built by Steve Marsden (Stephen F. Austin State University) with Claude. It is the universal sibling of [Tenor Fretboard Maps](https://github.com/DrMarsden/Tenor-Guitar-Maps) and [Banjo Fretboard Maps](https://github.com/DrMarsden/banjo-fretboard-maps), and a cousin of [Dulcimer Chord Maps](https://github.com/DrMarsden/dulcimer-maps). Those single-instrument apps stay where they are; this one is for everything else.

---

## Running it

Use the live copy at [drmarsden.github.io/Universal-fretboard-maps](https://drmarsden.github.io/Universal-fretboard-maps/), or open `index.html` in a browser. To host it elsewhere, place the file on any static web host, or turn on GitHub Pages for this repository (Settings → Pages → deploy from the `main` branch).

The page loads two typefaces from Google Fonts. Without a network connection it still works, with system fonts.

## The instrument

The neck starts as a guitar in standard tuning, **E2 A2 D3 G3 B3 E4**. Strings are numbered as players number them, the 1st being the treble-edge string, the one nearest the floor.

**Tuning**, at the top of the page, offers presets grouped by family:

| Family | Presets |
|---|---|
| Guitars | Standard, drop D, DADGAD, open G, open D, Nashville high-strung, seven-string, Russian seven-string, baritone, tenor (C G D A), Chicago tenor (D G B E), dobro or lap steel in open G, three- and four-string cigar box in open G |
| Basses | Four-, five- and six-string bass guitar |
| Banjos | Five-string in open G, double C, sawmill, standard C and open D; tenor (C G D A); Irish tenor (G D A E); plectrum |
| Mandolins and bouzoukis | Mandolin, mandola, octave mandolin, Irish bouzouki (G D A D), mandocello |
| Ukuleles | Re-entrant g C E A, low G, D tuning (a D F♯ B), baritone |
| Others | Cavaquinho, charango, Venezuelan cuatro, balalaika |
| Bowed, fretless | Violin, viola, cello, double bass |

Under **Instrument and display**, any preset can be made into anything else:

- **Each string** can be tuned up or down a half step or an octave at a time.
- **Strings can be added or removed** at the bass edge or the treble edge, from two strings to ten. A new string comes in a fourth beyond its neighbor, ready to be retuned.
- **Any string can be made short**, like a banjo's 5th, by giving it a peg at a fret from the 2nd to the 12th. A short string starts at its peg: its open note sits in the fret space just before the peg, it can be fretted only above the peg, and its frets are numbered by the neck's frets, as banjo tab numbers them. Short strings are named in lower case, as in tab. At least two strings stay full length.
- **The whole instrument** can be moved up or down a half step at a time, for instruments pitched lower or higher than usual, or a set tuned down.
- **Capo**, from the 1st to the 9th fret, with any short string assumed spiked or retuned up to match. Frets are counted from the capo, as tab counts them, and notes, chords and keys are named as they sound.

Re-entrant tunings, where a string on the bass side of the neck is tuned higher than its neighbor (the ukulele's high g, the banjo's drone, Nashville stringing, the charango and the cuatro), work throughout. The bass of a chord is the lowest note that sounds, wherever it is on the neck, and double-stop pairs are read lower string first by pitch.

Everything on the page follows the tuning, capo and pegs: note names, chord names and shapes, double stops, scales, tune placement, drills, and the double-stop reference card. Once a preset has been changed, the Tuning menu shows it as custom.

Also under **Instrument and display**:

- **Frets on the neck**, from 12 to 24. It starts at 22.
- **Handedness.** Left-handed mirrors the neck, with the nut on the right, and mirrors the chord boxes.
- **String order.** The 1st string on top, as in tab, or the bass edge on top, as the neck looks from the player's seat.
- **Hand reach for shapes**, 4 or 5 frets. Chord shapes, double stops and scale positions are all limited to it.
- **Every note name on the neck**, faintly, behind the dots.
- **Sound** on or off.

The neck's string spacing tightens as strings are added, so a seven- or eight-string neck still fits.

Dots can show note names or numbers. Numbers mean the chord tone in the chord views (1, 3, 5, ♭7, 9) and the scale degree in the scale views. Colors follow the note's role: red for the root, blue for the third, gold for the fifth, purple for the seventh, green for a second, fourth, sixth or ninth.

## Name it

Tap one fret per string, the way the shape is played. Tapping the same spot again mutes that string. The strip left of the nut is the open string; a short string's open spot is just before its peg. The page reads whatever is fretted:

- **One note**: its name and its degree in the key.
- **Two notes**: the interval, spelled properly, and every chord in the key that holds both notes, with the role each note plays in it.
- **Three or more notes**: the chord name with its bass note, the inversion, what it does in the key, and other names the same notes can go by.

What a chord does in the key is read in this order: a chord of the key (`vi7`); in a minor key, a chord from the harmonic minor (`V7`, `vii°7`); in a major key, a chord borrowed from the parallel minor (`♭VII`, `iv`); a secondary dominant (`V7/ii`); or outside the key (`♭III`).

Below the readout, the page lists the note on each string and its role, the interval between each pair of neighboring full-length strings with the fret difference that makes it, and, for a chord, the major keys it belongs to.

The page names 17 chord types: major, minor, seventh, major seventh, minor seventh, sixth, minor sixth, sus2, sus4, 7sus4, diminished, diminished seventh, half-diminished, augmented, add9, ninth and minor ninth.

## Chords

Pick a chord from the key's chords, as triads or sevenths, or pick any root and any of the 17 types. In a minor key the major V and the diminished vii° from the harmonic minor are offered too.

Every place the chord's notes fall is lit on the neck. Below, a strip of chord boxes shows every shape of the chord within the hand's reach, ordered up the neck. Each box is labeled with its frets on the full-length strings from the bass edge to the treble edge (`0 3 2 0 1 0` for an open C on guitar), its inversion, any tone it leaves out, and, on an instrument with a short string, whether that string rings. Tapping a box shows it on the neck and strums it.

A shape qualifies when:

- every sounding note is a chord tone;
- the chord's defining tones are present (the fifth may be left out, and a ninth chord may leave out its root);
- the fretted notes fit within the hand's reach;
- it can be fingered: four fretted notes at most, or a barre at the lowest fret with three more above it, and no barre where open strings ring;
- the sounding strings sit side by side, with no muted string between them;
- enough strings sound. On an instrument with four or fewer full-length strings, all of them; with more, all but two (so a guitar's `x x 0 2 3 2` D counts). **Add partial shapes** goes down to three sounding strings;
- open strings are used only when no fretted note is above the seventh fret.

**Short strings ring open** when their note is in the chord, and are skipped when it isn't. **Root in the bass only** narrows the list to root-position shapes.

## Double stops

Choose a pair of neighboring full-length strings, or a pair a string apart. Pairs are named by string number and read lower-tuned string first. Then choose one of two views:

- **Chord tones.** Every pair of the chosen chord's notes on the two strings within reach, and open strings against any note up to the seventh fret. They are grouped as thirds and tenths, sixths, fourths and fifths, octaves, and sevenths and seconds, and drawn on the neck as links colored by interval.
- **Harmonized scale.** Each note of the key's scale on the lower string of the pair, with the note a 3rd, 4th, 5th, 6th, octave or 10th above it on the upper string, wherever the two fit within reach. They run up the neck as a numbered series. Pairs where the chosen interval never fits are greyed out. **Play the run** plays them in order, and the step buttons walk through them.

A reference card spells out the rule: on strings a given distance apart, the upper note's fret against the lower note's fret fixes the interval anywhere on the neck. The card gives one row for each string distance in the current tuning.

Strings tuned to the same note, as on a balalaika's two E strings, make no pair.

## Scales

Twelve scales, each from the key's tonic: major, Dorian, Phrygian, Lydian, Mixolydian, natural minor, Locrian, harmonic minor, melodic minor (the rising form), major pentatonic, minor pentatonic and blues. Each shows its notes with degree numbers, its formula and its steps, and the modes say which major scale they share notes with.

The **position** slider boxes the scale into one hand position. Open position takes the open strings and the frets up to one beyond the hand's reach. Every other position starts at a fret and runs the hand's reach plus one, for a stretch. Notes outside the box dim. On an instrument tuned evenly, such as a mandolin in fifths or a bass in fourths, the card notes that every position holds the same pattern shifted; otherwise it lists the distances between neighboring strings, since the pattern changes shape where they change. **Play** plays the position, or, on the whole neck, two octaves up from the lowest tonic on the full-length strings.

## Tune

Paste a tune in [ABC notation](https://abcnotation.com/), the plain-text format The Session and most folk tune collections use, and step through it note by note. A paste with several tunes, each starting with `X:`, gives a list to choose from. Pasting replaces the tune you have; one tune is kept at a time. A traditional hornpipe, *Off To California*, is loaded to start.

**Octave.** Each preset knows how its music is written. Guitar, bass, banjo, tenor guitar, octave mandolin, bouzouki, mandocello, baritone ukulele and double bass music is written an octave above where it sounds, so the page reads a tune an octave down for those. Mandolin, mandola, ukulele, cavaquinho, charango, cuatro, balalaika, violin, viola and cello are read as written. A custom tuning is read an octave down if its lowest string is below C3. If the tune doesn't fit the neck that way, the page uses the octave that fits the most notes. The octave buttons override it.

**Where each note goes.** The page chooses a string and fret for every note, and a hand position (the fret under the index finger), by weighing the whole tune at once with a Viterbi search. It keeps the hand inside a box as wide as the reach setting, allows a one-fret stretch either way at a price, and charges for moving the hand, for crossing strings, and for one finger hopping between strings. An open string costs a little less than the same note fretted. The thumb reaches a short drone string from anywhere, so moving to it is charged as a single string crossing. The result is one reading of the melody, note by note. It does not write rolls, drop-thumb, crosspicking or bowings.

**Each note** is labeled with its name or its scale degree, and colored by its role in the chord under it. Notes outside the chord are gray, and the readout calls them passing notes or neighbor notes when they move that way. The readout also gives the bar and beat, the degree in the key, the chord with its numeral, and the string, fret and hand position.

**Chords** come from the chord symbols in the ABC. When a tune has none, the page suggests a chord for each half bar from the melody notes, choosing among the I, ii, iii, IV, V and vi chords of the key signature. Suggested chords are marked as suggested.

**Double stops on the beats.** For a melody note on a beat that is a chord tone, the page adds a chord tone on the next full-length string toward the bass (or the one past it, at a small cost), inside the hand's position or open, preferring a 3rd or 6th below, then a 4th or 5th, then an octave. Under a melody note on a short drone string, it looks on the 1st string, for a pinch.

**Nearest chord shape** outlines, in dashed rings, the shape of the current chord closest to where the hand is.

**Moving through it.** The buttons under the neck step a note or a bar at a time. **Play from here** plays at the chosen tempo, and tapping any note in the bars below jumps to it.

**Tab.** One line per string, 1st string on top, four bars to a line, with chord names above and the repeats written out. A short string's frets are numbered by the neck's frets. **Copy the tab** puts it on the clipboard.

While the Tune tab is open, the key at the top follows the tune.

The ABC reader is the one from Banjo and Tenor Fretboard Maps, which came from Dulcimer Chord Maps. It handles keys and modes, accidentals, note lengths, broken rhythm, tuplets, ties, rests, repeats and endings, pickup bars, chord symbols and collections of tunes. Grace notes, decorations and ornaments are skipped; where the music has a chord (`[GBd]`), the page takes its top note. Tunes written in more than one voice are not supported.

## Drill

Five drills, each over a chosen stretch of the neck (open to 5, 7 or 12, or the whole neck):

- **Name the note** at a marked spot.
- **Find the note**: tap every place a named note falls.
- **Name the double stop**: two marked spots on full-length strings, neighboring or a string apart. The answer explains the shape.
- **Name the degree** of a marked note in the key.
- **Name the chord**: a shape of one of the key's chords is shown and strummed.

Wrong answers are shown with the right one, and the page waits for **Next**. Right answers move on by themselves. Questions that were missed come up more often. On an instrument with no usable string pair or no chord shapes, those drills fall back to naming notes.

## Sound

Notes are synthesized as a plucked string (the Karplus–Strong method) in the browser, the same sound as Banjo Fretboard Maps, for every instrument. The pitch of each note is corrected with the playback rate, so the notes sit at equal temperament at A440.

## Known limits

- **Shapes are found by rule.** The page lists every shape that meets the rules above. It does not know which ones are the standard shapes, and some will be awkward for a given hand. On a guitar a common chord can have a hundred shapes.
- **Short strings in chord shapes are open or skipped.** Shapes that fret a short string are not listed.
- **Double stops use the full-length strings.** Pinches with a short string are not listed in the Double stops tab, though the Tune tab adds one under a melody note on a short string.
- **Double courses are single strings.** Mandolin, bouzouki, twelve-string and charango courses are drawn as one string each; octave strings in a course are not shown.
- **Frets are chromatic.** Diatonic fretting, as on an Appalachian dulcimer, and the extra frets of a saz or other microtonal instruments are not drawn. Fretless instruments are drawn with frets where the half steps fall.
- **On necks with an odd number of strings**, the single position dots sit on the middle string.
- **Seventeen chord types.** Other chords come out as "No standard name," or under a simpler name that fits the same notes.
- **Minor keys use the natural minor** for their chords and harmonized double stops, with the harmonic minor's V and vii° offered alongside.
- **Tune placement is one reading of the melody.** It is not an arrangement.
- **Suggested chords are suggestions.** Chord symbols in the ABC override them.
- **One tune at a time.** Keep your ABC somewhere else.
- **The sound is synthesized.** It is close enough to check notes and shapes by ear, but it is not a recorded instrument.
- **Phones.** The neck needs about 900 pixels of width, so on a phone or a tablet held upright it scrolls sideways.

## Technical notes

- Everything is in a single `index.html`: inline CSS and JavaScript, with no build step and no libraries.
- The music logic sits in its own script block, `<script id="core">`. It never touches the page, so it can be loaded and tested on its own, for instance in Node.
- Strings are numbered by where they lie on the neck, from the bass edge: 0 is the bass-edge string and `NS - 1` the 1st string. The tuning is the array `TUNE`, in MIDI note numbers (`[40, 45, 50, 55, 59, 64]` for a guitar), and `PEG` gives each string's peg fret, 0 for a full-length string. `NS`, `TUNE`, `PEG` and the string names `SN` are filled in place from the settings, with the capo added, so every function that reads them follows a retuning. Pitch order need not be string order, so anything that needs the bass or the next string down works from pitch, not from position.
- `PT(s, f)` gives the pitch of string `s` at fret `f`, and `fretOf(s, midi)` the reverse. Both know that a short string's frets are counted from the neck, and `okF(s, f)` says whether a fret exists on a string. `LONG()` lists the full-length strings.
- Chord shapes are searched one hand window at a time, with only the chord tones in each window, the open string and a mute as choices for each string, so the search stays quick on seven- and eight-string necks.
- Presets are a plain array, `PRESETS`, of name, family, string names, MIDI pitches, pegs and how the instrument's music is written. Adding an instrument is one line.
- Left-handed drawing renders the neck right-handed inside a mirrored SVG group and flips each label back in place.
- Each view has its own address (`#name-it`, `#chords`, `#double-stops`, `#scales`, `#tune`, `#drill`).
- The key, the settings (instrument, tuning, pegs, capo and handedness included) and the current tune's ABC are kept in `localStorage`, under a key of their own, so they don't touch the banjo or tenor apps' settings. Drill scores are not kept. The page works the same without storage.

## License

MIT. See [LICENSE](LICENSE).
