# VoiceCrypt

**Send a private text message as sound.** You type a message, VoiceCrypt turns it into
encrypted tones, and you play those tones over a phone call, a radio, a voicemail, or
just across a room. A second phone running VoiceCrypt — holding the same key — listens,
decrypts the tones, and shows the message. To anyone else, it's meaningless noise.

There are no accounts, no servers, and no internet connection needed to send or receive.
Everything happens on the two phones.

---

## What it's for

VoiceCrypt is useful when you want to get a short private message to someone over a channel
you don't control or trust — a landline, a payphone, a hotel phone, a two-way radio, a
recorded voicemail. The message is protected by the encryption, not by the secrecy of the
channel, so it's fine if other people can hear the sound.

Typical example: you type "Landed safe, call you Thursday," hold your phone up to a payphone
handset, and your spouse's phone on the other end decodes it.

---

## Getting it on your phones

VoiceCrypt is a single web page. Open the link in a phone browser (Safari or Chrome):

- **Sending** works from anywhere.
- **Receiving** needs the microphone, which browsers only allow over a secure (`https`) link.
  Opening the page from a hosted link (not a downloaded file) takes care of this.

Add it to your home screen for quick access: in the browser's Share menu, choose
"Add to Home Screen."

Both people need the page open, and both need the same key (see below).

---

## First-time setup: pairing

Each pair of people shares one key. You set it up **once, in person** — this is the single
most important step, because sharing the key face-to-face is what keeps it private.

1. On your phone: **Contacts → Show my QR.** Enter your name and what to call the other person.
2. On their phone: scan that QR with the normal camera app, or with **Contacts → Scan a QR**.
3. Both phones show a short **check code.** Confirm it matches on both screens, then save.

That's it — you each now hold a key for the other. Repeat with anyone else you want to message;
every contact gets its own separate key.

**Pairing while apart:** there's a "paste a pairing code" option, but it's only as safe as
however you send that code. In-person QR pairing is strongly preferred.

---

## Sending a message

1. Open the **Send** tab and pick who it's **To.**
2. Type your message (up to ~200 characters).
3. Choose a **Speed** and a **Sound** (see below).
4. Hold your phone's speaker right against the other phone's microphone, the handset, or the
   radio mic. Use about ¾ volume — distortion hurts more than low volume.
5. Press **Play encrypted sound.**

You can also press **Save as audio file (.wav)** to send the message as a voicemail or an
attachment instead of playing it live.

### Speed
- **Fast** — a clean line, phone held close to the mic.
- **Normal** — ordinary phone calls (the usual choice).
- **Robust** — noisy radio or a bad line.

If a message won't decode, try a slower setting.

### Sound (disguise)
- **Data tones** — modem-like tones. Shortest and most robust.
- **Melody / ringtone** — the same encrypted data played as musical notes, so to a bystander
  it sounds like a ringtone or hold music rather than obvious "data." Slightly longer, just as
  reliable. The receiver detects which one you used automatically.

---

## Receiving a message

1. Open the **Receive** tab.
2. Press **Start listening** — do this *before* the other person plays the message.
3. When it decodes, it shows the message, who it's from, and when it was sent.

To decode a saved recording (a voicemail, a .wav file), use the file picker on the Receive tab
instead of listening live.

---

## Contacts and the key book

All your keys live in the **Contacts** tab ("key book"). You can add contacts, delete them, and
protect the whole book.

**Protect your key book with a passphrase** (Contacts → Security). This matters more than
anything else about day-to-day safety: with it on, nothing readable is stored on the phone, and
the book locks itself after a few minutes in the background. There's also an "erase all keys"
button. If your phone is lost or someone picks it up unlocked, the passphrase is what stops them
reading your messages or sending as you.

---

## Security

- **Encryption:** AES-256-GCM — a modern, standard, strong cipher. Each message also carries the
  time it was sent, and the receiver flags repeats and your own messages played back at you, which
  defends against someone recording and replaying your tones.
- **Keys never leave your phones.** They're created on the devices and shared only in person via
  the QR code. No server ever sees a key, and nothing about the key travels over any network.
- **Per-direction keys.** You→them and them→you use different derived keys.
- **The check code** proves the key arrived unchanged during pairing — if both screens show the
  same code, no one tampered with it.

### Is it safe against quantum computers? Yes.

The encryption that quantum computers threaten is **public-key** cryptography (RSA, elliptic-curve)
— the kind used to *set up* keys over a network in web browsers and most messaging apps.
VoiceCrypt doesn't use any of it: keys are exchanged in person, and AES-256 (what protects the
message) is considered resistant to quantum attack. A quantum attack only effectively halves
AES-256's strength, which still leaves it far out of reach.

This also means VoiceCrypt is immune to "harvest now, decrypt later" — the worry that an adversary
records encrypted traffic today and decrypts it once quantum computers mature. There's no
public-key step to crack, so a recording of your tones stays protected.

### What it does and doesn't hide

- It hides **what** the message says and **who** it's for.
- It does **not** hide that *a* message was sent — anyone listening can hear that tones were
  transmitted, and the length of the sound hints at the message length.
- The disguise ("Melody") only fools a casual human listener; it does not fool signal analysis.
- The weakest link is the phone, not the math. Lock the key book.

---

## FAQ

**Do both people need the internet?** No — only to first open the page. Sending and receiving a
message use the microphone and speaker, not a data connection.

**Does it work over any phone call?** Phone and radio voice channels apply processing that can
weaken steady tones. Normal mode handles most calls; switch to Robust on a bad line. Note: using
encoded messages over amateur/GMRS/FRS radio bands is not permitted by FCC rules; phone calls and
licensed business/commercial radio are a different situation.

**What if the keys don't match?** The app will say it heard a message but couldn't decrypt it.
Re-pair in person and confirm the check codes match.

**Can I message more than one person?** Yes. Each contact has its own key. When receiving, the
app tries all your keys and tells you who the message is from.

**How long can a message be?** About 200 characters. Longer messages = longer sound.

**Someone overheard the tones — is my message exposed?** No. They can tell a message was sent,
but can't read it without your key.

---

## Hosting

VoiceCrypt is one self-contained HTML file (`index.html`) with no dependencies — host it anywhere
that serves static files over `https`, and share the link. Keep a copy of the file so you control
the exact version your contacts run; whoever hosts the page controls the code people execute.
