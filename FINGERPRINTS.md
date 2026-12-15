# Bitcoin Arena login page - fingerprints

The SHA-256 of the files a browser loads first from https://arena-verify.github.io/. Compare a downloaded copy with these (shasum -a 256 login.html),
never with a value the page shows. Signed by Bitcoin Arena release key 2 (7ef3d6e6471b36e771da1e6e29432907ef22e35e422e8bf2893d55cec5c4c78e): FINGERPRINTS.md.sigs.

```
0073bb800c47ea0d961ec651dbaa2ed54a0e3a14ac4336c4acc82b23a57201fe  login.html
2446e8f40645d673007740d2669a56ec34caa85c5202612b84b9fe00edbce050  index.html
dad62bba13248735e009981f268f0141ce24a2a1c3a81ddd6a55d3a6d26a010e  arena-client.js
e0022450b3f8f6d788492c512a82617c3b5501b3d06dc8d4a2a5c730dacebe64  wallet.html
```

Published 2026-12-15T14:41:19Z: Testnet login and lobby: games start straight away, plain messages, wallet creation retries
