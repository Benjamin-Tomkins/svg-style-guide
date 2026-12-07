# svg-style-guide

Refactor SVGs into a clean, grid-aligned technical diagram while preserving 100% of the existing nodes, connections, labels, and line styles (solid, dashed, dotted).

Follow these strict layout and styling rules:

1. Grid & Tiered Columns (Left-to-Right Flow):
   - Organize all nodes into explicit vertical columns based on architectural tier (e.g., Column 1: Entry/Gateway, Column 2: Core Orchestrators, Column 3: Downstream/Domain APIs, Column 4: Datastores/External).
   - Align nodes cleanly along shared horizontal rows and vertical columns with generous, uniform spacing (at least 100–140px horizontal gutter between columns, 40–60px vertical gap between rows).
   - Standardize box dimensions (e.g., width 200px, height 56px, rx="8") unless a multi-line title needs slightly more height, and center all text cleanly.

2. Orthogonal Arrows & Routing Channels:
   - Replace all curved/Bezier splines with strict orthogonal (90-degree elbow) connectors using horizontal and vertical segments (optional subtle 6px corner radii).
   - Route lines exclusively through the empty gutter channels between columns and rows—never cross over or behind a node box.
   - Space parallel arrows cleanly apart (at least 10–14px between adjacent parallel lines) so they never merge or overlap.
   - Distribute arrow attachment points evenly along the sides of each box (dedicated ports) rather than converging multiple arrows on one point.

3. Minimize Crossings:
   - Reorder nodes vertically within each column to minimize edge crossings (keep high-fan-out hub services vertically centered relative to the services they call).
   - Route long-distance or bypass edges (such as direct calls or scheduled tasks) cleanly around the outer perimeter channel (top or bottom bus) rather than cutting diagonally across the center.

4. Clean Labels & Visual Hierarchy:
   - Place every edge label inside a small opaque white pill (<rect fill="#ffffff" rx="3">) centered directly on a straight, unobstructed segment of its arrow so text never collides with lines.
   - Use crisp arrowheads (<marker>), consistent stroke widths (1.5px), and a restrained color palette where fill colors distinguish service tiers/roles.
   - Add a compact legend in the bottom-left or top-right explaining node colors and line styles (solid vs. dashed vs. dotted).

5. Clean SVG Structure:
   - Group elements logically (<g id="edges">, <g id="nodes">, <g id="labels">, <g id="legend">) so edges render cleanly behind boxes and labels render on top.
   - Set an explicit viewBox with 40px outer padding and a clean sans-serif font stack (Inter, system-ui, sans-serif).