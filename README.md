# Test Engine for iOS

Releases of the Test Engine iOS app, for sideloading with [Feather](https://github.com/khcrysalis/Feather) (or any AltStore-format client).

Add this source in Feather:

```
https://raw.githubusercontent.com/elabx-org/test-engine-ios/main/source.json
```

The IPA is unsigned; Feather signs it with your own certificate when it installs. The app is a client for a self-hosted test-engine server and needs that server to be useful.
