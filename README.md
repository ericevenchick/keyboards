# Keyboards

- [Uni34](uni34/ergogen.yaml) — the original split Choc V1 keyboard.
- [Dictation remote](dictation-remote/ergogen.yaml) — a handheld 3×3 Choc V1 layout for triggering dictation and editing text.

## Dictation remote

The remote uses Uni34’s 1u keycap envelope (17.5 × 16.5 mm) and 13.8 mm square switch cutouts. The 19 × 18 mm center-to-center pitch leaves 1.5 mm between adjacent keycaps. The rounded plate outline is 61 × 58 mm.

Generate the DXFs with ErgoGen 4.1.0 from the repository root:

```sh
npx --yes ergogen@4.1.0 dictation-remote/ergogen.yaml -o dictation-remote/output
```

Use `outlines/layout.dxf` to check keycap clearance and `outlines/plate.dxf` for the switch plate profile.
