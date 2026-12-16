<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>CSI-471/571 Computer Vision</title>
<meta name="description" content="Course homepage for an introductory computer vision class (CSI-471/571, Spring 2027). A pixel-mosaic eye heads the page, followed by course facts, the weekly rhythm, a fifteen-week schedule table with two interactive lecture decks and one hands-on Python activity per week, assessment weights, learning objectives and policies. Also called a class website, syllabus page or course companion page.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Archivo:wght@400;500;600;700;800&family=Source+Serif+4:opsz,wght@8..60,400;8..60,600&display=swap">
<style>
:root{color-scheme:light dark;
  --bg:light-dark(#fbfaf7,#101216);--panel:light-dark(#ffffff,#171a20);--soft:light-dark(#f2f1ec,#1e222a);
  --ink:light-dark(#15171c,#eef0f4);--ink2:light-dark(#4b505b,#b3b9c5);--ink3:light-dark(#7a808c,#848b98);
  --rule:light-dark(#e2e0d9,#2b303a);
  --hero:#11141b;--heroink:#f3f4f7;--heroink2:#aab1bf;
  --blue:light-dark(#2347c9,#7f9bff);--red:light-dark(#c8283c,#ff7b8a);--green:light-dark(#1f7a4d,#5fd39a)}
:root[data-theme=light]{color-scheme:light}:root[data-theme=dark]{color-scheme:dark}
*{box-sizing:border-box;min-width:0}
body{margin:0;background:var(--bg);color:var(--ink);font:16.5px/1.55 "Source Serif 4",Georgia,serif;overflow-x:clip}
h1,h2,h3,h4,.sans,table,button,.fact,.pill{font-family:Archivo,"Helvetica Neue",Arial,sans-serif}
a{color:var(--blue);text-underline-offset:2px}
:focus-visible{outline:2px solid var(--red);outline-offset:2px}
.band{padding-block:clamp(28px,4vw,56px);padding-left:max(5vw,16px,env(safe-area-inset-left,0px));padding-right:max(5vw,16px,env(safe-area-inset-right,0px))}
.in{max-width:1240px;margin:0 auto}

/* hero */
header.band{background:var(--hero);color:var(--heroink);margin-top:calc(-1*env(safe-area-inset-top,0px));padding-top:calc(env(safe-area-inset-top,0px) + clamp(28px,4vw,56px))}
.hero{display:grid;grid-template-columns:minmax(0,1.05fr) minmax(0,1fr);gap:clamp(20px,4vw,56px);align-items:center}
@media(max-width:820px){.hero{grid-template-columns:1fr}}
.where{color:var(--heroink2);font-size:15px;margin:0}
h1{font-weight:800;font-size:clamp(34px,5.4vw,54px);line-height:1.04;margin:10px 0 12px;letter-spacing:-.02em}
.lede{color:#d5d9e2;font-size:18px;margin:0 0 22px;max-width:34em}
.facts{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:14px 22px;border-top:1px solid #2c323e;padding-top:18px}
.fact b{display:block;font-size:13px;font-weight:600;color:var(--heroink2)}
.fact span,.fact a{font-size:15.5px;color:var(--heroink)}
.mosaic{width:100%;aspect-ratio:16/10;display:block;border-radius:6px}
.cap{font-size:13.5px;color:var(--heroink2);margin:8px 0 0;font-family:Archivo,sans-serif}

h2{font-weight:700;font-size:clamp(24px,3vw,30px);letter-spacing:-.01em;margin:0 0 6px}
.sub{color:var(--ink2);margin:0 0 22px;max-width:46em}
section+section{border-top:1px solid var(--rule)}

/* rhythm */
.rhythm{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,220px),1fr));gap:16px}
.rc{background:var(--panel);border:1px solid var(--rule);border-radius:8px;padding:18px}
.rc h3{font-size:18px;margin:0 0 6px;font-weight:700;display:flex;gap:10px;align-items:center}
.rc p{margin:0;color:var(--ink2);font-size:15.5px}
.sw{width:14px;height:14px;border-radius:3px;flex:none}

/* schedule */
.tw{overflow-x:auto;border:1px solid var(--rule);border-radius:10px;background:var(--panel)}
table{border-collapse:collapse;width:100%;font-size:15px}
th{text-align:left;font-size:13.5px;font-weight:600;color:var(--ink3);padding:12px 14px;border-bottom:1px solid var(--rule);background:var(--soft)}
td{padding:14px;border-bottom:1px solid var(--rule);vertical-align:top}
tr:last-child td{border-bottom:0}
td.wn{font-weight:800;font-size:22px;color:var(--ink3);width:56px;font-variant-numeric:tabular-nums}
td.tp b{display:block;font-size:16.5px;font-weight:700;line-height:1.25}
td.tp span{display:block;color:var(--ink2);font-size:14px;margin-top:3px;font-family:"Source Serif 4",Georgia,serif}
td.tp .tag,.tag{display:inline-block;width:auto;font-family:Archivo,sans-serif;margin-top:7px;padding:2px 8px;border-radius:4px;font-size:12.5px;font-weight:600}
.tag.ex{background:color-mix(in srgb,var(--red) 14%,transparent);color:var(--red)}
.tag.ca{background:color-mix(in srgb,var(--blue) 12%,transparent);color:var(--blue)}
tr.now td{background:color-mix(in srgb,var(--red) 6%,var(--panel))}
tr.now td.wn{color:var(--red)}
.item{display:flex;gap:10px;align-items:flex-start}
.item i{width:10px;height:10px;border-radius:2px;margin-top:6px;flex:none}
.item .t{font-weight:600;line-height:1.3}
.item .t a{color:var(--ink);text-decoration-color:var(--blue)}
.item .s{display:block;font-size:13px;color:var(--ink3);font-weight:400;margin-top:2px}
.item .s.ok{color:var(--green)}
@media(max-width:700px){table{font-size:14px}.stack thead{display:none}.stack tr{display:grid;padding-block:10px;border-bottom:1px solid var(--rule)}.stack td{display:flow-root;border:0;padding:5px 14px;padding-inline-start:calc(14px + 7.5em);text-align:start}.stack td::before{content:attr(data-l);float:inline-start;width:7em;margin-inline-start:-7.5em;color:var(--ink3);font-size:13px;font-weight:600}.stack td:empty{display:none}td.wn{width:auto;font-size:18px}}

/* assessment */
.grid2{display:grid;grid-template-columns:minmax(0,1.3fr) minmax(0,1fr);gap:32px}
@media(max-width:820px){.grid2{grid-template-columns:1fr}}
.bars{display:grid;gap:14px}
.bar .lab{display:flex;justify-content:space-between;gap:12px;font-family:Archivo,sans-serif;font-weight:600}
.bar .lab span:last-child{font-size:20px;font-weight:800}
.bar .tr{height:12px;background:var(--soft);border-radius:3px;overflow:hidden;margin:6px 0 4px;display:flex}
.bar .tr i{display:block;height:100%}
.bar p{margin:0;color:var(--ink2);font-size:14.5px}
.scale{background:var(--panel);border:1px solid var(--rule);border-radius:8px;padding:18px}
.scale h3{margin:0 0 10px;font-size:17px}
.scale dl{display:grid;grid-template-columns:auto 1fr;gap:4px 16px;margin:0;font-size:15px}
.scale dt{font-family:Archivo,sans-serif;font-weight:700}
.scale dd{margin:0;color:var(--ink2)}
.note{background:var(--panel);border:1px solid var(--rule);border-radius:8px;padding:16px 18px;margin-top:18px;color:var(--ink2);font-size:15.5px}
.note strong{color:var(--ink)}

.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,240px),1fr));gap:16px}
.card{background:var(--panel);border:1px solid var(--rule);border-radius:8px;padding:18px}
.card h3{margin:0 0 6px;font-size:17px}
.card p{margin:0;color:var(--ink2);font-size:15px}
.pol{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,270px),1fr));gap:22px 32px}
.pol h3{font-size:16px;margin:0 0 6px}
.pol p{margin:0;color:var(--ink2);font-size:15px}
footer.band{background:var(--hero);color:var(--heroink2);font-size:14px;font-family:Archivo,sans-serif}
footer p{margin:0}
</style>
</head>
<body>
<header class="band">
 <div class="in hero">
  <div>
   <p class="where sans">University at Albany · Department of Computer Science · Spring 2027</p>
   <h1>CSI-471/571 Introduction to Computer Vision</h1>
   <p class="lede">From the photons that reach a sensor to machines that detect, recognize and track what they see. Fifteen weeks of theory and hands-on Python, ending in a team project.</p>
   <div class="facts">
    <div class="fact"><b>Meets</b><span>Mon &amp; Wed · 8:00–9:20 am</span></div>
    <div class="fact"><b>Room</b><span>Catskill 130</span></div>
    <div class="fact"><b>Instructor</b><span>Xin Li, Professor</span></div>
    <div class="fact"><b>Office hours</b><span>Mon &amp; Wed 9:30–10:00 am, HU-25 (office UAB-413)</span></div>
    <div class="fact"><b>Email</b><a href="mailto:xli48@albany.edu">xli48@albany.edu</a></div>
    <div class="fact"><b>TA / peer educators</b><span>To be announced</span></div>
   </div>
  </div>
  <div>
   <svg class="mosaic" id="mosaic" role="img" aria-label="An eye drawn as a Bayer colour-filter mosaic: each square records only red, green or blue light"></svg>
   <p class="cap">What a camera sensor actually records: one colour per pixel, through a Bayer filter. Week 2 shows how a full-colour image is rebuilt from it.</p>
  </div>
 </div>
