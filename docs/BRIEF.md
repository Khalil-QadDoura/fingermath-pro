# FingerMath Pro — Project Brief

## Concept

FingerMath Pro is a deliberately useless browser calculator by **FingTech Labs**, powered by
**ALI — Artificial Lack of Intelligence**. The calculator computes internally but refuses to
reveal the answer immediately, instead forcing the human to count manually along with animated
finger-like forms, write the count on paper, submit the answer, and wait while the system
awkwardly "verifies" it with low confidence and occasional recount requests.

This is a hackathon project about bad ideas. The product must be intentionally impractical
while remaining polished, funny, visually appealing, and fully demoable.

## Core Experience

1. User enters an arithmetic expression (or selects from simple operations)
2. Three.js diorama animates finger-like forms corresponding to both operands
3. User must manually count the forms (the system refuses to show the computed answer)
4. User writes their count on paper and submits it via the UI
5. ALI "verifies" the answer — theatrically uncertain, stalls, may request a recount
6. Eventually confirms (or denies) the answer with absurd commentary

## Design Inspiration

From reference images in `assets/refs/`:

- Low-poly 3D dioramas with geometric terrain
- Purple/magenta/pink gradient skies with atmospheric fog
- Stylized finger/hand-like forms floating in 3D space
- Sci-fi/retro neon calculator UI elements
- Pixel art influence for HUD/UI overlays (Bad North style: limited palette, clean isometric)
- Clean readable geometry, no photorealism

## Brand

- **Company:** FingTech Labs
- **AI:** ALI — Artificial Lack of Intelligence
- **Tone:** Over-engineered, absurdly serious about being useless. The humor comes from the
  contrast between the polish and the pointlessness.

## Technical Constraints

- Single-file HTML MVP (no framework, no build step)
- Three.js via CDN
- Runs entirely in browser, no server
- No real AI/ML — all ALI behavior is scripted
