# CSI-471/571 Introduction to Computer Vision: course homepage

The public homepage for CSI-471/571 (Spring 2027) at the University at Albany, SUNY. It is one self-contained file, `index.html`, with no build step and no dependencies. Two Google Fonts are optional; if they don't load, the page falls back to system fonts.

The page is a companion to Brightspace. The current syllabus, handouts, submissions, grades and announcements stay on Brightspace, and the page says so. If the two disagree, Brightspace is correct.

## What the page contains

| Section | Content | Where to edit |
|---|---|---|
| Header | Course title, meeting time and room, instructor, office hours, email, TA, and an eye drawn as a Bayer colour-filter mosaic | HTML near the top (`<header>`) |
| Brightspace notice and weekly rhythm | Monday deck, Wednesday deck, hands-on activity, assignments | HTML, first `<section>` |
| Semester schedule | 15 weeks; each week has a topic, two interactive web decks, one hands-on activity and optional tags (CA releases, midterm, presentations) | `WEEKS` list in the script |
| Assessment | Homework 30 %, midterm 30 %, final project 30 %, engagement 10 %; grading scale; AI-use and CSI-571 notes | `PARTS` list in the script and HTML |
| Learning objectives, textbook, prerequisites | From the Spring 2027 syllabus | HTML |
| Policies | Attendance, disabilities, academic integrity, responsible computing, incompletes | HTML |

## Updating the schedule

Everything in the schedule comes from the `WEEKS` list at the bottom of `index.html`, under the comment `EDIT HERE`. Each week looks like this:

```js
{topic:'Image acquisition and perception', sub:'Sensors, sampling and the eye', tags:[['ca','CA1 released']],
 mon:{t:'Image acquisition', s:'Sampling, quantization, Bayer filters, MRI k-space, HDR'},
 wed:{t:'Image perception', s:'Color, contrast and optical illusions'},
 act:{t:'Bayer mosaics and illusions', s:'Acquisition and Perception notebooks', ready:1}},
```

| Field | Meaning |
|---|---|
| `topic`, `sub` | Week title and one-line summary |
| `mon`, `wed` | The two interactive web decks: title `t`, one-line description `s` |
| `act` | The hands-on activity (a Python notebook): title `t`, description `s` |
| `href` | **Add a link:** `mon:{t:'…', s:'…', href:'https://…'}`. The title becomes clickable. Items without `href` show "Link coming". |
| `ready:1` | Marks an activity whose notebook exists but is not linked yet ("Notebook ready · link coming"). Remove it once `href` is set. |
| `tags` | Optional labels under the topic: `['ca','…']` in blue for assignments, `['ex','…']` in red for exams and presentations |

Weeks are numbered by their position in the list. To move the midterm (currently week 9, "the week after spring recess"), move its `tags` entry to another week.

### Highlighting the current week

Set `FIRST_MONDAY` to the Monday of week 1, for example `const FIRST_MONDAY = '2027-01-25';`. The page then highlights the current week and marks it "This week". Leave it as `''` to show no highlight.

### Linking materials

Hands-on activities can link to:

- **Colab:** upload the notebook to GitHub, then use `https://colab.research.google.com/github/<user>/<repo>/blob/main/<path>.ipynb`. Students open and run it without installing anything. Notebooks that read a `data/` folder need the folder in the same repository; add a first cell that clones the repository or downloads the data.
- **GitHub:** link to the notebook file or its folder, for students who work locally (`pip install -r requirements.txt`).
- **Brightspace:** link to the content item. Students must be signed in.

Interactive web decks can be published anywhere that serves HTML, for example this repository (`decks/week02-mon.html`) or claude.ai artifacts shared by link. A claude.ai artifact opens only for people it has been shared with, so share it before linking it.

## Hosting on GitHub Pages

1. Create a repository (for example `csi471-571`) and add `index.html` and this `README.md` at the top level.
2. In the repository's **Settings → Pages**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`.
3. After a minute the page is live at `https://<user>.github.io/csi471-571/`. Every push to `main` updates it.

Suggested layout once materials are added:

```
index.html          the homepage
README.md           this file
decks/              interactive web decks, e.g. week02-mon.html
notebooks/          hands-on notebooks, one folder per activity, each with its data/
```

The page also works from a university web server or opened directly from disk, since it needs no server-side code.

## Design notes

- **Theme:** follows the viewer's system light/dark setting. Colours are CSS variables at the top of the `<style>` block: `--red` (Monday decks, exams), `--green` (Wednesday decks), `--blue` (activities, assignments).
- **Phones:** the schedule table turns into one card per week below 700 px. The page has no horizontal scrolling down to 400 px.
- **Header image:** an SVG drawn by the script, so it needs no image file. Each square passes only red, green or blue light (RGGB layout), the way a camera sensor records colour.
- **Private data:** the page stores nothing and sends nothing. There is no tracking or analytics.

## Source

Facts come from the *CSI-471/571 Introduction to Computer Vision Syllabus, Spring 2027*. Weekly topics follow the course's PowerPoint folders (01–15), with interpolation and enhancement combined into one week, local and nonlocal denoising combined into another, and 3D vision placed before the final-project presentations. If the syllabus changes, update the matching HTML and keep Brightspace and the page in step.

Instructor: Xin Li, Department of Computer Science, University at Albany, SUNY.
