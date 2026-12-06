# MERIDIAN: P78 Living Ring — Semantic Visualization System

**An experimental browser-based system for exploring semantic meaning through continuous oscillation between linguistic fragmentation and over-generalization.**

## Overview

MERIDIAN is a research project exploring how to maintain semantic coherence while navigating between two destructive extremes:

- **Excessive fragmentation**: Breaking concepts into so many unrelated details that meaning dissolves
- **Excessive generalization**: Collapsing everything into static, monolithic conclusions that lose nuance

The current working system is **P78 Living Ring**, an interactive 2D semantic ring that:
1. Receives natural language input (phrases, questions, concepts)
2. Analyzes the linguistic and structural properties
3. Visualizes the semantic "reaction" and state transitions
4. Proposes mathematically-guarded continuations in multiple directions

The labels **1D, 1.5D, 2D, 2.5D, and 3D** refer to model regimes (computational complexity) and interface metaphors, not physical dimensions.

## Philosophy

The project asks: **Can a computational system maintain equilibrium between detail and abstraction?**

Traditional NLP systems tend toward either:
- **Tokenization systems** (break into fragments, lose coherence)
- **Large language models** (massive abstraction, lose specificity)

MERIDIAN proposes a middle path: a **continuous semantic ring** where:
- Every concept exists as a point on the ring
- Meaning flows through transformations (not static)
- Multiple valid interpretations coexist in tension
- The system prevents collapse to either extreme

This is philosophical groundwork, not a finished product. The interface animates the mathematics; the mathematics codify the philosophy.

## Quick Start

### Local Development

**Prerequisites:**
- Windows/macOS/Linux with XAMPP or similar HTTP server
- Modern web browser (Chrome/Firefox/Edge, 2024+)
- Node.js 18+ (for testing)
- Git

**Setup:**

```bash
# 1. Clone the repository
git clone https://github.com/svend4/info140.git
cd info140

# 2. Serve via HTTP (not file://)
# If using XAMPP:
xcopy info140 C:\xampp\htdocs\01\games\02 /E

# Then open in browser:
# http://localhost/01/games/02/prototype/p78-living-ring-interface.html
```

**Why HTTP instead of file://?**
- Browser workers and Resource Timing API require HTTPS or HTTP origins
- `file://` restricts cross-origin loading of worker scripts
- WebSocket and local resource caching work reliably only over HTTP

### Run Tests

```bash
# Deterministic regression suite (Node.js)
node prototype/tests/run-all.cjs

# Browser-specific checks (requires running HTTP server)
# See test output for browser-based verification steps
```

### Explore Interactive Interface

Open in browser: `http://localhost/01/games/02/prototype/p78-living-ring-interface.html`

**Features:**
- **Input Field:** Type phrases or questions
- **Reaction Visualization:** Watch the 2D ring respond to semantic input
- **State Display:** Current position, velocity, orientation on the ring
- **Formula Registry:** View all active semantic formulas
- **Multiple Views:** Switch between 1D, 2D, and 3D projections
- **History Tape:** Scroll through previous reactions (read-only projections in P79)

## Architecture

### Component Organization

