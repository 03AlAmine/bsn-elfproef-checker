# Dutch BSN validator (the 11-proof) (runs in your browser)

The elfproef for Dutch BSN numbers, in a few lines you can drop into a form or an onboarding service.

A BSN is nine digits, and the digits have to satisfy the 11-proof: weight them 9, 8, 7, 6, 5, 4, 3, 2 and minus 1, add them up, and the total must divide by 11. It is the cheapest way to turn away a mistyped number before it reaches an identity check, and it works fully offline.

## Getting started

Open `index.html` through any static server. ES modules do not load from `file://`, so from the repository folder:

```bash
cd bsn-elfproef-checker
python -m http.server 8000
# then open http://localhost:8000
```

Everything runs in the browser and nothing is uploaded. To host it, publish the repo with GitHub Pages (Settings, Pages, deploy from the main branch).

## Example

The logic lives in `src/core.js` and has no DOM dependency, so you can import it into your own page or bundler too:

```js
import { validateBsn } from "./src/core.js";

const result = validateBsn("111222333");
console.log(result);
```

## What it does

- Strips spaces and dots. Eight-digit numbers are padded with a leading zero, as older numbers are written that way.
- Rejects anything that is not 8 or 9 digits, and the all-zero number.
- Computes the weighted sum and requires it to be divisible by 11.
- Returns the formatted number (three groups of three) for display.

## Limits

- The 11-proof also accepts numbers that were never issued, and the same test is used for other Dutch identifiers, so a pass is only a format check.
- Handle BSNs with care: Dutch law restricts who may process them.

## Checking it works

Run `node --test`. The cases in `test/cases.json` come from published examples where those exist and from hand-checked values otherwise.

## Next step

To verify the person behind the number, FaceOnLive's face recognition and liveness detection SDKs handle the selfie check.

[FaceOnLive](https://faceonlive.com) · [GitHub](https://github.com/FaceOnLive)

## License

MIT, see [LICENSE](LICENSE).
