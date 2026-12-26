# Prague public transport app

[`TransitAI/Models`](TransitAI/Models) · [`TransitAI/Services`](TransitAI/Services) · [`TransitAI/Views`](TransitAI/Views) · [`TransitAI.xcodeproj`](TransitAI.xcodeproj)

## Verification

```sh
xcodebuild -list -project TransitAI.xcodeproj
```

Requires macOS and Xcode. Select a listed scheme and available simulator. Test missed connections, midnight rollover and denied location permission. Report simulator checks as pending on Windows.

Optional skill `define-goal`. Report what you ran, the result and any checks still pending.