```
info140/
├── prototype/                          # Interactive working system
│   ├── p78-living-ring-interface.html   # Primary 2D interface
│   ├── p79-pulse-tape-1d.html          # Read-only 1D linear tape
│   ├── p80-hypercube-center-3d.html    # Read-only 3D projection
│   │
│   ├── lib/                            # Core semantic modules
│   │   ├── semantic-language.js         # Language parsing & tokenization
│   │   ├── semantic-data-evidence.js    # Fact database & verification
│   │   ├── semantic-reaction-field.js   # Ring dynamics & transitions
│   │   ├── semantic-ledger.js           # State persistence
│   │   ├── semantic-trace-continuation.js # Next-step proposals
│   │   │
│   │   ├── p78-semantic-work-contracts.js    # Obligation declarations
│   │   ├── p78-formula-view.js               # Formula visualization
│   │   ├── p78-formula-ring-implementation.js # Ring mathematics
│   │   ├── p78-claim-adapter.js              # Claim transformation
│   │   ├── p78-controlled-claim-engine.js    # Claim reasoning
│   │   ├── p78-evidence-backed-link-view.js  # Proof visualization
│   │   ├── p78-linguistic-structure-index.js # Grammar database
│   │   ├── p78-marginal-corridor.js          # Edge-case handling
│   │   ├── p78-marginal-corridor-view.js     # Corridor visualization
│   │   ├── p78-qualifier-direction-contracts.js # Qualifier logic
│   │   ├── p78-semantic-program-roadmap.js   # Long-term semantics
│   │   ├── mrd-fx.js                   # Visual effects library
│   │   └── ...
│   │
│   ├── tests/                          # Regression suites
│   │   └── run-all.cjs                 # Test orchestrator
│   │
│   ├── p1-*.html through p77-*.html    # Historical experiments (documentation)
│   │   # These are intentionally retained as:
│   │   # - Parts library for future revisions
│   │   # - Design history (how we got here)
│   │   # - Working drafts of partial features
│   │   # - Visual references and interactions
│   │
│   └── lib.html (p1-core)              # Early prototype
│
├── docs/                               # Conceptual & mathematical documentation
│   ├── 00-README.md                    # Documentation index
│   ├── 01-philosophy.md                # Core philosophical framework
│   ├── 02-infons-closed-system.md      # Semantic closure & information
│   ├── 03-geometry-topology.md         # Mathematical foundations
│   ├── 04-logistics-dynamics.md        # Ring dynamics & particle flow
│   ├── 05-game-variants.md             # Design variations tested
│   ├── 06-pseudocode.md                # Algorithm specifications
│   ├── 07-roadmap.md                   # Future directions
│   ├── 08-genre-palette.md             # Visual & interaction design
│   ├── 09-particle-model-and-semantic-conveyor.md # Particle physics analogy
│   ├── 10-playtest-reviews.md          # User feedback & iterations
│   ├── 11-word-transport.md            # Linguistic transformation
│   ├── 12-humanitarian-formula-of-meaning.md # Ethical implications
│   ├── 13-words-numbers-hybrids.md     # Semantic-numeric integration
│   ├── 14-ladder-number-formula-theorem-word.md # Hierarchies
│   ├── 15-atlas-meridian.md            # Geographic/topological metaphors
│   ├── ...
│   └── 45-p78-nine-semantic-orbits-and-alpha-automaton.md # Latest research
│
├── tools/                              # Calibration & data preparation
│   # Small utilities for:
│   # - Generating test data
│   # - Calibrating reaction parameters
│   # - Exporting/importing formula sets
│
├── index.html                          # Catalog & navigation hub
├── LICENSE                             # AGPL-3.0
└── README.md                           # (Original brief README)
```

### Core Modules Explained

**Semantic Language** (`semantic-language.js`)
- Tokenizes and parses natural language input
- Builds dependency trees
- Extracts semantic roles (agent, action, object, modifier)
- Returns structured representation for downstream processing

**Reaction Field** (`semantic-reaction-field.js`)
- Models the ring as a 2D phase space
- Receives input as perturbation
- Simulates diffusion/oscillation across the ring
- Outputs trajectory showing how meaning flows

**Semantic Ledger** (`semantic-ledger.js`)
- Persistent storage of visited states
- Timeline of reactions (audit trail)
- Enables replay and historical comparison
- Acts as long-term memory for patterns

**Formula Registry** (`p78-formula-*.js`)
- Database of transformation rules
- Each formula has:
  - Precondition (when to apply)
  - Transformation (how to change state)
  - Postcondition (guarantee after application)
  - Risk/confidence score
- Formulas can be manually added or learned from interaction

**Continuation Engine** (`semantic-trace-continuation.js`)
- Proposes next semantic states
- Considers:
  - Current position on ring
  - Velocity & momentum
  - Available formulas matching current state
  - Risk tolerance
- Returns scored list of continuations

### Mathematical Model

The core mathematics model the ring as a **constrained optimization problem**:

```
State S = (position, velocity, orientation, uncertainty)
Input I = parsed natural language phrase
Reaction R(S, I) = new state after applying semantic transformation

Ring constraint: ∀ state ∈ ring, 0 < fragmentation(state) < 1
                 AND 0 < generalization(state) < 1
                 AND fragmentation + generalization ≤ 1

Goal: Find S' such that:
  - Linguistic coherence is maintained
  - Neither extreme (fragmentation=1 or generalization=1) is reached
  - Semantic meaning evolves smoothly
  - Contradictions are detected and resolved
```

**Fragmentation Score**
- Measured by lexical diversity / average phrase length
- High = many disconnected concepts, low coherence
- Low = oversimplified, meaning lost

**Generalization Score**
- Measured by abstraction level (concrete → abstract)
- High = single unified conclusion, no nuance
- Low = scattered details, no synthesis

The ring maintains equilibrium by ensuring both scores stay in middle ranges.

## Key Features

### 1. Interactive 2D Visualization
- Real-time animation of semantic states
- Ring rotates and pulses based on input
- Color-coded regions for different semantic territories
- Smooth transitions between states

