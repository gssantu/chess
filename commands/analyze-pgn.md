# Command: analyze-pgn

## Purpose
Analyze any chess game provided in PGN format and produce a full HTML report.
Reference this file every time you provide a PGN for analysis.

---

## How to Use

Provide your PGN along with this command reference:

```
#analyze-pgn
[paste PGN here]
```

---

## Mandatory Output Structure

The HTML report MUST contain exactly these sections in this order:

### Section 1 — Game Header
- Event, White player, Black player, Result
- Opening name + ECO code
- Date (if available)

### Section 2 — Move Sections (TWO separate panels)
- **White Moves Panel** — All White moves with annotations
- **Black Moves Panel** — All Black moves with annotations
- Each move annotated with symbols: `!!` `!` `?!` `?` `??` `⚡` `✅` `❌` `⚠️`

### Section 3 — Opening Analysis
- Opening name, ECO code, variation
- Move-by-move commentary (moves 1 through first pawn structure change)
- Theoretical assessment: sound / dubious / sharp / positional
- Reference the matching file in `openings/` folder if it exists

### Section 4 — Middlegame Analysis
- Key turning point move
- Plans for both sides
- Tactical shots and combinations
- Piece activity and coordination

### Section 5 — Endgame Analysis
- Only include if the game reaches move 30+ or a clear endgame structure
- If game ends before endgame: show "Game ended before endgame phase"

### Section 6 — Tactics & Traps
- List ALL tactical patterns found in the game
- For each tactic: move number, pattern name, explanation, which side used it
- Patterns to identify: Fork, Pin, Skewer, Discovered Attack, Double Check,
  Deflection, Decoy, Zwischenzug, Mating Net, Back Rank, Overloaded Piece, X-Ray

### Section 7 — Critical Mistakes
- Table: Move # | Player | Move Played | Why It's Bad | Better Alternative

### Section 8 — Brilliant Moves
- Table: Move # | Player | Move | Why It's Brilliant | Grandmaster Comparison

### Section 9 — Grandmaster Verdict
- Overall game narrative (3–5 sentences)
- White performance rating ★☆☆☆☆ to ★★★★★
- Black performance rating ★☆☆☆☆ to ★★★★★
- Style comparison to famous grandmasters

---

## HTML Styling Rules

The output HTML MUST follow this design:

- **Dark chess theme**: background `#1a1a2e`, panels `#16213e`, accents `#0f3460`
- **White moves**: displayed with white/light styling `#f0d9b5`
- **Black moves**: displayed with dark/contrasting styling `#b58863`
- **Brilliant moves** (`!!`): highlighted in gold `#ffd700`
- **Blunders** (`??`): highlighted in red `#ff4444`
- **Mistakes** (`?`): highlighted in orange `#ff8c00`
- **Good moves** (`!`): highlighted in green `#44ff88`
- **Section headers**: large, bold, with chess piece emoji prefix
- **Move tables**: alternating row colors for readability
- **Responsive**: works on both desktop and mobile
- **Tactics badges**: colored pill badges for each tactic type

---

## File Management After Analysis

After every analysis:
1. Save the HTML report as `analysis-report-[YYYY-MM-DD].html`
2. Append the PGN to `pgn-database.md` under "User Submitted Games"
3. Update `chess-analysis.md` with a summary entry
4. If a new opening is encountered, create `openings/[opening-name].md`

---

## Reference Files

| File | Purpose |
|------|---------|
| `pgn-database.md` | PGN game storage — append every new game |
| `chess-analysis.md` | Analysis summaries |
| `openings/*.md` | Opening reference files |
| `.kiro/skills/chess-grandmaster-analyzer.md` | Grandmaster knowledge base |
| `.kiro/steering/chess-analyzer-rules.md` | Analysis rules |

---

## Example Usage

```
#analyze-pgn
1.e4 e5 2.Nc3 Nf6 3.f4 d6 4.Nf3 Bg4 5.h3 Bxf3 6.Qxf3 exf4
7.d4 Be7 8.Bxf4 O-O 9.Bd3 Re8 10.Be3 c6 11.O-O c5 12.dxc5 dxc5
13.e5 Nfd7 14.Qxf7+ Kh8 15.Qh5 h6 16.Qg6 Nf8 17.Rxf8+ Rxf8 18.Qh7# 1-0
```

---

*Command Version: 1.0 | Chess Grandmaster Analyzer*
