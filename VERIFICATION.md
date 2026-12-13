# Verification notes

The production documentation contains 33 routes including 29 component references. The starter has one route.

- Checked all documentation pages in the in-app browser at 320, 390, 767, 768, 1199, 1200 and 1440 CSS pixels. No document overflow remained after allowing the setup path to wrap. Checked page titles, descriptions and internal destinations.
- Checked the starter at 320, 768 and 1200 CSS pixels. Its primary button uses a vermilion shadow with a 4px offset and zero blur.
- Tested figure navigation, tab selection with ArrowRight and End, independent tab groups, modal opening and Escape focus return, tooltip dismissal and the copy confirmation.
- Blocked scripts in a sandboxed frame and verified that tab content, dialog content, tooltip help and accordion summaries remained available.
- Normal text uses petrol and alabaster. Avoid normal text on either signal colour. The reduced motion query removes transitions and button translation.
- Browser checks cover representative behaviour. Physical touch hardware, a screen reader, OS-level reduced motion and cross-browser certification were outside this run.

## Repeat after changing tokens

Build both apps. Compare the solid button at /components/button/ with the starter button. Change the shared offset and verify both shadows move equally. Then override it only in the starter and check that the documentation keeps the original value. Revert temporary overrides before release.

