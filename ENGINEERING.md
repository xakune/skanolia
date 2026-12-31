# Inside Skanolia

[Polski](ENGINEERING.pl.md) · [Back to Skanolia](README.md)

**1.0.1 · Windows x64**　/　C# · .NET 10 · Avalonia

## The path of a page

**Capture**

Device adapters separate scanner communication from the interface. Tests can supply a sample page without accessing a user's hardware.

**Editing**

Rotation and cropping change the document view. The original remains available. Redaction produces a separate copy.

**Recognition**

A local OCR process returns words and their positions. Skanolia maps recognized text back to the page even when it is rotated.

**Export**

Select a PDF with a text layer for keyword search. If the file name is taken, Skanolia adds a number.

## How we tested the OCR change

A dark label on a shaded panel could return no words. When that happens, Skanolia compares pixel brightness with its surroundings and may read a working copy once more. A nonempty first result is preserved. Both attempts share a 90-second limit. Each worker response is capped at 2 MiB. This change applies to document recognition. The AI path keeps a single pass.

**24 synthetic images × 2 OCR languages**. Each image carried the same phrase. We checked whether the normalized output contained the entire phrase. Each background was tested at three shades and two font sizes.

| Background | Before | After |
| --- | ---: | ---: |
| Solid panel | 2/12 | 11/12 |
| Gradient | 2/12 | 12/12 |
| Stripes | 2/12 | 4/12 |
| Light text on dark | 12/12 | 12/12 |
| **Total** | 18/48 | 39/48 |

Only 4 of 12 striped examples succeeded. This small, single-phrase experiment cannot predict accuracy on other documents. Check recognized text against the original.

## Verification scope

- A separate pixel-by-pixel comparison of the contrast filter matched a reference calculation in 105 synthetic cases. This checks preprocessing and the decision to retry, not recognition accuracy.
- 251 selected checks passed across 21 groups, covering cancellation, malformed OCR responses, exports and document access controls among other cases. This was a subset of the full suite.
- A networked Canon TS3300 was tested on Windows 11 before the OCR change. Only synthetic images were used after it. USB and feeder hardware remain unverified.
- The candidate MSI contained 277 files matching its staging directory byte for byte. A complete installation lifecycle on a clean Windows system remains unverified.

## Release materials

The CycloneDX component inventory is named `skanolia.cdx.json`. Library notices are in `THIRD_PARTY_NOTICES.md`. Installers are unsigned. Comparing SHA-256 digests does not establish publisher identity.

[File verification](SECURITY.md) · [Privacy](PRIVACY.md) · [Terms](EULA.md)