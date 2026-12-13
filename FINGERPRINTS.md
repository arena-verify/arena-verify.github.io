# Bitcoin Arena login page - fingerprints

The SHA-256 of the files a browser loads first from https://arena-verify.github.io/. Compare a downloaded copy with these (shasum -a 256 login.html),
never with a value the page shows. Signed by Bitcoin Arena release key 2 (7ef3d6e6471b36e771da1e6e29432907ef22e35e422e8bf2893d55cec5c4c78e): FINGERPRINTS.md.sigs.

```
15f5483a3999dc617bec107b8166fe017205ae4ff01aafe43a13eb6dc728ee48  login.html
2446e8f40645d673007740d2669a56ec34caa85c5202612b84b9fe00edbce050  index.html
ca4040fcb995b43b73c26d50da0d9b457e6a233a0c227d83868fde823daa1964  arena-client.js
```

Published 2026-12-13T12:45:52Z: trust step with the page's own SHA-256, footer, breadcrumb arrows (kanban #4531)
