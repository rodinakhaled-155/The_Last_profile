# Project memory

## Product intent & audience

- Premium portfolio website for UI/UX Designer **Rodina Khaled**.
- Showcases projects, skills, and contact information to potential clients and employers.
- Multi-language support implies an international or bilingual audience.

## Brand personality & voice

- Luxury, modern, premium tone.
- Designer-focused: visual refinement and polished presentation are central to credibility.

## Visual design & UX direction

- Dark mode is a core feature (likely default aesthetic).
- Hero/home section uses a large circular profile photo framed by a **rotating gradient ring**.
- Original hero placeholder was "RK" initials inside the circle, later replaced with a profile photo.
- Profile image uses `object-fit` to fill the circular frame; off-center or wide images may crop — coordinate positioning if photo framing looks wrong.
- Custom animations are expected throughout (e.g., rotating gradient ring on hero).
- Responsive behavior is required across all screen sizes.

## Decisions, constraints & rationale

- **Vanilla HTML5, CSS3, and JavaScript only** — no frameworks or build tools.
- Dark mode and multi-language support are built-in features.
- Hero photo replaces initials placeholder rather than adding a new element, preserving existing layout and ring animation.
- Image filename suggests a studio portrait; circular crop is a known constraint.

## Open questions & assumptions

- Which languages are supported by multi-language feature (exact list unknown).
- Whether profile photo positioning needs adjustment after user reviews framing.
- Full color palette, typography stack, and spacing system not yet confirmed.
- No `.bolt/prompt` instructions exist yet; global constraints may need to be established.