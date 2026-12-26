# Sample conversion

- `Program.rbf.b64` — a compiled EV3 program (line follower), base64-encoded.
  SHA-256 of the decoded `Program.rbf`:
  `ed9a0fe2752990756d653f81b1ac59d730a457c7783e7c22feaa0e76606f15f7`
- `Recovered.ev3.b64` — the same program recovered by rbf2ev3 into an
  editable EV3 Lab project, base64-encoded.
  SHA-256 of the decoded `Recovered.ev3`:
  `669b31117efed229c716986e0d841081ff0654a9e58dc79ee1c4ecebad572128`
- `Program_plain.txt` — a plain-text view of the recovered program.

Decode (macOS/Linux):

```sh
base64 -d Program.rbf.b64 > Program.rbf
base64 -d Recovered.ev3.b64 > Recovered.ev3
```

On Windows PowerShell:

```powershell
[IO.File]::WriteAllBytes("Recovered.ev3", [Convert]::FromBase64String((Get-Content -Raw Recovered.ev3.b64)))
```

Then open `Recovered.ev3` in EV3 Lab.

The converter itself is not included during the beta.
Variable/My Block names and comments cannot be recovered from an `.rbf`;
names in the recovered project are auto-generated.
