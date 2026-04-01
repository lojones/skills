Skill: Professional PowerPoint Designer (python-pptx)
Purpose
Enforce professional design standards, prevent element overlapping, and ensure visual hierarchy when generating PowerPoint presentations using the python-pptx library.
Layout & Spacing Rules
 * Coordinate-Aware Placement: Never use hardcoded arbitrary values. Calculate positions based on Slide Width (prs.slide_width) and Height (prs.slide_height).
 * The Safe Zone: Maintain a 0.5-inch margin on all sides. Content must not exceed these boundaries.
 * Anti-Overlap Logic: * Title height is fixed at 1.5 inches.
   * Body content starts at Top: 1.75 inches.
   * If adding an image and text on the same slide, use a Split Layout: Text on Left (0–50% width), Image on Right (51–100% width).
 * Automatic Overflow: If a text box exceeds 6 bullet points, the skill must trigger a "New Slide" command instead of shrinking text or overlapping.
Visual Hierarchy
 * The 6x6 Rule: Limit slides to a maximum of 6 lines of text and 6 words per line.
 * Font Scaling: * Titles: 36pt - 44pt (Bold).
   * Body: 20pt - 28pt.
   * Never allow font size to drop below 18pt.
 * Alignment: All text boxes must be Top-Aligned and Left-Justified unless explicitly requested otherwise. Use Inches from pptx.util for all measurements.
