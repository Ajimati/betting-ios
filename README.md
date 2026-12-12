# sportsbook payout check for iOS

Confirms the account holder before paying out winnings. Written in Swift, targeting iOS.

A selfie is matched to the registration photo whenever a payout crosses the review limit.

Biometrics are handled by the FaceOnLive engine; this repo is mostly glue around it.

## Getting started

1. Make a new iOS app in Xcode and copy the Swift files in.
2. Add `facerecognitionsdk.framework` to the target as Embed & Sign.
3. Fill in the license in `Check.swift` and run on an iPhone.

## Files

- `Check.swift`

## Worth knowing

The engine calls are slow enough that they should never run on the main queue.

## Going further

For the full pipeline there's a reference agent at https://github.com/faceonlive/idv-agent that does document, face and liveness together.

If the scores look strange, the SDK docs are the place to start.
