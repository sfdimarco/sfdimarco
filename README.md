<div align="center">

<!-- SYN color bar — 0=cyan 1=red 2=blue 3=yellow 4=green 5=orange 6=purple 7=pink -->
![](https://img.shields.io/badge/0-%2300bcd4?style=flat-square&labelColor=%2300bcd4&color=%2300bcd4)![](https://img.shields.io/badge/1-%23e53935?style=flat-square&labelColor=%23e53935&color=%23e53935)![](https://img.shields.io/badge/2-%231565c0?style=flat-square&labelColor=%231565c0&color=%231565c0)![](https://img.shields.io/badge/3-%23f9a825?style=flat-square&labelColor=%23f9a825&color=%23f9a825)![](https://img.shields.io/badge/4-%232e7d32?style=flat-square&labelColor=%232e7d32&color=%232e7d32)![](https://img.shields.io/badge/5-%23ef6c00?style=flat-square&labelColor=%23ef6c00&color=%23ef6c00)![](https://img.shields.io/badge/6-%236a1b9a?style=flat-square&labelColor=%236a1b9a&color=%236a1b9a)![](https://img.shields.io/badge/7-%23c2185b?style=flat-square&labelColor=%23c2185b&color=%23c2185b)

# Sean "Mook" DiMarco

**Creative technologist · animator · engine builder**

*I build small, fast engines for animation and AI, and I measure them against the tools they replace before I claim anything.*

Boston, MA &nbsp;·&nbsp; [sfdimarco.github.io](https://sfdimarco.github.io) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/sean-dimarco/)

</div>

---

## Engines

### [geo-runtime](https://github.com/sfdimarco/geo-runtime): a file format that is its own runtime
A `.geo` program is a bounded instruction set whose memory cost is read from its header before it runs. Rust compiled to WebAssembly, zero imports, zero-copy into WebGL2.
- A 2,320-byte program expands to a 305 KiB, 5,787-vertex character in 0.20 ms.
- 7.0x to 7.5x faster than the JavaScript builder it replaced, timed in the same run (7.3x over 15 rounds on Dec 17, 2026), with 0 index mismatches.
- Fuzzed with 4,000 mutated programs: 732 accepted and run, 0 traps, 0 overruns.
- Comes with an MCP server whose tools hand an AI agent a summary, never a 46,296-float mesh.

### [geo-benchmarks](https://github.com/sfdimarco/geo-benchmarks): head-to-head, with parity gates
No speed number counts until the engines agree: exact checksums for the spatial index, a visual match of at least 0.98 for rendering.
- 65,536 moving entities, 1,000 steps, 5 runs, identical checksums: 18.2 µs per step vs 46.8 µs for a uniform grid, 4.87 ms for an R*-tree and 76.6 ms for SQLite, with 0 heap allocations.
- 4,096 animated vector shapes at 1080p: 0.256 ms per frame vs 29.0 ms for ThorVG WebGL2, 43.4 ms for SVG and 166 ms for Lottie, from a 4,915-byte WASM runtime.

### [SpatialToleranceCompression](https://github.com/sfdimarco/SpatialToleranceCompression): a quadtree grammar, codec and vision tokens
- GEO grammar: 4-bit masks program fractal geometry over time, with 35 example scripts.
- `.geoi`, a Morton-ordered quadtree image codec in Go (progressive decode is still in progress). Measured against JPEG at equal quality: larger on photos, 10–23% smaller by SSIM on very sparse line art.
- Quadtree vision tokens: a ViT kept 60.8% top-1 on ImageNet-R with 160 of 256 tokens (61.3% with all 256), and 81.37% vs 82.83% after one epoch of fine-tuning.

### [origin-selective-intelligence](https://github.com/sfdimarco/origin-selective-intelligence): when does information pay for itself?
Digital evolution experiments that grew out of a `.geo` sandbox, with matched controls, Lean 4 proofs and an offline replay.
- Evolved programs went from 13.66% to 85.84% correct after a reversal within one lifetime; erasing their memory held them at 50%.
- Null results are reported: across 2,048 matched introductions, none of four planned tests showed a reliable advantage for paid information.

---

## Tools and the show
- **[GeoV-Studio](https://github.com/sfdimarco/GeoV-Studio):** rig, pose, key, cut and score a short film in your browser, with nothing to install.
- **[sfdimarco.github.io](https://github.com/sfdimarco/sfdimarco.github.io):** home of Mook and Mush, the animated series I make with these tools.

## More
- **[universe-wasm](https://github.com/sfdimarco/universe-wasm):** Rust/WASM Barnes-Hut N-body simulator with a measured test of quantized force caching.
- **[origin-ocean](https://github.com/sfdimarco/origin-ocean):** reconstructing dissolved oxygen and ocean currents, scored against held-out observations.
- **[research](https://github.com/sfdimarco/research-):** white papers on synesthetic interface design, emergent behavior and visual coding for K–8.
- **[baby0](https://github.com/sfdimarco/baby0):** a Rust agent that learns by exploring a recursive quadtree.

---

## Background
- BFA Animation, Lesley University · VFX training, Zero VFX
- 7+ years teaching film, media and code · summer film program, The Chestnut Hill School
- Neurology: grapheme-color synesthesia · ADHD · autism (the color bar above is my palette)
- Stack: Rust · WebAssembly · WebGL2 · Go · Python · JavaScript/React · Lean 4 · Unreal · Blender · After Effects · Nuke

## Looking for
Hands-on building roles in creative technology and AI: engines, pipelines, real-time graphics. Remote.

[sfdimarco@gmail.com](mailto:sfdimarco@gmail.com) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/sean-dimarco/) &nbsp;·&nbsp; [Vimeo](https://vimeo.com/user6495644) &nbsp;·&nbsp; [IMDB](https://www.imdb.com/name/nm11904779/)