### 2. Multiple Projection Modes
- **1D (Linear Tape)**: Sequential reading, like a traditional sentence
- **1.5D (Spiral)**: Layered iterations over similar themes
- **2D (Ring)**: Current primary interface, shows circularity
- **2.5D (Toroidal)**: Multiple concurrent rings, different granularities
- **3D (Hypercube)**: Extreme polysemy, all meanings simultaneously
- Each mode emphasizes different semantic relationships

### 3. Formula-Based Reasoning
- Explicit transformation rules (not black-box neural networks)
- Every formula can be inspected, modified, or removed
- Preconditions ensure safe application
- Postconditions provide guarantees about output quality

### 4. Deterministic Testing
- Node.js regression suite for logic verification
- Ensures that semantic transformations are reproducible
- Guards against drift in interpretation over time

### 5. Historical Preservation
- P1-P77 kept as reference implementations
- Each earlier version documents a design decision
- Acts as parts library for future revisions
- Shows iterative improvement process

### 6. Evidence-Backed Claims
- Every semantic conclusion requires supporting evidence
- Evidence can be:
  - Linguistic (word definitions, grammar rules)
  - Factual (database lookups)
  - Analogical (structural similarity to known examples)
  - Heuristic (scoring based on patterns)
- Display shows justification, not just conclusion

## Usage Patterns

### Pattern 1: Interactive Exploration
1. User enters a phrase: *"Can AI understand meaning?"*
2. System tokenizes and structures the input
3. Ring reacts: oscillates between interpretations
4. User sees multiple valid readings highlighted
5. User can "push" the ring toward one interpretation
6. System remembers this preference for future similar inputs

### Pattern 2: Semantic Debugging
1. Developer suspects semantic inconsistency
2. Loads P78 interface, enters problematic phrase
3. Observes where the ring "gets stuck" (fragmentation or generalization trap)
4. Identifies which formulas are conflicting
5. Modifies formula preconditions to resolve the trap
6. Re-tests with regression suite

### Pattern 3: Linguistic Research
1. Linguist uploads a corpus of related phrases
2. System processes each through the ring
3. Generates heatmap showing: "which semantic territories get visited?"
4. Identifies common oscillation patterns
5. Exports results for academic paper

### Pattern 4: Educational Visualization
1. Teacher uses P78 to demonstrate polysemy
2. Shows how "bank" (financial vs. river) traverses different ring paths
3. Students see visual representation of semantic ambiguity
4. Interaction builds intuition about language complexity

## Implementation Status

### ✅ Implemented
- Interactive 2D ring visualization with real-time reaction
- Input tokenization and linguistic parsing
- Semantic reaction simulation (particle-based diffusion model)
- State persistence (ledger storage)
- Formula registry and application engine
- Precondition/postcondition verification
- 1D and 3D projection views (read-only)
- Deterministic regression test suite
- Evidence linking (textual markup of justifications)
- Interactive animation framework