</header>

<main>
<section class="band"><div class="in">
 <h2>Brightspace is the system of record</h2>
 <p class="sub">The current syllabus, assignment handouts, submissions, grades and announcements live in Brightspace. This page is the public companion: the schedule at a glance and the interactive materials used in class. If the two disagree, Brightspace is correct. This is not an online course; attendance and participation are required.</p>
 <div class="rhythm">
  <div class="rc"><h3><i class="sw" style="background:var(--red)"></i>Monday deck</h3><p>The week's concept, built from a concrete problem, with predict-then-reveal demos and quick in-class questions.</p></div>
  <div class="rc"><h3><i class="sw" style="background:var(--green)"></i>Wednesday deck</h3><p>The method in depth, then how modern learning-based systems approach the same problem.</p></div>
  <div class="rc"><h3><i class="sw" style="background:var(--blue)"></i>Hands-on activity</h3><p>A Python notebook (Jupyter or Colab) where you run, break and fix the week's algorithms on real images.</p></div>
  <div class="rc"><h3><i class="sw" style="background:var(--ink3)"></i>Assignments</h3><p>Five computer assignments released through the first half of the term, each building on the notebooks you have already run.</p></div>
 </div>
</div></section>

<section class="band" id="schedule"><div class="in">
 <h2>Semester schedule</h2>
 <p class="sub">Tentative; Brightspace has the current version. Links go live as each week is taught.</p>
 <div class="tw"><table class="stack" id="sched">
  <thead><tr><th>Week</th><th>Topic</th><th>Monday deck</th><th>Wednesday deck</th><th>Hands-on activity</th></tr></thead>
  <tbody></tbody>
 </table></div>
