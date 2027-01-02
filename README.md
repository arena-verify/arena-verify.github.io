# arena-verify.github.io
Login and verify page of the Bitcoin Arena network: only release directories signed 2-of-3 by a trusted publisher (spec §24C).

## Testnet login page (kanban #4813)

This directory is a Bitcoin Arena page bundle as the testnet seats serve it: every file listed in `PAGE-SHA256SUMS`, byte for byte,
with the release's signed sums (`SHA256SUMS`, `SHA256SUMS.sigs` - a testnet test build, signed by release key 2 alone; it is not a
release). Open `login.html` (or `verify.html`, the bundle's own login page): it checks a node's signed release, then runs the app from
this directory only after every file here matches the list that node's signed release names.

## Run your own copy

You do not have to trust GitHub Pages: everything the login page needs is in this repository, and it runs from any folder.

**What a copy does.** Opened on your own computer (`http://localhost:...`) it does everything the official page does: it lists the nodes,
checks each one's signed release, makes or opens your account and takes you into the lobby of a public node. When you log out or are sent
back, you come back to your copy, not to the official page.

- The node asks you **once** whether you started that login page yourself. Say yes only if you did. If a link brought you there, stop.
- Chrome asks once whether the node's site may reach devices on your local network. That is your own copy: allow it, or your wallet does not open.
- Tested in Chrome. **In Safari a copy cannot sign you in yet**; use the official address there.
- A copy on a web server of your own (`https://your-name...`) checks the nodes and the files, but the public nodes take a sign-in only
  from the official address or from your own computer, so that no foreign site can hand you a wallet.

### 1. Download

```
git clone --depth 1 https://github.com/arena-verify/arena-verify.github.io.git arena-login
cd arena-login
```

About 100 MB. You need `git` and, for step 3, Python 3 or any web server.

### 2. Check the files

Compare the files a browser loads first with [FINGERPRINTS.md](FINGERPRINTS.md); the values must be the same:

```
shasum -a 256 login.html index.html arena-client.js wallet.html
```

`FINGERPRINTS.md` is signed (Ed25519) by the Bitcoin Arena release key
`7ef3d6e6471b36e771da1e6e29432907ef22e35e422e8bf2893d55cec5c4c78e`. With OpenSSL 3:

```
KEY=7ef3d6e6471b36e771da1e6e29432907ef22e35e422e8bf2893d55cec5c4c78e
printf '302a300506032b6570032100%s' $KEY | xxd -r -p > key.der
cut -d' ' -f2 FINGERPRINTS.md.sigs | base64 -d > sig.bin
openssl pkeyutl -verify -pubin -keyform DER -inkey key.der -rawin -in FINGERPRINTS.md -sigfile sig.bin
```

It must print `Signature Verified Successfully`. Compare the key with the one in the Bitcoin Arena releases, not only with this page.

All other files are listed in `PAGE-SHA256SUMS` (checksum, size, name). One differs on purpose: `index.html`. Here it
only forwards to `login.html`, so compare it with `FINGERPRINTS.md`, not with that list. To check all of them at once (Linux; on a Mac
`shasum -a 256 -c`):

```
awk 'NF==3 && length($1)==64 && $3!="index.html" {print $1"  "$3}' PAGE-SHA256SUMS | sha256sum -c --quiet
```

It prints nothing when every file is right.

### 3. Open it

On your own computer:

```
python3 -m http.server 8000 --bind 127.0.0.1
```

Then open <http://localhost:8000/login.html?net=testnet>. Opening the file directly (`file://`) is not enough. Keep the same port: your
account is kept for that address, and on another port the copy does not know you. Give the page a port of its own, with nothing else on it.

On your own web server, copy the whole folder and keep three things in mind:

- Use `https://`. Browsers give a page the cryptography it needs only there, or on `localhost`.
- Serve the files unchanged: no minifying, no injected scripts, no rewriting. The page compares its own `arena-client.js` with the list
  the node signed, and changed files are refused.
- Keep `?net=testnet` in the address while this is the test network.

### 4. Keep it up to date

The nodes get a new page from time to time, and a copy older than theirs is refused. Update it and repeat step 2:

```
git pull
```

### If something does not work

- **"... did not pass the safety check, so we stopped":** your copy is probably not the page that node runs. Run `git pull`, or wait a few
  minutes after a release.
- **"Please sign in again on the login page":** the node did not take your copy. Check that its address begins with `http://localhost:` or
  `http://127.0.0.1:`, and that you said yes to the node's question.
- **The wallet does not open:** allow the local network for the node's address in Chrome's site settings, keep the web server of step 3
  running, and reload.
- **Your recovery words** belong only on a page you have checked. Nobody from Bitcoin Arena asks for them.
