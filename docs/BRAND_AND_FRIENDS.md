# Shruti brand and little friends

Recorded: 2026-11-10.
Status: active direction. No Shruti artwork exists yet; the aKriti artwork is the style source.

Shruti is aKriti's sister brand. It keeps the same hand-drawn crayon style on warm cream paper, and changes the lead colour and the main character. The style reference files are in the aKriti repo under `images/aKriti assets context/`.

## 1. Logo

- **Wordmark:** "श्रु" in hand-lettered Devanagari, followed directly by "ti" in the hand-lettered Latin of the aKriti logo, as one word.
- **Why:** the word is itself code-mixed, which is what Shruti writes.
- **Colour:** deep purple `#5b3aa4`.
- **Mark:** a small crayon sound wave that begins as an ear-like curl, drawn the way the heart is drawn in the aKriti logo.
- **Check on every render:** in "श्रु" the र joins under श and the ु sits below. Image models often get this wrong. A vector logo is the safe master copy.

The public product name may still change because of the udgamlabs/shruti collision. The character stays Shruti whatever the product is called.

## 2. Colour and type

| Role | Value |
|---|---|
| Lead | deep purple `#5b3aa4` |
| Accents | sky blue `#62b9e8`, akriti red `#ff1022` |
| Paper | warm cream `#fff6df` |
| Ink | ink black `#181513` |
| Rest of the palette | bubblegum `#f7a7c8`, mustard `#f4c84a`, teal green `#1aa982` |
| Display type | Barriecito |
| Body type | Delius |
| Mono type | Delius mono |

## 3. Lines

- Tagline: "we turn spoken words into your kind of writing."
- Business card: "little sounds. honest ears."
- Social tile: "listening that shows its work"
- Footer: "made with care, colour, and human ears."
- Sample mono line: `Clip: 02:14  Status: heard  Words: 312  Sure: 96.4%`

## 4. Shruti the Listener (main character)

Based on Devansh's sister as a child. She must read as a different girl from Kriti at sticker size.

| Feature | Direction |
|---|---|
| Hair | dark and curly, two high pigtails, loose curls on the forehead (Kriti's are smooth puffs) |
| Bindi | one small dark dot |
| Pose | chin resting on one hand, head tilted, listening |
| Bangle | one, on the wrist |
| Dress | deep purple frock with warm cream panels |
| Expression | soft closed-mouth smile |
| Variants | hand cupped to ear, waving, pointing at a waveform, thinking with a question mark |

Use only childhood photos as reference, and only with her consent, since they go to an outside image service.

## 5. The seven friends and their jobs

Each friend is one part of the engine. They are different measurements, not voters.

| Friend | Looks like | Job |
|---|---|---|
| **Shruti** the Listener | the girl above | the recogniser, and the voice that says "I heard something odd. Wanna check?" |
| **Lehar** the Wave | a smiling blue squiggle with tiny arms | the incoming sound and its features |
| **Saans** the Breath | a soft cream cloud-puff with calm closed eyes | pauses and the end of speech |
| **Lipi** the Script | a two-sided tag, "अ" on one face and "a" on the other, flipping | Devanagari or Roman for each word, the user's way |
| **Naam** the Name-tag | a mustard luggage tag with a string and a heart | the user's own words in both scripts; decoy tests |
| **Ank** the Number | a green "७" with feet | numbers, dates, money, section numbers; digit-exact read-back |
| **Uljhan** the Fuzzy One | the same purple scribble as in aKriti | doubt: the second listen and review |

- Uljhan is shared with aKriti on purpose and is reused unchanged.
- **Goonj** the Echo, a pink speech bubble with a small mouth, joins when text-to-speech ships.

## 6. Workbench panel

- Left: "your voice", a wavy line with a few stretches highlighted.
- Right: "your words", lines of mixed Hindi and Roman text, one word wrapped in Uljhan's scribble with the note "not sure about this word?".
- Lipi flips beside one word.
- Shruti says "I heard something odd. Wanna check?"
- A green tick reads "heard right, says Naam".

## 7. Stickers

Ear, sound wave, microphone, speech bubble, "i heard this", play triangle, pause bars, the अ/a tag, a name tag, a "७", question mark, tick seal, scribble ball, heart, flower, "trusted ears" ribbon.

## 8. Making the artwork

The aKriti artwork was made with ChatGPT's image model, so use the same tool for the closest style match.

**Attach as references** (from `images/aKriti assets context/` in the aKriti repo):
1. `aKriti_Mini_Brand_Kit.png`
2. `Kriti_mascot_main_overview.png` and `kriti_character_variants_guide1.png`
3. One friend kit, for example `2_mascot_bindu_kit.png`
4. `Uljhan_mascot_overview.png`
5. Two or three clear childhood photos

**Ask for one image per request, in this order.**

Mascot:

```text
Using the attached aKriti character sheets as the exact style reference (hand-drawn crayon and coloured pencil on warm cream paper, thick wobbly outlines, flat fills with visible crayon texture, simple dot eyes, rosy cheeks), draw a new sister character named Shruti based on the attached childhood photos. Keep: dark curly hair in two high pigtails with loose curls on the forehead, a small bindi, one bangle, a soft closed-mouth smile and tilted head. Outfit: a deep purple (#5b3aa4) frock with warm cream panels. Main pose: chin resting on one hand, head tilted, listening. Make a character sheet like the Kriti one: main pose, then four variants (hand cupped to ear, waving, pointing at a waveform, thinking with a question mark). She must look clearly different from Kriti. Label: "Shruti the Listener".
```

Logo:

```text
Same crayon style. Logo wordmark: "श्रु" in hand-lettered Devanagari immediately followed by "ti" in the same hand-lettered Latin style as the aKriti logo, as one word, in deep purple #5b3aa4. Before the word, a small crayon sound wave that begins as an ear-like curl, drawn the way the heart is drawn in the aKriti logo. Wobbly crayon underline. Warm cream background, and a second version on transparent background.
```

Friends: one request each, with a friend kit attached and the description from §5.

Board:

```text
Mini brand kit board for "Shruti", sister brand of the attached aKriti board. Same hand-drawn crayon style on warm cream paper, same layout: logo top-left, colours and typography top, "our little friends" left, "shruti workbench" centre, stickers right, business card bottom-left, social tile bottom-right. Lead colour deep purple #5b3aa4 with sky blue and red accents. Use the attached Shruti mascot, logo and friends. Workbench: a waveform on the left turning into lines of mixed Hindi and Roman text on the right, one word wrapped in the purple scribble. Text: "we turn spoken words into your kind of writing." and "little sounds. honest ears." Footer: "made with care, colour, and human ears."
```

## 9. Sister brands

| Project | Lead colour | Main character | Friends |
|---|---|---|---|
| aKriti | red | Kriti the Seer | Bindu, Rekha, Kagaz, Uljhan, Mohar, Phoolu |
| Shruti | purple | Shruti the Listener | Lehar, Saans, Lipi, Naam, Ank, Uljhan |
| Vinti | not chosen | Vinti the Asker | Tula, Paasa, Ghadi, Bahi, Pratyaksh, Kasauti |

The aKriti and Vinti jobs are recorded in the aKriti repo at `docs/brand-and-friends.md`.