</div></section>

<section class="band"><div class="in">
 <h2>Assessment</h2>
 <p class="sub">The final grade is a weighted average of four components.</p>
 <div class="grid2">
  <div>
   <div class="bars" id="bars"></div>
   <div class="note"><p style="margin:0"><strong>Using AI.</strong> You are encouraged to use AI tools such as ChatGPT or Claude for the assignments and the project. They are not allowed during the midterm exam.</p>
   <p style="margin:8px 0 0"><strong>Graduate students (CSI-571)</strong> are assessed more on theory, through the final project report and presentation, and must include a self-chosen research element in their project.</p></div>
  </div>
  <div class="scale">
   <h3>Grading scale</h3>
   <dl id="scale"></dl>
   <p style="font-size:14px;color:var(--ink3);margin:14px 0 0">All requirements must be completed to pass. Final grades are computed from the weights above and are not negotiable; per department policy, no additional work or re-examination is allowed after final grades are assigned.</p>
  </div>
 </div>
</div></section>

<section class="band"><div class="in">
 <h2>What you will be able to do</h2>
 <p class="sub">By the end of the course you will:</p>
 <div class="cards">
  <div class="card"><h3>Low-level vision</h3><p>Explain and implement image acquisition, perception, filtering, morphology and geometric transformations.</p></div>
  <div class="card"><h3>Mid-level vision</h3><p>Segment images, register them and estimate optical flow.</p></div>
  <div class="card"><h3>High-level vision</h3><p>Detect, recognize and track objects, with classical and learning-based methods.</p></div>
  <div class="card"><h3>Connections</h3><p>Relate computer vision to graphics, image and video processing, and multimedia computing.</p></div>
  <div class="card"><h3>Build systems</h3><p>Program practical computer vision systems in Python.</p></div>
 </div>
 <div class="note"><p style="margin:0"><strong>Textbook.</strong> R. C. Gonzalez and R. E. Woods, <em>Digital Image Processing</em>, 4th ed., 2017 (ISBN 978-0133356724; other editions are fine). Optional: D. A. Forsyth and J. Ponce, <em>Computer Vision: A Modern Approach</em>. <strong>Prerequisites:</strong> linear algebra, introductory Python programming, statistics and probability.</p></div>
