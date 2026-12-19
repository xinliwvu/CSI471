# CSI-471/571 web decks: week 2

Two interactive lecture decks for *Image acquisition and perception*, rebuilt from `Powerpoint Slides/02_Acquisition_Perception/image_acquisition.pptx` and `image_perception.pptx`.

| File | Day | Slides | Live panels | Predict prompts | Quick-check questions |
|---|---|---|---|---|---|
| `week02-mon.html` | Monday: Image acquisition | 33 | 27 | 12 | 5 |
| `week02-wed.html` | Wednesday: Image perception | 38 | 33 | 23 | 6 |

Each deck is one self-contained file of about 170 KB: no build step, no libraries, no image files. Two Google Fonts are optional; without them the deck uses system fonts. Every picture is drawn by the page's own script, so the decks can be posted publicly.

## Link them from the homepage

In `Homepage/index.html`, find week 2 in the `WEEKS` list and add `href` to the two decks:

```js
mon:{t:'Image acquisition', s:'Sampling, quantization, Bayer filters, MRI k-space, HDR', href:'decks/week02-mon.html'},
wed:{t:'Image perception', s:'Color, contrast and optical illusions', href:'decks/week02-wed.html'},
```

That assumes this `decks/` folder sits beside `index.html`, as the homepage README suggests.

## Set the links inside each deck

Near the end of each file, the script block that starts with `THIS DECK` opens with:

```js
const LINKS = {
  home: '../index.html',   // the "CSI-471/571" label in the bottom bar
  notebook: '',            // paste the Colab or GitHub address of the notebook
  next: 'week02-wed.html'  // (Monday) or prev: 'week02-mon.html' (Wednesday)
};
```

A link with an empty address is hidden. "Open the notebook" on each summary slide stays hidden until `notebook` is filled in.

## Presenting

| Key | Action |
|---|---|
| `→` `Space` `PageDown` | next slide (most clickers send PageDown) |
| `←` `PageUp` | previous slide |
| `Home` `End` | first, last slide |
| `O` | list of all slides |
| `F` | full screen |
| `T` | light or dark |
| `Esc` | leave a slider, so the arrow keys move slides again |

- A slide's address ends in its name, for example `week02-mon.html#demosaic`, so you can link straight to one slide from Brightspace or an assignment.
- Slides keep a 16:9 shape on any projector. Below 720 px wide (phones) each slide becomes a scrolling page.
- Animations run only on the slide being shown. Viewers who ask their system for reduced motion get them paused, with a Play button.
- Answers sit behind "Reveal", so the predict-first questions work in class. Quick-check questions are four-option multiple choice and can be copied into a polling tool as they are.
- The neuron slide (Wednesday) can click like Hubel and Wiesel's loudspeaker. Sound is off until you tick the box.

## Editing

Each file has four parts, in this order:

1. **Tokens** (`<style>` in `<head>`): colours and fonts, shared with the homepage. Monday's accent is the homepage red, Wednesday's the homepage green.
2. **Engine styles and slides**: every slide is a `<section class="slide" id="name" data-sec="Section" data-t="Title in the slide list">`. Text is plain HTML.
3. **Engine script** (`DECK ENGINE`): navigation, plotting, the FFT, the drawn test scene, the Shepp–Logan phantom, the Bayer and HDR code. It is identical in both files.
4. **This deck's script** (`THIS DECK`): `LINKS`, then one entry per live slide, `DEMO['slide-id'] = root => { ... }`. A slide without an entry is simply static.

To change wording, edit the HTML of the slide. To remove a slide, delete its `<section>`; the slide list, the counter and the links adjust. To start another week's deck, copy one of these files, keep parts 1 and 3, and replace the slides and part 4.

Useful building blocks:

```html
<div class="ask"><b>Predict first</b><p>Question…</p>
  <details class="ans"><summary>Reveal</summary><p>Answer…</p></details></div>

<div class="qc" data-a="2"><p class="q">Question…</p>      <!-- data-a: index of the right option, from 0 -->
  <div class="opts"><button>…</button><button>…</button><button>…</button><button>…</button></div>
  <p class="why" hidden>Explanation shown after an answer.</p></div>

<div class="py"><pre>print('a Python block with a Copy button')</pre></div>
```

