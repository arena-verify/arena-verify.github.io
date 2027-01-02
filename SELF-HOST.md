# Host the Bitcoin Arena login page yourself

You don't have to trust GitHub. Run your own copy in four steps.

On your own computer a copy signs you in at the public nodes like the official page. What it asks once, and what does not work yet (Safari,
a copy on a web server), is in "Run your own copy" in [README.md](README.md), which also has the full steps.

1. **Download the files**

   ```
   git clone https://github.com/arena-verify/arena-verify.github.io.git arena-login
   cd arena-login
   ```

2. **Check the fingerprints**

   ```
   shasum -a 256 login.html index.html arena-client.js
   ```

   Every line must be the same as in `FINGERPRINTS.md`.

3. **Check who published them**

   `FINGERPRINTS.md` is signed by the Bitcoin Arena release key
   `7ef3d6e6471b36e771da1e6e29432907ef22e35e422e8bf2893d55cec5c4c78e`.
   The signature is in `FINGERPRINTS.md.sigs` (key, then signature).
   The same key is listed in the Bitcoin Arena releases, so a copy with
   another key is not ours.

4. **Open it**

   On your computer:

   ```
   python3 -m http.server 8000 --bind 127.0.0.1
   ```

   then open <http://localhost:8000/login.html?net=testnet>.
