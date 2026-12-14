# Watershed Heroes — touchscreen site on an ESP32

**Try it online:** https://xintongli-0201.github.io/watershed-heroes/ (the lake lights only react when the site is opened from the ESP32)

Kids pick behaviors on a tablet. The ESP32 serves the website **and** changes the fiber-optic "algae" lights in the lake bowl to match.

```
docs/index.html                         the whole website (one file, all pictures are inline SVG, no internet needed)
firmware/WatershedHeroes/              Arduino sketch for the ESP32
  WatershedHeroes.ino                    Wi-Fi network + web server + lights
  web_index.h                            the website, gzipped (made by tools/build.py — don't edit)
tools/build.py                         packs docs/index.html into web_index.h
tools/serve.py                         test the site on a laptop without the ESP32
```

## Try it on a laptop

```bash
python3 tools/serve.py
```

Open http://localhost:8000. The terminal prints `LIGHTS -> green` and so on every time the real lights would change.

## Put it on the ESP32

1. Arduino IDE → Boards Manager: install **esp32 by Espressif** (3.x). Library Manager: install **Adafruit NeoPixel**.
2. After every change to `docs/index.html`, run:
   ```bash
   python3 tools/build.py
   ```
3. Open `firmware/WatershedHeroes/WatershedHeroes.ino`, choose **ESP32 Dev Module**, and upload.
4. On the tablet, join the Wi-Fi network **WatershedHeroes** (password `savethelake`), then open **http://192.168.4.1** in Safari or Chrome.
   Tip: on an iPad, use Share → **Add to Home Screen**. It then opens full screen, like an app.

At the top of the sketch you can change the network name and password, `LED_PIN` (default GPIO 5), `LED_COUNT` and `BRIGHTNESS`.

Size: the site is about 22 KB gzipped; the sketch uses about 74% of a standard 4 MB ESP32's app space.

## What the lights do

| Website moment | `/api/lake?state=` | Lights |
|---|---|---|
| Home, question, good answer | `clear` | calm blue ripple |
| Wrong answer, step 1 (1.3 s) | `green` | light green shimmer |
| Wrong answer, step 2 (2.6 s) | `verygreen` | deep murky green |
| Wrong answer, step 3 (3.9 s) | `hab` | teal + flashing warning yellow |
| "I promise!" | `party` | rainbow sparkle |

The color fades smoothly between states. If you use different lights (a single RGB LED, a servo valve, a pump relay…), only change `showLights()` in the sketch; the website doesn't need to change.

## Screens

Home (pick a place) → 2 questions per place (Forest, Farm, City) → a result for each answer → once all 3 places are done, the Water Promise card → celebration.

- Each answer card shows the action itself as an animated SVG scene: who is doing what, with which object (a poop bag, a trash bin, a scoop of plant food, a water trough, a compost bin, a storm drain marked "DRAINS TO CREEK"…). Right and wrong cards are drawn the same way — no check marks or sad faces — so kids decide from the action, not from hints.
- A wrong answer plays the lake turning green step by step and ends on the HAB warning. "Fix it! Try again" goes back to the question.
- A place counts as done when both of its questions were answered correctly.
- No voice-over: the site makes no sound.
- If nobody touches the screen for 2 minutes, it resets for the next kid.
- The page scales to any screen size, keeping the 1180×820 tablet layout.

## Answer-card scenes

| Question | Card | Scene |
|---|---|---|
| Forest 1 — Biscuit's poop | Scoop the poop! | Kid picks up the poop with a green bag; dashed arrow to the trash bin |
| | Leave it on the grass | Kid walks the dog away; the poop stays by the stream, with smell lines and flies |
| Forest 2 — picnic trash | Pack them up for the bin | Clean picnic blanket; a wrapper drops into the open bin |
| | Toss them in the stream | Kid throws a wrapper in an arc into the stream; trash floats on the water |
| Farm 1 — plant food | Just enough | Farmer sprinkles one small scoop at the corn |
| | A whole lot! | A whole sack pours out into a pile that buries the corn and rolls away |
| Farm 2 — thirsty cows | From a water trough | Cow drinks from a trough; a fence keeps it out of the stream |
| | Walk into the stream | Cow stands in the stream and drinks; muddy water, poop floats away |
| City 1 — raked leaves | Put them in the green bin | Kid tips a basket of leaves into the COMPOST bin |
| | Sweep them into the drain | Kid sweeps leaves into the storm drain marked "DRAINS TO CREEK" |
| City 2 — yellow lawn | Just a little | Grown-up sprinkles a small cup; kid points at the LAWN FOOD bag |
| | Pour on the whole bag | Kid tips the whole bag over; a pile of lawn food rolls off the lawn |

The scenes live in the `ACT` table in `docs/index.html` (drawn by small helpers like `kid()`, `dog()`, `cow()`, `bin()`, `sack()`, `corn()`). The question banners and result screens still use the blob characters.
