# AushadhiVaani (औषधि वाणी)

Voice-first inventory and drug-safety copilot for small medical stores, compounders and rural chemists in India.
Built for the **Scaler × Wispr Flow "India Runs on Voice"** hackathon.

**Live demo:** https://aushadhivaani.vercel.app/

## The problem
At a busy counter, chemists speak Hindi, Marathi, Tamil or Bengali mixed with English medicine names. Typing slows them down and raises the risk of handing over a look-alike/sound-alike (LASA) medicine such as **Amaryl** (glimepiride) instead of **Amlong** (amlodipine), dispensing an expired batch, or losing track of strips.

## What it does
- **Voice-first counter input:** browser Web Speech API (hi-IN, en-IN, mr-IN, ta-IN, bn-IN) plus a text box that **Wispr Flow** can dictate into.
- **Parser:** extracts action (dispense, expiry check, stock check), medicine, strength and strip count from Hinglish, including Devanagari.
- **LASA protection:** look-alike medicines, misheard names and strength mismatches need a 1-tap (or spoken "haan") confirmation before stock is deducted.
- **Safety result card:** stock before and after, batch and expiry badges (Safe / Expiring soon / Expired), earliest-expiry-first batch use, spoken alerts with a mute toggle.
- **Inventory and audit log:** realistic sample shelf, add or restock batches, full log of every command.
- **Offline mode:** everything runs in the browser and is saved in `localStorage`. An offline/sync badge shows queued changes.

### Where Wispr Flow fits
Wispr Flow dictates clean, punctuated Hinglish into the command box in any browser. AushadhiVaani parses that text. The built-in mic button is a fallback for when Flow is not installed. No Wispr API key is used.

## Run with Docker (no secrets needed)
```bash
docker build -t aushadhivaani .
docker run --rm -p 8080:8080 aushadhivaani
```
Open http://localhost:8080. Microphone access works on `localhost` and on HTTPS.

Without Docker: open `index.html` in Chrome or Edge, or run `python3 -m http.server 8080`.

## Try these phrases
| Say or type | What you should see |
|---|---|
| `Amaryl 2 mg ke 3 patte dena` | Red LASA warning (Amaryl vs Amlong), near-expiry batch warning, 1-tap confirm, then 18 to 15 strips |
| `Bhaiya, do patte Amlong 20 mg ke nikalna, aur woh Calcimax ka expiry check karo.` | Two results: Amlong dispense with LASA confirm, Calcimax with an expired batch flagged |
| `Dolo 650 ke 5 patte aur expiry check.` | Instant deduction and a Safe batch badge |
| `Amaryl 20 mg ke 2 patte dena` | Strength mismatch: 20 mg is Amlong's strength |

Also try the **Counter noise / fast speech** toggle and **Simulate offline**.

## Security
No API keys, tokens or `.env` files. All logic runs client-side. The only external request is Google Fonts, and the app falls back to system fonts without it.

## Notes
Prototype for demonstration. The LASA list is a demo reference, not clinical advice. Inventory is stored per browser, not on a server.