</div></section>

<section class="band"><div class="in">
 <h2>Policies</h2>
 <div class="pol">
  <div><h3>Attendance and lateness</h3><p>Attend every class and arrive on time; do not enter late or leave early without approval. Attendance is taken at every meeting, and each unexcused absence costs one point of the engagement grade. Laptops are fine for note-taking when not disruptive. <a href="http://www.albany.edu/health_center/medicalexcuse.shtml">Medical excuse policy</a></p></div>
  <div><h3>Students with disabilities</h3><p>Reasonable accommodations are provided for documented disabilities. Contact the Disability Resource Center (Campus Center 137, 518-442-5490), which verifies the disability and recommends accommodations. <a href="http://www.albany.edu/disability/faculty-staff.shtml">Reasonable Accommodation Policy</a></p></div>
  <div><h3>Academic integrity</h3><p>Know the University's standards; ignorance, unintentional error and academic pressure are not excuses. Plagiarism and other dishonesty are punished. <a href="http://www.albany.edu/undergraduate_bulletin/regulations.html">Undergraduate Bulletin</a> · <a href="https://www.albany.edu/graduatebulletin/requirements_degree.htm#standards_integrity">Graduate Bulletin</a></p></div>
  <div><h3>Responsible computing</h3><p>Read and apply the University's <a href="http://www.albany.edu/its/policies_responsible_use_of_IT.htm">Policy for the Responsible Use of Information Technology</a> in all course communication.</p></div>
  <div><h3>Incompletes</h3><p>Given only when circumstances beyond your control leave a substantial amount of work unfinished at the end of the term; the instructor decides whether one is warranted.</p></div>
 </div>
</div></section>
</main>

<footer class="band"><div class="in"><p>CSI-471/571 Introduction to Computer Vision · Spring 2027 · Xin Li · University at Albany, SUNY. Course materials are on Brightspace; this page is a companion and may lag behind it.</p></div></footer>

