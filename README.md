# Adequate's Toolbox

Optional files and tools associated with AdequateFootwear's geocaches.

**Live site:** https://adequatefootwear.github.io/adequate-footwear/ (called Tools of the Trade until December 2026; the address hasn't changed)

**Sister site:** [Adequate's Shoebox](https://adequatefootwear.github.io/adequate-shoebox/), AdequateFootwear's trackable collection

None of these tools is needed to solve any cache. Everything required is on each cache page and in the field. The tools run entirely in the browser and send nothing anywhere. Tools built with help from Claude (Anthropic).

## Tools

| Tool | Address | What it does |
|---|---|---|
| Coordinate converter | https://adequatefootwear.github.io/adequate-footwear/ | At the top of the main page: paste a latitude and longitude in almost any form (decimal degrees, degrees and minutes, or degrees, minutes and seconds) and copy it in geocaching format. |
| Read the Sign | https://adequatefootwear.github.io/adequate-footwear/read-the-sign/ | Decodes (line, word, character) sign puzzles, with adjustable counting rules and a trace of every triple. First built for GCAZ6T9. |
| Coordinate Formulas | https://adequatefootwear.github.io/adequate-footwear/coordinate-formulas/ | Reads coordinate formulas (multi-word and hyphenated names included), takes the values you’ve found, and assembles the coordinates with range checks and the distance from the listed coordinates (2-mile rule). |
| Day of the Week | https://adequatefootwear.github.io/adequate-footwear/day-of-the-week/ | Conway’s Doomsday rule: the formulas and why they work, a calculator that shows every step on a 7-day wheel, and a practice game. |
| The Eldritch Index | https://adequatefootwear.github.io/adequate-footwear/eldritch-index/ | Searches pages you paste for the words you suspect, ranks the passages that answer, and lists every number (digits or words) with its sentence. Can’t tell you whether you’ve found an answer. |
| Red Herring | https://adequatefootwear.github.io/adequate-footwear/red-herring/ | This might come in handy for something... |
| Ruminate | https://adequatefootwear.github.io/adequate-footwear/ruminate/ | Give the bison any file from your own device and it chews it over: tables, maps, pictures and formatted text, sound and video in the browser’s own player, a Structure view that labels how the file’s bytes are laid out (databases, pictures, audio and video containers and more), plus its text and its bytes. Open as… tries any view on any file. Nothing is uploaded. |
| Higher Powers | https://adequatefootwear.github.io/adequate-footwear/higher-powers/ | A calculator for exact whole numbers and fractions (up to 100,000 digits), decimals to 200 digits with their error tracked, complex numbers, digit sums and digital roots, ranges, letter values, coordinate offsets and a table that runs one formula over many rows. Each result shows how the line was read. |
| Constant Companion | https://adequatefootwear.github.io/adequate-footwear/constant-companion/ | Hundreds of mathematical (to 100 digits), physical (CODATA 2022), astronomical, chemical and everyday constants with their values, units and symbols; a search by name, by symbol or by the digits you have; a small calculator; and a link that sends a constant to Higher Powers. |
| Monkeying Around | https://adequatefootwear.github.io/adequate-footwear/monkeying-around/ | Vigenère, Beaufort, Gronsfeld, autokey, Porta, Trithemius and Quagmire I to IV, with a short key or a long key text, control over what counts as a letter, fancy lettering folded back to plain A to Z, and a chain of simple steps (reverse, pick out letters, numbers, codes, Morse and more) to run on the result. It never guesses keys or ranks results. |
| Where Are Ewe Going? | https://adequatefootwear.github.io/adequate-footwear/where-are-ewe-going/ | Reverse Wherigo codes: builds the three six-digit codes from your own variables, checks their two check digits and works out where they point, or turns a coordinate in any common format into its three codes. |
| The Zeta Garden | https://adequatefootwear.github.io/adequate-footwear/zeta-garden/ | The Riemann zeta function: zeros on the critical line by number (up to 10,000,000) or by height, a plot along the line, domain-coloured pictures, and a calculator for ζ(s) and Z(t). |
| Everything in Its Place | https://adequatefootwear.github.io/adequate-footwear/everything-in-its-place/ | For when things need to be just so. |
| Asymmetric Cryptosystems (folder) | https://adequatefootwear.github.io/adequate-footwear/asymmetric/ | Guided worksheets for public-key puzzles, one per cryptosystem. Named for the cryptosystem, not the cache, so solvers still work out which system a puzzle uses. |
| ↳ Symmetric and Asymmetric | https://adequatefootwear.github.io/adequate-footwear/asymmetric/symmetric-and-asymmetric/ | Lesson: classical ciphers (Caesar, Vigenère, Gronsfeld), the key-sharing problem, one-way functions, encryption versus key exchange, and the solver as Eve. |
| ↳ Modular Arithmetic Basics | https://adequatefootwear.github.io/adequate-footwear/asymmetric/modular-arithmetic/ | Interactive lesson: clock arithmetic, inverses, powers and generators, Fermat, Euler and φ, primes and factoring, square-and-multiply and extended Euclid, the CRT, square roots mod a prime, Pohlig–Hellman, and a tiny RSA exercise. |
| ↳ From Letters to Numbers | https://adequatefootwear.github.io/adequate-footwear/asymmetric/letters-to-numbers/ | Lesson and converter: letter positions, character codes (ASCII and Unicode), hex bytes, coordinates as digits, lost leading zeros, and block alignment. |
| ↳ Working Mod n² | https://adequatefootwear.github.io/adequate-footwear/asymmetric/working-mod-n-squared/ | Lesson: powers of 1 + n mod n², the L function, why raising to λ removes the random number, and the same trick mod p². |
| ↳ Diffie–Hellman | https://adequatefootwear.github.io/adequate-footwear/asymmetric/diffie-hellman/ | Factors p − 1, recovers either side’s secret by discrete log (Pohlig–Hellman, parallel Pollard rho), and rebuilds the shared secret, with a note that the message may still need a classical decryption. |
| ↳ ElGamal | https://adequatefootwear.github.io/adequate-footwear/asymmetric/elgamal/ | Finds the receiver’s x or the sender’s k by discrete log, rebuilds the shared secret, divides it out, and reads the message. |
| ↳ Goldwasser–Micali | https://adequatefootwear.github.io/adequate-footwear/asymmetric/goldwasser-micali/ | Factors n, checks the non-square x, turns each ciphertext number into a bit by Euler’s criterion, and reads the bits (8-, 7- or 5-bit). |
| ↳ Massey–Omura | https://adequatefootwear.github.io/adequate-footwear/asymmetric/massey-omura/ | Three-pass protocol: breaks Bob’s lock or Alice’s unlock by discrete log and recovers the message. |
| ↳ Okamoto–Uchiyama | https://adequatefootwear.github.io/adequate-footwear/asymmetric/okamoto-uchiyama/ | Factors n = p²q, checks h = gⁿ, applies L modulo p², and reads the message. |
| ↳ Paillier | https://adequatefootwear.github.io/adequate-footwear/asymmetric/paillier/ | Factors n, builds λ and μ, decrypts with the L function modulo n², and recovers the sender’s r as a check. |
| ↳ Rabin | https://adequatefootwear.github.io/adequate-footwear/asymmetric/rabin/ | Factors n, takes square roots modulo each prime (Euler shortcut or Tonelli–Shanks), combines them with the CRT, and reads the four candidates. |
| ↳ RSA | https://adequatefootwear.github.io/adequate-footwear/asymmetric/rsa/ | Factors n, builds φ(n) and d, decrypts, and reads the message (ASCII, A=1, hex), with plain-language checks for dropped digits and numbers in the wrong box. |
| ↳ Schmidt–Samoa | https://adequatefootwear.github.io/adequate-footwear/asymmetric/schmidt-samoa/ | Factors N = p²q, builds d = N⁻¹ mod lcm(p − 1, q − 1), and decrypts modulo pq. |
| Polytopes (folder) | https://adequatefootwear.github.io/adequate-footwear/polytopes/ | Interactive references for puzzles built on shapes, with a notepad shared between the tools in the folder. |
| ↳ Nets and Folding | https://adequatefootwear.github.io/adequate-footwear/polytopes/nets/ | Nets of the convex polyhedra (Platonic, Archimedean, Catalan, prisms, antiprisms, snub antiprisms) that fold up in 3D, with several nets per solid; a grid for drawing your own net on squares or triangles, which says whether it folds into a cube, tetrahedron, octahedron or icosahedron and which labelled faces end up opposite or next to each other; and a tri- and hexahexaflexagon simulator with the strips to cut out, folding steps, your own labels and the Tuckerman traverse; plus the shared notepad. |
| ↳ Polychora | https://adequatefootwear.github.io/adequate-footwear/polytopes/polychora/ | The six regular convex polychora, the ten Schläfli–Hess star polychora, the snub 24-cell and the grand antiprism: a 4D viewer (turn through the fourth dimension, highlight a cell, a cell type or a vertex), counts, cells and faces by type, vertex and edge figures, Euler characteristic, density, symmetry, dual, Petrie polygon and sizes, names and short names, a filter by facts, and the shared notepad. |
| ↳ Polygons | https://adequatefootwear.github.io/adequate-footwear/polytopes/polygons/ | Regular polygons, star polygons {n/d} and compounds: a drawing with circles, numbered corners, diagonals by length and their crossing points; names, angles, radii, perimeters and areas at any size; diagonal counts and lengths, crossing points (Poonen–Rubinstein), regions (counted up to 120 sides), triangulations and constructibility; a reverse lookup from one known fact; and the shared notepad. |
| ↳ Polyhedra | https://adequatefootwear.github.io/adequate-footwear/polytopes/polyhedra/ | All 75 uniform polyhedra (with Skilling’s figure), the Catalan solids, prisms and antiprisms of any size, and the two snub antiprisms: a 3D view, counts, vertex configurations, symmetry, radii, volumes and angles, names, nicknames, short names and index numbers, a filter by facts, and simple coordinate helpers. |
| Grids (folder) | https://adequatefootwear.github.io/adequate-footwear/grids/ | A short course on coordinate grids in five pages, listed in reading order: lessons that explain the ideas and tools to try them on. General mathematics only; no page mentions a cache. |
| ↳ Grids on a Line | https://adequatefootwear.github.io/adequate-footwear/grids/line/ | Interactive lesson: scales along a line (even steps, logarithmic, square-root, reciprocal, wrapped into a circle), a slide rule, and how the choice of zero, direction and unit gives the same point a different number. |
| ↳ Grids on a Plane | https://adequatefootwear.github.io/adequate-footwear/grids/plane/ | Graph paper for six kinds of coordinate grid (Cartesian, polar, oblique, elliptic, parabolic and bipolar): points, curves with one coordinate as a formula of the other, parametric curves and equations, each in the grid’s own coordinates, and a readout of any spot in that system and in x and y. |
| ↳ Grids in Space | https://adequatefootwear.github.io/adequate-footwear/grids/space/ | Cartesian, cylindrical and spherical coordinates in three dimensions: the three surfaces that meet at a point, and points, curves and surfaces plotted in a view that turns. |
| ↳ Grids on Curved Surfaces | https://adequatefootwear.github.io/adequate-footwear/grids/curved-surfaces/ | Interactive lesson: a flat grid wrapped onto a cylinder, a cone, a sphere and a torus, the different ways the two angles on a sphere are counted, and what a map gives up to lay the sphere flat again. |
| ↳ Grids on a Globe | https://adequatefootwear.github.io/adequate-footwear/grids/globe/ | Turns a position on a globe from one way of writing it into another, with the working shown. The solver describes both grids choice by choice (where each angle starts, which way it grows, how it is written); there are no presets, and both start as plain latitude and longitude. |

## Field Kit: EarthCache tools

Helpers for visiting an EarthCache: they help you understand what you see at a site, and never answer a listing's tasks.

| Tool | Address | What it does |
|---|---|---|
| Sunny Side Up | https://adequatefootwear.github.io/adequate-footwear/sunny-side-up/ | Estimates the direct sunlight that reaches each face of a rock or other object, from its coordinates and the way each face points and leans: a chart and table for a whole year under a clear sky, and the numbers for any one date. Light from the open sky, clouds and shade are left out. Press the egg to see the sun’s path for the date and the light on a little rock. |

## Specific cache files

Copies of files that a particular cache page already links, kept apart from the general tools above.

| Tool | Address | What it does |
|---|---|---|
| .bison Files | https://adequatefootwear.github.io/adequate-footwear/dot-bison-files/ | A second, view-only copy of a records release: each file as a table, map, picture or formatted text, plus its text and its bytes, with nothing to download or install. |