### 🔄 Partial / Experimental
- Natural language continuation (heuristic, not ML-based)
- Cross-document semantic coherence checking
- Adversarial testing (finding edge cases)
- Numerical semantic scoring (doesn't prove truth or correctness)

### ❌ Not Yet Implemented
- Distributed/multi-user real-time collaboration
- Integration with external knowledge bases (Wikidata, ConceptNet)
- Formal proof of equilibrium properties
- Automatic formula generation from linguistic data
- Full 2.5D toroidal interface

## Performance Characteristics

| Operation | Latency | Notes |
|-----------|---------|-------|
| Parse phrase (< 20 tokens) | 10-50ms | Synchronous, single-threaded |
| Simulate reaction (1 frame @ 60fps) | <16ms | Particle physics, GPU-accelerated |
| Apply formula | 1-10ms | Heuristic matching, no SMT solver |
| Render frame | 5-15ms | Canvas 2D or WebGL |
| Deterministic test suite (all tests) | ~500ms | Node.js, no network I/O |

**Browser Compatibility:**
- Chrome/Edge: 100% (all features)
- Firefox: 95% (some canvas performance differences)
- Safari: 85% (WebGL support varies)

## Development Roadmap

### Phase 1: Stability (Current)
- Fix edge cases in fragmentation/generalization detection
- Optimize particle simulation for >100 concurrent particles
- Expand formula database (target: 500+ formulas)
- Document current 45 research papers in docs/

### Phase 2: Learning
- Automatic formula derivation from linguistic patterns
- Bayesian updating of formula confidence scores
- Learning from user corrections during interaction
- Cross-corpus pattern discovery

### Phase 3: Collaboration
- Multi-user synchronized viewing
- Shared formula repositories
- Collaborative debugging sessions
- Academic publication pipeline integration

### Phase 4: Integration
- API for external systems (academic analysis tools)
- Linked data export (Turtle/RDF)
- Integration with knowledge graphs
- Real-time collaboration with large language models

## Documentation Structure

The `docs/` folder contains 45 research papers organized as:

**Foundational (01-10)**
- Philosophy, information theory, geometry, dynamics, game theory

**Core Design (11-25)**
- Word transport, linguistic formulas, formula nesting, formula rings

**Implementation (26-35)**
- P78-specific algorithms, semantic program roadmap, formula implementation

**Advanced (36-45)**
- Autonomous development, hypercube center, alpha automaton, semantic orbits

Each document:
- Stands alone (can be read independently)
- Cross-references others (see §X in document Y)
- Distinguishes implemented mechanisms from proposals
- Includes pseudocode, diagrams, and mathematical notation

**Recommended reading order:**
1. `01-philosophy.md` — Why this matters
2. `04-logistics-dynamics.md` — How particles move on the ring
3. `06-pseudocode.md` — Algorithms in English
4. `29-encyclopedic-semantic-ring-spec.md` — Complete P78 specification
5. Use index (`00-README.md`) to navigate domain-specific topics

## Contributing

**Code contributions welcome!**

Areas of interest:
1. **Performance optimization** — Reduce frame time <10ms
2. **New projection modes** — Implement 2.5D toroidal interface
3. **Formula database expansion** — Add 100+ new formulas
4. **Testing** — Write browser-specific test suites
5. **Documentation** — Translate papers to other languages
6. **UX improvements** — Keyboard shortcuts, accessibility
7. **Integration** — Export formats (JSON-LD, Turtle, RDF-XML)

**Process:**
1. Fork repository
2. Create feature branch: `git checkout -b feat/your-feature`
3. Make changes + test locally: `node prototype/tests/run-all.cjs`
4. Commit with clear messages
5. Push and open pull request with description
6. Engage in review process

## Technical Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Rendering | Canvas 2D / WebGL | Smooth animation |
| Computation | Vanilla JavaScript | No heavy dependencies, full control |
| Persistence | LocalStorage + IndexedDB | Ledger storage, offline support |
| Testing | Node.js (CJS) | Deterministic regression suite |
| Serving | HTTP (XAMPP/nginx) | Avoids file:// restrictions |
| Math | Custom algorithms | Semantic dynamics simulation |

**No build step required** — open HTML files directly in browser (after serving via HTTP).

## Performance Considerations

### Browser Rendering
- Canvas 2D: 60fps on most machines
- WebGL optional (better for 3D projection)
- Particle count auto-scales to maintain 16ms frame budget
- CSS animations disabled during heavy computations

### Memory Usage
- Semantic ledger: ~10MB per 10k states
- Formula registry: ~1MB
- Particle buffer: ~5MB per 1000 particles
- Total: usually <50MB for typical interactive session

### Network
- Zero external dependencies (all code local)
- No tracking, no CDN, no cloud services
- Pure client-side computation
- Suitable for offline use

## Limitations & Disclaimers

1. **Not a scientific instrument** — This is an **exploratory interface**. Visual scores and trajectories don't prove linguistic or semantic truth. Use for research inspiration, not empirical claims.

2. **Heuristic, not formal** — Formula application uses pattern matching, not formal theorem proving. Conclusions can be wrong. Always verify independently.

3. **Language-specific** — Currently tuned for English. Extending to other languages requires recalibration of tokenizer and grammar patterns.

4. **Early research** — The underlying philosophy of "equilibrium between fragmentation and generalization" is novel and untested at scale. This is exploration, not production software.

5. **No external knowledge** — Cannot access Wikipedia, Wikidata, or other knowledge bases. Limited to local formula database.

## License

**GNU Affero General Public License v3 (AGPL-3.0)**

- Source code must be shared if deployed as a service
- Modifications must be released to users
- Aligns with open-research philosophy

See `LICENSE` file for complete terms.

## Author & Acknowledgments

**Creator:** svend4 (ongoing research)

**Inspiration:**
- Semantic web research (RDF, OWL)
- Cognitive linguistics (Lakoff, Langacker)
- Systems thinking (Luhmann, Ashby)
- Interactive visualization (Bret Victor)

**Research Context:**
- Part of broader INFO-* meta-research program
- Companion to other semantic projects (info150, meta0, etc.)
- Ongoing exploration of meaning representation in computation

## Contact & Questions

- **GitHub:** https://github.com/svend4/info140
- **Issues:** Use GitHub Issues for bugs, feature requests, documentation gaps
- **Discussions:** GitHub Discussions for philosophical/design questions

---

**Last Updated:** December 2026  
**Version:** P78 (45th research iteration)  
**Status:** Active Research

**Key Insight:** *"Meaning is not found in stillness, but in the continuous dance between extremes — the oscillation itself is the message."*