<script>new MutationObserver(()=>{for(const c of document.querySelectorAll('.stack td:not([data-l])')){let i=0,p=c;while(p=p.previousElementSibling)i+=p.colSpan;c.dataset.l=c.closest('table').rows[0].cells[i]?.textContent||''}}).observe(document,{childList:true,subtree:true})</script>
<script>
{
/* ------------------------------------------------------------------
   EDIT HERE.
   FIRST_MONDAY: the Monday of Week 1 as 'YYYY-MM-DD' highlights the
   current week; leave '' to show no highlight.
   In WEEKS, each deck/activity has a title t, a one-line note s and a
   link href. Paste a link into href and the item becomes clickable;
   an empty href shows "Link coming".
   ------------------------------------------------------------------ */
const FIRST_MONDAY = '';

const WEEKS = [
 {topic:'Course introduction', sub:'What vision is for, and images as arrays',
  mon:{t:'What is computer vision?', s:'From pixels to perception: a tour of the field'},
  wed:{t:'Python for vision', s:'NumPy, images, Jupyter and Colab'},
  act:{t:'Images are arrays', s:'Intro notebook: load, slice, plot and threshold', ready:1}},
 {topic:'Image acquisition and perception', sub:'Sensors, sampling and the eye', tags:[['ca','CA1 released']],
  mon:{t:'Image acquisition', s:'Sampling, quantization, Bayer filters, MRI k-space, HDR'},
  wed:{t:'Image perception', s:'Color, contrast and optical illusions'},
  act:{t:'Bayer mosaics and illusions', s:'Acquisition and Perception notebooks', ready:1}},
 {topic:'Interpolation and enhancement', sub:'Resampling and making images look better', tags:[['ca','CA2 released']],
  mon:{t:'Image interpolation and super-resolution', s:'Bilinear, bicubic, edge-directed and learned upscaling'},
  wed:{t:'Image enhancement', s:'Point operations, histogram equalization, CLAHE, low-light'},
  act:{t:'Zoom, warp and equalize', s:'Interpolation and Enhancement notebooks', ready:1}},
 {topic:'Filtering and denoising', sub:'Local and nonlocal image models', tags:[['ca','CA3 released']],
  mon:{t:'Convolution, Fourier and local filters', s:'Linear filtering, frequency domain, median and Wiener'},
  wed:{t:'Nonlocal and learned denoising', s:'Nonlocal means, BM3D, deep denoisers'},
  act:{t:'Denoising lab', s:'Denoise and TWSC notebooks', ready:1}},
 {topic:'Inverse problems', sub:'Undoing blur and filling holes', tags:[['ca','CA4 released']],
  mon:{t:'Deblurring and inpainting', s:'PSF, inverse and Wiener filtering, regularization'},
  wed:{t:'Learning to deblur and inpaint', s:'DeepDeblur, NAFNet, diffusion inpainting'},
  act:{t:'Inverse vs. Wiener filtering', s:'Deblur a motion-blurred photo and a star field'}},
 {topic:'Edges, corners and features', sub:'Where the information in an image lives',
  mon:{t:'Edge detection', s:'Gradients, Sobel, Laplacian of Gaussian, Canny'},
  wed:{t:'Corners and local features', s:'Harris, SIFT and feature matching'},
  act:{t:'Canny, Harris and SIFT matching', s:'Match features across two photos'}},
 {topic:'Image segmentation I', sub:'Grouping pixels by statistics and graphs', tags:[['ca','CA5 released']],
  mon:{t:'Clustering and EM segmentation', s:'k-means, Gaussian mixtures, expectation-maximization'},
  wed:{t:'Graph-based segmentation', s:'Normalized cuts and graph cuts'},
  act:{t:'k-means and graph-cut segmentation', s:'Segment the same images two ways'}},
 {topic:'Image segmentation II', sub:'Contours, morphology and deep networks',
  mon:{t:'Active contours and level sets', s:'PDE-based segmentation and mathematical morphology'},
  wed:{t:'Deep semantic segmentation', s:'FCN, U-Net, dilated convolution, transformers'},
  act:{t:'Watershed and a pretrained segmenter', s:'Count and outline objects automatically'}},
 {topic:'Midterm', sub:'Review, exam, and the final project', tags:[['ex','Midterm exam · Wednesday (week after spring recess)']],
  mon:{t:'Midterm review', s:'What to expect, and practice problems'},
  wed:{t:'Final project kickoff', s:'Topics, teams and milestones (after the exam)'},
  act:{t:'Practice midterm', s:'A past exam, in Python, with time limit', ready:1}},
 {topic:'Object detection', sub:'Finding things of known shape or class',
  mon:{t:'Shape detection', s:'Template matching and the (generalized) Hough transform'},
  wed:{t:'Learning object detection', s:'Viola–Jones, YOLO and DETR'},
  act:{t:'Hough circles and a YOLO detector', s:'Detect coins, faces and everyday objects'}},
 {topic:'Visual recognition and motion', sub:'What is it, and how is it moving?',
  mon:{t:'Visual recognition', s:'Features, similarity learning and image classification'},
  wed:{t:'Optical flow and alignment', s:'Lucas–Kanade, image registration'},
  act:{t:'Recognize by similarity; estimate flow', s:'Nearest-neighbour recognition and optical flow'}},
 {topic:'Visual tracking', sub:'Following objects through video',
  mon:{t:'Feature-based and probabilistic tracking', s:'KLT, mean shift, Kalman and particle filters'},
  wed:{t:'Multi-object tracking', s:'Tracking by detection: SORT, OC-SORT, BoT-SORT'},
  act:{t:'Track objects in a video', s:'From a single KLT track to multi-object tracking'}},
 {topic:'3D vision', sub:'Recovering depth and shape',
  mon:{t:'Depth and stereo', s:'Camera geometry, epipolar lines, disparity'},
  wed:{t:'3D reconstruction', s:'Structure from motion, multi-view stereo, neural fields'},
  act:{t:'Depth from a stereo pair', s:'Compute a disparity map and a point cloud'}},
 {topic:'Emerging topics', sub:'Generative and vision-language models',
  mon:{t:'Diffusion models', s:'How image generators denoise their way to a picture'},
  wed:{t:'CLIP and vision-language models', s:'Zero-shot recognition and visual question answering'},
  act:{t:'Probe CLIP and a diffusion model', s:'Zero-shot labels and text-guided editing'}},
 {topic:'Final project presentations', sub:'Teams present their work', tags:[['ex','Final project presentations']],
  mon:{t:'Project presentations I', s:'Team talks and live demos'},
  wed:{t:'Project presentations II and semester review', s:'Remaining talks, then the big picture'},
  act:{t:'Project demo session', s:'Run your system on images the class brings'}},
];

/* ---- schedule ---- */
const esc = s => String(s).replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
let cur = null;
if (FIRST_MONDAY) {
  const [y, m, d] = FIRST_MONDAY.split('-').map(Number);
  const w = Math.floor((Date.now() - new Date(y, m - 1, d).getTime()) / 604800000) + 1;
  if (w >= 1 && w <= WEEKS.length) cur = w;
}
const cell = (it, col) => {
  const title = it.href ? `<a href="${esc(it.href)}">${esc(it.t)}</a>` : esc(it.t);
  const state = it.href ? '' : (it.ready ? '<span class="s ok">Notebook ready · link coming</span>' : '<span class="s">Link coming</span>');
  return `<div class="item"><i style="background:${col}"></i><div class="t">${title}<span class="s">${esc(it.s)}</span>${state}</div></div>`;
};
document.querySelector('#sched tbody').innerHTML = WEEKS.map((w, i) => `
 <tr class="${i + 1 === cur ? 'now' : ''}">
  <td class="wn">${i + 1}</td>
  <td class="tp"><b>${esc(w.topic)}</b><span>${esc(w.sub)}</span>${(w.tags || []).map(([k, t]) => `<span class="tag ${k}">${esc(t)}</span>`).join(' ')}${i + 1 === cur ? '<span class="tag ex">This week</span>' : ''}</td>
  <td>${cell(w.mon, 'var(--red)')}</td>
  <td>${cell(w.wed, 'var(--green)')}</td>
  <td>${cell(w.act, 'var(--blue)')}</td>
 </tr>`).join('');

/* ---- assessment ---- */
const PARTS = [
  {n:'Homework', w:30, c:'var(--blue)', d:'Five computer assignments, 6 points each'},
  {n:'Midterm exam', w:30, c:'var(--red)', d:'Week 9, the week after spring recess; a review session precedes it'},
  {n:'Final project', w:30, c:'var(--green)', d:'Teams of 2–3, topic approved by the instructor: technical work 20, presentation 10'},
  {n:'Engagement', w:10, c:'var(--ink3)', d:'Attendance and class participation'},
];
document.getElementById('bars').innerHTML = PARTS.map(p => `
 <div class="bar"><div class="lab"><span>${p.n}</span><span>${p.w}%</span></div>
 <div class="tr"><i style="width:${p.w / 30 * 100}%;background:${p.c}"></i></div><p>${p.d}</p></div>`).join('');
document.getElementById('scale').innerHTML = [['A','95–100'],['A−','90–94'],['B+','85–89'],['B','80–84'],['B−','75–79'],['C+','70–74'],['C','65–69'],['C−','60–64'],['D','55–59'],['E','below 55 · failed']]
  .map(([g, r]) => `<dt>${g}</dt><dd>${r}</dd>`).join('');

/* ---- hero: an eye seen through a Bayer filter ---- */
const svg = document.getElementById('mosaic');
const draw = () => {
  const W = svg.clientWidth || 600, cols = W < 420 ? 32 : 48, rows = Math.round(cols * 10 / 16), s = W / cols;
  svg.setAttribute('viewBox', `0 0 ${W} ${rows * s}`);
  const cx = cols / 2, cy = rows / 2, out = [];
  for (let r = 0; r < rows; r++) for (let c = 0; c < cols; c++) {
    const x = (c + .5 - cx) / (cols * .5), y = (r + .5 - cy) / (rows * .5);
    const lid = Math.abs(y) < .72 * (1 - x * x) ** .9;          // almond-shaped eye opening
    const d = Math.hypot(x * cols / rows * .62, y * .9);        // distance from the iris centre
    const ang = Math.atan2(y, x);
    let v;                                                      // brightness 0..1 and tint
    let tint = [1, 1, 1];
    if (!lid) v = .16 + .05 * Math.sin(c * .7) * Math.sin(r * .5);
    else if (d < .17) v = .04;                                  // pupil
    else if (d < .42) { v = .38 + .22 * Math.sin(ang * 14) ** 2 * (d / .42); tint = [.45, .75, 1]; }
    else v = .86 - .3 * Math.abs(x) ** 2;                       // sclera
    if (lid && Math.hypot(x + .09, y + .1) < .06) v = 1;        // catchlight
    const ch = (r % 2 === 0) ? (c % 2 === 0 ? 0 : 1) : (c % 2 === 0 ? 1 : 2);   // RGGB
    const k = Math.max(0, Math.min(1, v * tint[ch]));
    const base = [[230, 52, 70], [60, 190, 110], [70, 110, 255]][ch];
    const col = base.map(b => Math.round(14 + (b - 14) * k));
    out.push(`<rect x="${(c * s).toFixed(1)}" y="${(r * s).toFixed(1)}" width="${(s - 1).toFixed(1)}" height="${(s - 1).toFixed(1)}" fill="rgb(${col})"/>`);
  }
  svg.innerHTML = out.join('');
};
const ro = new ResizeObserver(draw); ro.observe(svg);
}
</script>
</body>
</html>
