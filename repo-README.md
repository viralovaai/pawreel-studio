# PawReel Studio

**One pet photo + a few facts → a ready-to-post 15-second fundraising
reel, with photo coaching and adoption-urgency ranking. Everything runs
in the browser. Running cost ≈ $0.**

▶️ **Live demo:** https://viralovaai.github.io/pawreel-studio/
(built-in self-test: add `?selftest=1` — 11/11 stages passed in real
Chrome on 1 Jan 2027, models ready on-device in 0.21 s)

Built for the PetFinder.my **AI Fur Good** Kaggle hackathon
(Budget Deployment target: highest-scoring system with near-zero
inference and hosting cost).

## What it does

Malaysian shelters and independent rescuers have the pets and the
stories, but no time to make fundraising content — and the pets who
wait longest (seniors, shy adults) are exactly the ones whose posts
never get made. PawReel Studio closes that gap:

1. **Photo appeal + coaching** — upload a photo; a small CNN scores it
   and gives concrete composition tips ("show the face", "move
   closer", "remove the text overlay").
2. **Adoption urgency** — enter the pet's facts; a calibrated model
   estimates slow-adoption risk so shelters promote the pets most
   likely to be overlooked. Load several pets and it ranks a
   "promote this pet today" list.
3. **Fundraising reel** — one click renders a 1080×1920 vertical reel
   in the browser (urgency-aware hook → facts → the rescuer's own
   words → donate-QR end card), exportable as MP4/WebM, with optional
   generated music (no audio files, no licensing risk).
4. **Captions in English + Bahasa Melayu** — fact-locked templates
   filled only from entered facts. No LLM, so no invented medical or
   behavioural claims.
5. **Non-pet guard** — a photo with no pet is detected and explained
   in both languages, with an override. It warns; it never locks out.

Donations go **directly to the shelter**: the reel's QR points to the
shelter's own donation page or payment link. PawReel never custodies
funds, never sees payment details, and takes no cut.

## How it works

- **Static site, no backend.** No server, no database, no accounts,
  no API keys. State lives in `localStorage`.
- **On-device ML** via ONNX Runtime Web (WASM): both models run on
  the user's phone/laptop, so inference costs nothing per request.
- **Reel rendering** on canvas + MediaRecorder; QR codes generated
  client-side by a dependency-free encoder.
- First load **6.16 MB gzip** (app + runtime + both models), cached
  afterwards.

## Measured model numbers

Both models are trained on the competition starter data; the public
Kaggle notebook retrains and exports the exact artifacts this app
loads, with baselines and ablations.

| Model | Validation | Result | Baseline |
|---|---|---|---|
| Photo appeal CNN (MobileNetV3-Small multi-task, score + 12 flags) | 5-fold CV | **RMSE 19.22**, R² 0.13 | mean RMSE 20.59 |
| Coaching flags | 5-fold OOF AUC | Collage 0.96, Human 0.94, Eyes 0.75, Face 0.76 (Action 0.57 — not used) | — |
| Adoption urgency (LightGBM, 150 trees) | **GroupKFold by RescuerID** (leakage-safe) | **QWK 0.328**, slow-adoption **AUC 0.692**, Brier 0.222 calibrated | majority QWK ≈ 0 |
| Non-pet guard (32 prototypes on CNN embedding) | held-out pet photos | false-reject **2.2%**, false-accept **0/840** synthetic non-pet | — |

Honest framing: photo appeal is only weakly predictable (R² 0.13) —
the score is guidance, the coaching tips are the product. Urgency
probabilities rank pets for promotion; they are not promises about
individual animals.

## Cost model

| Item | Cost per 1,000 users |
|---|---|
| Hosting (static, GitHub Pages) | $0 |
| Inference (user's device) | $0 |
| Backend / database / paid APIs | none — $0 |
| Bandwidth | ≈ 6.2 GB first-load, then cached |
| **Total operating cost** | **≈ $0.00 per 1,000 users** |

Against that, a cautious labelled scenario — 1,000 reel viewers
converting at 0.5–2% with an average RM20 gift — is RM100–400 raised
per 1,000 viewers. Conversion figures are scenarios, not measurements;
the cost side is measured from the actual bundle.

## Licence

Code: **MIT**. Models derive from the PetFinder.my AI Fur Good
competition starter data under its terms (non-commercial / competition
use); demo pets shown in the app/video are labelled starter-data
samples or fictional profiles. If this entry wins, code and docs are
released under the winner licence (Apache 2.0/MIT code, CC BY 4.0
docs) with training + inference reproduction instructions in the
notebook.

## Try it

Open the live demo, load a sample pet or upload your own photo, and
make a reel: https://viralovaai.github.io/pawreel-studio/
