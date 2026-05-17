---
inclusion: auto
---

# Chess Grandmaster Analyzer — Rules & Standards

These rules govern all chess analysis tasks performed in this workspace.
They are automatically applied whenever a chess game is analyzed.

---

## Rule 1: Always Reference the PGN Database

- Before analyzing any game, check `pgn-database.md` for similar games or patterns.
- When a user submits a new game, **append it to `pgn-database.md`** under "User Submitted Games" with a sequential Game ID.
- When referencing a grandmaster's style, cross-reference their known games in the database.

```
Database file: pgn-database.md
```

---

## Rule 2: Analysis Output Format

All game analyses MUST be output as **HTML** using the template defined in `commands/analyze-pgn.md`.

The HTML report MUST contain these sections in this exact order:

1. **Game Header** — Event, players, result, opening name + ECO code
2. **Move Sections** — TWO separate panels: White Moves | Black Moves (each annotated)
3. **Opening Analysis** — Name, ECO code, variation, move-by-move commentary
4. **Middlegame Analysis** — Key turning points, plans, tactical moments
5. **Endgame Analysis** — If game ends before endgame, show notice box
6. **Tactics & Traps** — All tactical patterns + traps identified with badges
7. **Critical Mistakes Table** — Move | Player | Move Played | Why Bad | Better Alternative
8. **Brilliant Moves Table** — Move | Player | Move | Why Brilliant | Grandmaster Comparison
9. **Grandmaster Verdict** — Narrative + star ratings for both players

### HTML Naming Convention
Save every report as: `analysis-report-YYYY-MM-DD.html`

### HTML Theme
- Background: `#1a1a2e` | Panels: `#16213e` | Accent: `#e94560`
- White moves: `#f0d9b5` | Black moves: `#b58863`
- Brilliant `!!`: gold `#ffd700` | Blunder `??`: red `#ff4444` | Mistake `?`: orange `#ff8c00` | Good `!`: green `#44ff88`

---

## Rule 3: Move Annotation Standards

Always annotate moves using standard chess symbols:

| Symbol | Meaning | When to Use |
|--------|---------|-------------|
| `!!` | Brilliant move | Only for truly exceptional, non-obvious moves |
| `!` | Good move | Strong, purposeful moves |
| `!?` | Interesting move | Playable but risky or unconventional |
| `?!` | Dubious move | Weakens position but not immediately losing |
| `?` | Mistake | Clearly inferior, gives opponent advantage |
| `??` | Blunder | Loses material or the game |
| `⚡` | Tactical shot | Combinational move requiring calculation |
| `✅` | Best move | Engine-confirmed or theoretically best |
| `❌` | Losing move | Leads to a lost position |
| `⚠️` | Inaccuracy | Slightly inferior but not a clear mistake |

**Do not over-annotate.** Reserve `!!` and `??` for truly exceptional moments.

---

## Rule 4: Grandmaster Style Comparisons

When a move or sequence resembles a grandmaster's style, reference them explicitly:

- **Sacrificial attacks** → Compare to Mikhail Tal or Alexei Shirov
- **Positional squeezing** → Compare to Anatoly Karpov or Tigran Petrosian
- **Endgame technique** → Compare to Magnus Carlsen or José Raúl Capablanca
- **Opening preparation** → Compare to Garry Kasparov or Fabiano Caruana
- **Tactical combinations** → Compare to Bobby Fischer or Judit Polgar
- **Romantic attacks** → Compare to Paul Morphy or Rudolf Spielmann
- **Exchange sacrifices** → Compare to Tigran Petrosian
- **Rook endgames** → Compare to Akiba Rubinstein

---

## Rule 5: Opening Classification

Always identify the opening using:
- **Full name** (e.g., "Vienna Game, Vienna Gambit")
- **ECO code** (e.g., "C26")
- **Key move** that defines the variation
- **Theoretical assessment** (sound / dubious / sharp / positional)

Reference ECO codes:
- A00–A99: Flank openings, English, Dutch, etc.
- B00–B99: Semi-open games (1.e4, not 1...e5)
- C00–C99: Open games (1.e4 e5)
- D00–D99: Closed games (1.d4 d5)
- E00–E99: Indian defenses (1.d4 Nf6)

---

## Rule 6: Player Evaluation Criteria

Rate each player's performance on a 5-star scale:

| Stars | Meaning |
|-------|---------|
| ★★★★★ | Grandmaster-level, near-perfect play |
| ★★★★☆ | Strong club player, few mistakes |
| ★★★☆☆ | Average club player, some mistakes |
| ★★☆☆☆ | Beginner-intermediate, several blunders |
| ★☆☆☆☆ | Beginner, fundamental mistakes |

Evaluation factors:
- Opening accuracy (theory adherence)
- Tactical awareness (missed/found combinations)
- Strategic understanding (pawn structure, piece activity)
- King safety management
- Endgame technique (if applicable)

---

## Rule 7: File Management

| File | Purpose | Action |
|------|---------|--------|
| `analysis-report-YYYY-MM-DD.html` | HTML analysis report | Create for every new game |
| `chess-analysis.md` | Analysis summaries index | Update with each new analysis |
| `pgn-database.md` | PGN game storage | Append every new game |
| `openings/*.md` | Opening reference files | Create if new opening encountered |
| `commands/analyze-pgn.md` | Analysis command + HTML template rules | Reference for every analysis |
| `.kiro/skills/chess-grandmaster-analyzer.md` | Grandmaster knowledge base | Update when new GMs added |
| `.kiro/steering/chess-analyzer-rules.md` | This rules file | Update when new rules needed |

---

## Rule 8: Tactical Pattern Identification

Always identify and name tactical patterns when they appear:

- **Fork** — One piece attacks two or more simultaneously
- **Pin** — Piece pinned to a more valuable piece behind it
- **Skewer** — Attack on valuable piece, exposing one behind
- **Discovered Attack** — Moving one piece reveals attack by another
- **Double Check** — Two pieces give check simultaneously
- **Deflection** — Forcing a defending piece away from its duty
- **Decoy** — Luring a piece to a bad square
- **Zwischenzug** — In-between move changing the evaluation
- **Mating Net** — Pattern leading to forced checkmate
- **Back Rank Weakness** — Vulnerability on the first/eighth rank
- **Overloaded Piece** — A piece defending too many things at once
- **X-Ray Attack** — Attack through an intervening piece

---

## Rule 9: Language and Tone

- Use **technical chess terminology** accurately
- Be **direct and confident** in assessments — avoid hedging on clear mistakes
- Reference **grandmaster games** to illustrate concepts
- Keep **game summaries concise** (3–5 sentences max)
- Use **"Black"** and **"White"** (capitalized) when referring to the players
- Avoid **excessive praise** — be honest about mistakes

---

## Rule 10: Quality Checklist

Before finalizing any analysis, verify:

- [ ] All 18+ moves are accounted for in the move table
- [ ] Opening is correctly identified with ECO code
- [ ] At least one critical mistake is identified for the losing side
- [ ] At least one brilliant move is identified for the winning side
- [ ] Tactical motifs are named and explained
- [ ] Grandmaster comparison is made where appropriate
- [ ] Star ratings are assigned to both players
- [ ] New game is appended to `pgn-database.md`

---

*Chess Grandmaster Analyzer Rules v1.0 — Auto-applied to all chess analysis tasks*
