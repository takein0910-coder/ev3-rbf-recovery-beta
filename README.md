# Recover a lost EV3 program from .rbf — beta testers wanted

You lost your EV3 Lab source project (`.ev3`), but the compiled program
(`.rbf`) is still on the brick or on disk. EV3 Lab can't open an `.rbf`,
and there is no official way to turn one back into an editable project.

**rbf2ev3** converts a compiled EV3 program (`.rbf`) back into an EV3 Lab
project (`.ev3`) you can open, read, and edit. **ev32rbf** compiles the
other way, so you can round-trip and check your recovery.

## Beta: five free conversions

I'm looking for up to **five people with a real lost program**.
Conversion is free during the beta. In return, please tell me:

1. Did the recovered project open in EV3 Lab?
2. Did it run on your brick? What differed from the original?
3. Would you have paid US$15 for this?

**[Apply for the beta](../../issues/new?template=beta-application.yml)**
— please do **not** attach your `.rbf` to the public issue. First describe
your situation; if you're in, we'll arrange a private transfer.

### How your file is handled

- Used only for conversion and debugging that conversion.
- Never published, shared, or used for promotion without separate permission.
- Only anonymous statistics are recorded (block counts, warning types,
  whether it opened in Lab and ran on the brick).
- My copies of your `.rbf` and the converted `.ev3` are deleted within
  14 days after your feedback, or immediately on request.
- Keep your own backup of the original, and test small first
  (wheels off the ground).

## Sample conversion

The [`demo/`](demo/) folder contains a sample pair — `Program.rbf` and the
recovered `Recovered.ev3`, stored base64-encoded (`.b64`) with SHA-256
checksums and decode instructions — plus a plain-text view of the recovered
program. Decode `Recovered.ev3.b64` and open the result in EV3 Lab to see
what a recovery looks like. The converter itself is not in this repository
during the beta.

## What the tools do

- Single-file Python tools (version 2.0.0), Python 3.8+, standard library
  only, zero dependencies. Windows, macOS, Linux.
- All standard EV3 Lab block categories in our palette-covering test suite,
  both directions: motors, all sensors, loops, switches, Wait, parallel
  threads, display/sound/light, file access, messaging/Bluetooth, data
  operations, variables, data wires, My Blocks.
- Verified against EV3 Lab's own compiler output: every reference program
  converts back with zero warnings, and converted projects open in EV3 Lab
  without errors.
- English and Japanese manuals.

## Honest limitations

- Variable names, My Block names, comments, and block layout are discarded
  when EV3 Lab compiles, so no tool can recover them. Names come back
  auto-generated.
- If a block cannot be converted, rbf2ev3 warns you and leaves that block
  out, converting the rest. Always read the warnings.
- Converted programs have been verified against EV3 Lab on a PC, but have
  **not yet been test-run on a physical EV3 brick**. That is what this
  beta is for. Test small first, keep backups.

## Planned pricing

US$15 for the bundle (both directions) after the beta. rbf2ev3 alone
US$10. Classroom / team license: ask.

---

LEGO®, MINDSTORMS®, and EV3 are trademarks of the LEGO Group, which does
not sponsor, authorize, or endorse this product. This is an unofficial tool.
