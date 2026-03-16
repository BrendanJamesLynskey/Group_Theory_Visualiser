# Group Theory Visualiser

An interactive, single-file HTML application for exploring finite groups through multiple visual representations.

## Features

### Cayley Graph
Directed graph showing group structure via generators. Nodes represent group elements; colored edges correspond to right-multiplication by each generator. Hover over nodes to see element info (order, cycle notation).

### Multiplication Table (Cayley Table)
Interactive grid displaying the full group operation. Click any cell to highlight the corresponding row, column, and product. Toggle between coloring by element identity or by subgroup membership.

### Subgroup Lattice (Hasse Diagram)
Automatically computes all subgroups and displays inclusion relationships. Normal subgroups are drawn as diamonds with green borders; non-normal subgroups as circles. Click nodes or sidebar entries to inspect subgroup elements.

### Symmetry Playground
Visualise group actions on a regular polygon. Click symmetry buttons to apply rotations and reflections with smooth animation. Tracks composition of applied symmetries and displays the resulting group element.

## Supported Groups

- **Cyclic groups** Z_n (n = 2 to 20)
- **Dihedral groups** D_n (n = 3 to 12)
- **Symmetric groups** S_3, S_4
- **Klein four-group** V_4
- **Quaternion group** Q_8

## Usage

Open `index.html` in any modern browser. No build step or external dependencies required (aside from Google Fonts loaded via CDN).

## Technical Details

- Pure vanilla JavaScript, HTML5 Canvas
- Dark theme matching the Eigenvalue Explorer aesthetic
- Typography: DM Sans (UI), JetBrains Mono (math/code)
- All group computations (element generation, subgroup detection, normality testing) performed client-side
