# Trial participant check (iOS, Swift)

A small iOS project (Swift) for this. Confirms a clinical-trial participant at each visit.

A selfie at check-in is matched to the enrolment photo so visits stay tied to one person.

All the heavy lifting is the FaceOnLive engine. This code just feeds it images and reads the score.

## Running it

1. Make a new iOS app in Xcode and copy the Swift files in.
2. Add `facerecognitionsdk.framework` to the target as Embed & Sign.
3. Fill in the license in `Check.swift` and run on an iPhone.

## Files

- `Check.swift`

## Notes

The engine calls are slow enough that they should never run on the main queue.

## See also

If you'd rather not wire each step up by hand, FaceOnLive's [idv-agent](https://github.com/faceonlive/idv-agent) packages ID + face + liveness into one flow.

Only tested on the hardware I had around, so your mileage may vary.