## What changed from the PowerPoint decks

- **Python instead of MATLAB.** Code on the slides is NumPy and OpenCV and matches the `Acquisition_Python` and `Perception_Python` notebooks (GRBG Bayer phase, `cv2.COLOR_BayerGB2RGB`, `np.all(x == 120, axis=2)`, `np.unique(..., axis=0)`).
- **Drawn pictures instead of borrowed ones.** Textbook figures, web photos, portraits, product shots and the video clips were not copied. Their content is carried by simulations: a drawn test scene, a Shepp–Logan phantom for MRI and CT, a drawn checker-shadow figure whose squares A and B are both exactly 120, a generated colour plate, a generated autostereogram, and so on.
- **Shorter.** 65 and 80 slides became 33 and 38. Not carried over: the Nobel portraits, the camera sample photos, beauty and dual cameras as separate slides, the radar surface-type figure, the neuron photographs, the scanner photos, the Tesla screenshot, and the face images for deepfakes, morphing and real-versus-fake (those topics are described in words).
- **Added.** Photon (shot) noise and SNR = √N, used to answer the motion-blur question; a local tone-mapping operator; SENSE-style unfolding for parallel MRI; filtered back-projection for CT; a metamer-matching task; a "mystery neuron" for simple and complex cells; convolution and pooling; chroma blurring for perceptual coding; equal-MSE distortions with SSIM; a demosaicing-trace forgery detector that reuses Monday's Bayer code.
- **Corrected or updated.** Please check these against your own intent:
  - Gibson's line is given as published: "We must perceive in order to move, but we must also move in order to perceive" (1979).
  - "Illuminance and reflectance images are not arbitrary functions…" is presented as Land and McCann's *idea* (Retinex, 1971), not as a quotation from them.
  - "No commercial display is HDR" became "even HDR screens show far less range than a sunlit scene".
  - "Lack of video mode" was dropped from the SLR drawbacks; the slide now contrasts SLR with mirrorless.
  - The LiDAR quotation was replaced by a plain statement of the camera-only versus LiDAR debate.
  - The Neocognitron is dated 1980 (the English-language paper).
  - The swirling "stress test" image is described as an internet myth and a peripheral drift illusion.
  - The dress survey figures are those of Lafer-Sousa, Hermann and Conway (2015): 57% blue/black, 30% white/gold, 11% blue/brown, of 1,401 people.
  - Evolution is put at "hundreds of millions of years" and development at "the first years of life".

## Sources for numbers and methods

Gonzalez and Woods, *Digital Image Processing* (eye geometry, receptor counts, visible range, image formation model). E. H. Adelson (lightness and brightness definitions, checker shadow). Hofer et al., *J. Neuroscience* 2005 (L:M cone ratios). Wyman, Sloan and Shirley 2013 (analytic CIE 1931 colour-matching functions). Machado, Oliveira and Fernandes 2009 (colour-blindness simulation). Debevec and Malik 1997; Reinhard et al. 2002 (HDR). Wang et al. 2004 (SSIM). Ledig et al. 2017 (super-resolution table). Popescu and Farid 2005; Lukáš, Fridrich and Goljan 2006 (forensics). Curves marked "approximate" or "illustrative" on the slides are smooth models, not measured data.

## How they were checked

Every slide of both decks was opened in headless Chrome at 1280 × 720, 1920 × 1080, 1024 × 768 and 390 × 844, in light and dark themes, with no script errors and no content outside the slide. Keyboard, slide list, deep links and a sample of controls on 24 slides were exercised. Numerical pieces were verified: the FFT and Bessel function against SciPy, the phantom's analytic spectrum against its FFT, the stereogram's encoded shift, the demosaicing code on a smooth test image.

Not checked: Safari and Firefox, a real projector, touch input on a phone, and the Google Fonts versions of the typefaces (the test machine had no internet, so fallback fonts were used; line breaks may differ slightly).
