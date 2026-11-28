# CMSN Performance: App Review Notes (version 1.0, build 7)

Paste the "Notes for the reviewer" section into App Store Connect → App
Review Information → Notes. The rest of this file is the source for answers
to follow-up questions from App Review.

## Notes for the reviewer

CMSN Performance is a fully native iPhone app (SwiftUI) with an Apple Watch
companion (watchOS, SwiftUI). It is a training log: strength workouts, runs,
nutrition, and a weekly CMSN score.

- No account and no sign-in. Nothing to log in to; no demo account is needed.
- Data stays on the device. Everything is stored locally with SwiftData.
  There is no CMSN server, no analytics SDK, and no ad tracking.
- One network service. Barcode scans and food searches send the barcode
  number or search text to Open Food Facts (world.openfoodfacts.org), a
  non-profit public food database, to fetch nutrition facts. The app makes
  no other network requests. Legal and support pages open
  earnyourcmsn.com in Safari.
- No in-app purchase in this build. Every feature is free. There is no
  paywall and no subscription screen.
- The Apple Watch companion is free. Start a run on the watch; the finished
  run is saved to Apple Health on the watch and copied to the iPhone's Run
  history over WatchConnectivity.
- Every feature in this build is reachable; nothing is switched on remotely,
  by region, by date, or by account.

### Where things are

1. First launch: welcome screen → Get Started → short onboarding (name,
   training profile, equipment, optional limitations).
2. Today tab: readiness check, then the day's workout with set-by-set load
   suggestions, rest timer, and exercise substitutions. Finishing a session
   opens the session summary and score.
3. Run tab: Quick Start records an outdoor or indoor run (location, motion,
   optional heart-rate strap, optional Apple Health). Run history and shoes
   are on the same tab.
4. Nutrition tab: food log, barcode scanner, food search (Open Food Facts),
   Build a Meal, daily macro targets, and the training-day explanation.
5. Score tab: weekly CMSN score with its four weighted parts.
6. Library tab: education articles with cited sources, and the supplement
   education library.
7. Settings tab: name, body weight log, equipment, goals, Today's calendar
   switch, Export My Data, Delete Everything, Privacy, Support.

### Permissions and why

Each permission is requested only when the feature that needs it is used.
Every one can be denied without blocking the rest of the app.

| Permission | Asked when | Why |
| --- | --- | --- |
| Calendar (full access) | User turns on Today's calendar in Settings | Reads today's event titles to find a workout word (for example "Leg Day") and pick the split. Never creates or edits events. |
| Camera | User opens the barcode scanner | Reads food barcodes. Nothing is photographed or stored. |
| Location (when in use only) | User starts a run | Distance, pace, and route during an active run only. Stops when the run ends. The app never asks for Always access. |
| Motion | User starts an indoor run | Estimates treadmill distance from steps during that run. |
| Apple Health (read and write) | User starts or finishes a run | Reads heart rate and existing workouts so a run is not saved twice; writes the finished run. |
| Bluetooth | User turns on the heart-rate strap option | Connects to a strap during a run only. |
| Background audio | During a run | Spoken pace and distance cues while the screen is locked. |

The watch app asks for location, motion, and Apple Health for the same
run-only reasons. It also asks for when-in-use location only.

### Background modes and why

The iPhone app declares three background modes. Each one is used only
while a run is in progress, and none runs at any other time.

- location: keeps recording the route during an active run when the screen
  locks or a call comes in. Location is when-in-use only. The run is
  started in the foreground, and the app sets
  `allowsBackgroundLocationUpdates` for that run and clears it when the run
  ends. The blue location indicator shows while it is on.
- audio: plays the spoken run cues (pace and distance) during a run while
  the screen is locked.
- bluetooth-central: keeps the optional heart-rate strap connected during a
  run. Only used if the runner turns the strap option on.

### Health and medical disclaimer

CMSN is a training log and education tool, not medical advice. The
disclaimer appears:

- Settings → Support → "A Note On Health".
- Onboarding → Limitations step, above the body-area choices, and the
  safety lines below them.
- Library → Supplements: the footer on the library and on every
  supplement entry.
- Library education articles: the not-medical-advice note.
- Nutrition → restrictive diets: the fueling-ideas disclaimer.

Macro targets use the Mifflin–St Jeor equation (Mifflin MD, St Jeor ST et
al., Am J Clin Nutr 1990;51:241–7) with the conventional activity factors
(1.2 / 1.375 / 1.55 / 1.725). Protein targets cite ACSM 2016 and ISSN 2017.
Training-day energy uses the 2024 Adult Compendium of Physical Activities.
Sources are listed in the app next to the numbers they support.

## Answer for Guideline 4.3 (Spam) and 4.2.6 (App Generation Services)

CMSN Performance was designed and built in-house for the CMSN brand. It is
not made from a template, a white-label kit, or an app-generation service,
and no other app shares its code. Its value is original domain logic:

- The CMSN score engine: four weighted parts (work, consistency,
  progress, discipline and recovery) with anti-farming rules, for example a
  session only earns its completion points when the planned sets were
  actually attempted.
- Limitation-aware programming: when an athlete reports a body-area
  limitation, the program resolver reduces load for mild cases and
  substitutes or removes conflicting exercises for significant ones, and
  says why on screen.
- Set-by-set load suggestions from the athlete's own history (Epley e1RM
  and RPE-based progression), trimmed when readiness is low.
- Run tracking on iPhone and Apple Watch with auto-pause, splits, route,
  heart rate, and Apple Health sync.
- Nutrition targets from cited formulas, adjusted for the training that was
  actually logged that day, plus barcode lookup.
- Education content with cited sources (ACSM, ISSN, Compendium, Mifflin–St
  Jeor, NIH Office of Dietary Supplements).

## In-app purchase status

This build ships with no in-app purchase. The CMSN+ subscription products
(com.earnyourcmsn.app.plus.monthly and com.earnyourcmsn.app.plus.annual)
must not be attached to this version in App Store Connect. A later version
that adds CMSN+ will gate a real feature and update these notes.
