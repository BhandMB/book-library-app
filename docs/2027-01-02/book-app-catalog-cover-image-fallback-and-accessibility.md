# Catalog cover image fallback and accessibility

## Purpose
Define a resilient and accessible book-cover presentation approach. This is a frontend review guide, not a claim that these behaviors are already present.

## Expected behavior
- Provide a neutral placeholder when a cover is absent or fails to load.
- Use meaningful alternative text when the image conveys book identity.
- Avoid repeating decorative alt text when the title is already adjacent.
- Reserve image dimensions to prevent layout shifts.
- Keep card actions usable when images fail.

## Verification
Test missing URLs, broken images, slow networks, narrow viewports, zoom, keyboard navigation, and screen-reader output.

## Content rules
Do not infer a cover from a title if the source is uncertain. Avoid stretching images and document the expected aspect ratio.

## Acceptance criteria
A failed cover request never hides the book title, author, availability, or primary action.