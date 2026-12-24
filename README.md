# UndoTable

Take something apart, photograph each part as it comes off, and UndoTable remembers which step it came from. When it is time to put things back together, it plays the steps in reverse.

**한국어 요약.** 물건을 분해하면서 단계마다 사진을 찍으면 어떤 부품이 빠졌는지 찾아서 표시해 주는 웹앱입니다. 조립할 때는 순서를 거꾸로 보여 주고, 책상에 남은 부품을 찍으면 몇 번째 단계 부품인지 알려 줍니다. 사진은 밖으로 보내지 않고 브라우저 안에서만 처리합니다.

**[Open the app](https://kangraemin.github.io/undotable/)** (press "Try the sample") · [Demo video](https://youtu.be/76SbhcEdTPQ)

![Top view of a small desk fan with its front cover off. UndoTable has drawn an orange box marked 1 around the fan's orange centre cap](og.png)

*The sample teardown that ships with the app. Its photos are AI-generated.*

## What you can do

1. **Take apart.** Photograph the object, remove a part, photograph it again. UndoTable compares the two photos and draws a box around what is gone. You can draw the box yourself, rename the part or change the count.
2. **Ask about a loose part.** Photograph a screw or cover lying on the table. The app shows the step it came from, or the two most likely steps when it is not sure.
3. **Put it back.** The steps play in reverse, each with its photo and boxes, and you tick parts off as they go back in.

There is no account and no server to upload to. Photos stay in your browser's storage. The first photo comparison downloads about 110 MB of models.

## What is interesting inside

**Line up the photos before comparing them.** Two hand-held photos never sit exactly on top of each other. On the test set that imitates a hand-held camera, comparing without lining up got 2 of 5 steps roughly right, missed one, and boxed lamp shadows and edges in the other two. [`src/vision.js`](src/vision.js) finds matching points in both photos (ORB features), works out how the camera moved (a RANSAC homography) and warps one photo onto the other. It then evens out the exposure and looks for regions whose colour changed. A second pass at higher resolution runs only when the first finds nothing. That pass, plus a smaller minimum region size, is how it catches screws only 15 to 20 pixels wide in a 1448-pixel photo.

**Recognise a part never seen before, without training.** [`src/engine.js`](src/engine.js) cuts the part out of its background and turns it into a list of numbers with DINOv2, an image model that runs in the browser. A small colour score is added. Of 48 combinations tried on 10 lookups, this one put the right step first in 9; the first version, built on CLIP, managed 4. Those 10 lookups come from the two photo sets used to choose the settings. A loose part is matched to the closest saved one. A second model, CLIP, suggests a name from a list of 50 part names.

**Say "not sure" out loud.** [`src/match.js`](src/match.js) shows one answer only when the best step is clearly ahead of the second. Otherwise it shows both. Parts you have already put back are left out of the search.

## How well it works

Measured on four sets of five steps. **The photos are AI-generated**, not real phone photos. Two sets were used to choose the settings. The third, a TV remote, was made afterwards, and the fourth is the same remote shifted, turned, zoomed and re-lit to imitate a hand-held camera. Details are in [`tests/photos/RESULTS.md`](tests/photos/RESULTS.md), pictures in [`tests/photos/results/`](tests/photos/results/).

| Question | Result |
|---|---|
| Was the removed part boxed? | 20 of 20 steps, no false boxes (one box is loose) |
| Loose part, one confident answer | 9 of 20 lookups, all 9 right |
| Loose part, two steps shown | 11 of 20 lookups, the right step among them in 10 |

Confident answers were rarer on the two remote sets: 3 of 10 lookups, against 6 of 10 on the sets used for tuning.

## How it works

```mermaid
flowchart LR
  A[Photo before] --> C[Line up photos]
  B[Photo after] --> C
  C --> D[Find changed regions]
  D --> E[Cut out part]
  E --> F["DINOv2 + colour"]
  E --> N[CLIP name suggestion]
  F --> S[("Browser storage")]
  N --> S
  L[Loose part photo] --> G["DINOv2 + colour"] --> M[Closest step]
  S --> M
```

## Run it

Plain HTML, CSS and JavaScript with no build step. You need Python 3 for the local server and Node for the tests.

```bash
npm run serve      # http://localhost:8642
```

For the unit tests (15 cases) and the photo measurements:

```bash
npm install
npm test
node tests/harness/summary.mjs tests/photos/results/{fan,kb,remote,remote-moved}
```

| Path | What it is |
|---|---|
| `src/` | The app: photo comparison, part matching, storage, screens |
| `data/vocab.json` | The 50 part names with their CLIP vectors |
| `samples/` | Sample photos |
| `tests/unit/`, `tests/harness/`, `tests/photos/` | Unit tests, measurement scripts, test photos and results |
| `devpost/` | Planning notes from the build |

GitHub Actions runs the unit tests before each deploy to GitHub Pages.

## Limits

- Not measured on real phone photos yet.
- Small, plain parts such as identical screws are the hardest to tell apart. Expect two suggestions instead of one.
- Suggested names are rough. Rename them when they are wrong.
- One teardown at a time, stored in one browser. Clearing the browser's data removes it.
- An internet connection is needed on first use: libraries come from jsDelivr and models from Hugging Face.

Planned and built with the [Build With AI: Basics](https://learn-ai-basics.devpost.com/) skill pack from Devpost. [MIT](LICENSE)
