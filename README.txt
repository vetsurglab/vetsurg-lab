VetSurg Lab - canine open total splenectomy teaching simulator (DRAFT, not clinically validated)

HOW TO OPEN
The simulator is a static site and works fully offline, but browsers block its
3D files when opened directly from disk, so serve the folder first:
  1. Open a terminal in this folder.
  2. Run: python3 -m http.server 8080
     (on any machine with Python; or: npx serve .)
  3. Open http://localhost:8080 in Chrome, Edge or Firefox.

WHAT IS INSIDE
- Practice mode: the full 20-action splenectomy run with error teaching popups.
- Guided demo: watch the same procedure play through.
- Anatomy mode: layer/label explorer.
- Pre-op and Post-op tabs: workup, preparation, anaesthetic example, aftercare,
  with named source and video links (video links need internet; everything else
  works offline).
- Real Surgery tab: link to the publisher's cadaver demonstration video.

FLAGS (append to the URL)
- ?olddesign  - previous dark theme
- ?pathwaybar - shows the pathway selector again (Pathway B, forceps-assisted,
  is hidden by default)

NOT CLINICALLY VALIDATED: draft teaching content, placeholder anatomy,
pending faculty review.
