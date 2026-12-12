# arena-verify.github.io
Login and verify page of the Bitcoin Arena network: only release directories signed 2-of-3 by a trusted publisher (spec §24C).

## Testnet login page (kanban #4813)

This directory is a Bitcoin Arena page bundle as the testnet seats serve it: every file listed in `PAGE-SHA256SUMS`, byte for byte,
with the release's signed sums (`SHA256SUMS`, `SHA256SUMS.sigs` - a testnet test build, signed by release key 2 alone; it is not a
release). Open `login.html` (or `verify.html`, the bundle's own login page): it checks a node's signed release, then runs the app from
this directory only after every file here matches the list that node's signed release names.
