# Shruti

**One page. Updated 2026-11-11.** Detail: master spec (aKriti repo, `docs/master-spec-2026-11.md`) §4. Characters: [brand and friends](BRAND_AND_FRIENDS.md).

## What it is
Dictation for people who speak Hindi, English and both mixed together. Later it reads text aloud and holds a spoken conversation.

## Who it is for
You first. Then advocates, doctors and anyone who dictates all day in Hinglish. Then LibreOffice users and court staff.

## How it works

1. **Hear.** A speech model turns sound into candidate words with scores.
2. **Decide.** For each stretch of speech Shruti picks the cheapest action for you: write it, show a gap, ask again, or wait.
3. **Write it your way.** Each word is written in Devanagari or Roman, with your spelling, and can be changed afterwards.
4. **Check.** Numbers, dates and IDs are checked with rules that already exist in Indian life.
5. **Fix cheaply.** Type two letters, say it again, or spell it "क से कमल".

## What is new

| New thing | Why it matters |
|---|---|
| It aims to reduce your effort to correct, not just the error rate | One wrong name that takes ten seconds to fix is worse than three small slips |
| Script chosen per word, learned from you | The open model writes no Roman words where people write four in ten |
| Type-to-fix across scripts | `va` finds वार्ष्णेय |
| Hindi numbers read back in two codes | उनतीस and उनतालीस (29, 39) cannot be confused |
| Random spot-checks keep its confidence honest | A word you did not correct is not proof it was right |

## What we write ourselves
Everything that ships: the program that runs the speech model, the decision logic, the renderer, the checks, the service and the apps. Open model weights may be starting material, declared with their licence.

## Stages

| Stage | You end with |
|---|---|
| Hearing (weeks 3–5) | measurements of the open model on your own speech |
| Writing your way (5–8) | the renderer and the Hindi numbers table |
| App (8–15) | a Mac app that types into any window; LibreOffice dictation |
| Speaking (after) | read-aloud with numbers that cannot be misheard |
| Your own model (14–22) | a small model you trained and understand |

## Languages
Hindi, English and Hinglish first, because you can judge them. Then Marathi, Urdu, Gujarati, Punjabi, Bengali and the southern languages, each as a data pack.

## Feasible?
Yes, and soonest of the three. The honest cost of "our own" is 4–8 extra weeks to write the program that runs the speech model.

## Status
Nothing built yet. The shared core it stands on has started in the `lipi` repository.
