# Bitcoin Arena login page - fingerprints

The SHA-256 of the files a browser loads first from https://arena-verify.github.io/. Compare a downloaded copy with these (shasum -a 256 login.html),
never with a value the page shows. Signed by Bitcoin Arena release key 2 (7ef3d6e6471b36e771da1e6e29432907ef22e35e422e8bf2893d55cec5c4c78e): FINGERPRINTS.md.sigs.

```
81297d10a086fffe4abd0ca0900084dcace759ae2e415502a4258aa9de67ec5c  login.html
2446e8f40645d673007740d2669a56ec34caa85c5202612b84b9fe00edbce050  index.html
edb0d8257a826002bb805983b490be0e69209c789197ba2597275d37610235f5  arena-client.js
156446dcc26977800de5daa4e7dc5ead52ba347d9339c7dca191db9595b14e13  wallet.html
```

Published 2026-12-15T15:22:47Z: Testnet login: new wallets get their welcome again, lobby does not wait on slow nodes
