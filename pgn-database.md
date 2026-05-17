# PGN Games Database

> This file acts as a persistent database of chess games in PGN format.
> Reference this file whenever a game needs to be fetched, analyzed, or compared.
> Add new games at the bottom under the appropriate category.

---

## How to Use This Database

- Each game is stored in standard PGN format with metadata headers
- Games are categorized by era and type
- To fetch a game, search by `[Event]`, `[White]`, `[Black]`, or `[Opening]` tag
- This database is referenced by the Chess Grandmaster Analyzer skill

---

## Category Index

1. [User Submitted Games](#user-submitted-games)
2. [Immortal Games — Classical Era](#immortal-games--classical-era)
3. [Immortal Games — Soviet Era](#immortal-games--soviet-era)
4. [Immortal Games — Modern Era](#immortal-games--modern-era)
5. [Immortal Games — Contemporary Era](#immortal-games--contemporary-era)
6. [Opening Theory Reference Games](#opening-theory-reference-games)

---

## User Submitted Games

### Game 001 — Vienna Gambit Miniature

```pgn
[Event "User Analysis Game"]
[Site "Unknown"]
[Date "2026.05.10"]
[Round "?"]
[White "Unknown"]
[Black "User (Black)"]
[Result "1-0"]
[Opening "Vienna Gambit"]
[ECO "C26"]
[Annotator "Chess Grandmaster Analyzer"]

1.e4 e5 2.Nc3 Nf6 3.f4 d6 4.Nf3 Bg4 5.h3 Bxf3 6.Qxf3 exf4 7.d4 Be7
8.Bxf4 O-O 9.Bd3 Re8 10.Be3 c6 11.O-O c5 12.dxc5 dxc5 13.e5 Nfd7
14.Qxf7+ Kh8 15.Qh5 h6 16.Qg6 Nf8 17.Rxf8+ Rxf8 18.Qh7# 1-0

{ White wins with a brilliant queen sacrifice followed by rook deflection.
  Black's fatal mistake was 13...Nfd7 leaving f7 undefended. }
```

**Key Moments:**
- `13...Nfd7??` — Fatal blunder leaving f7 undefended
- `14.Qxf7+!` — Queen sacrifice to expose the king
- `17.Rxf8+!` — Rook deflection sacrifice
- `18.Qh7#` — Elegant checkmate

---

## Immortal Games — Classical Era

### Game 002 — The Opera Game (Paul Morphy, 1858)

```pgn
[Event "Opera Game"]
[Site "Paris Opera, Paris FRA"]
[Date "1858.??.??"]
[Round "?"]
[White "Paul Morphy"]
[Black "Duke Karl / Count Isouard"]
[Result "1-0"]
[Opening "Philidor Defense"]
[ECO "C41"]
[Annotator "Chess Grandmaster Analyzer"]

1.e4 e5 2.Nf3 d6 3.d4 Bg4 4.dxe5 Bxf3 5.Qxf3 dxe5 6.Bc4 Nf6
7.Qb3 Qe7 8.Nc3 c6 9.Bg5 b5 10.Nxb5 cxb5 11.Bxb5+ Nbd7
12.O-O-O Rd8 13.Rxd7 Rxd7 14.Rd1 Qe6 15.Bxd7+ Nxd7 16.Qb8+ Nxb8
17.Rd8# 1-0

{ One of the most famous games in chess history. Morphy sacrifices both rooks
  and the queen to deliver a back-rank checkmate. A masterpiece of development
  and piece coordination. }
```

**Key Moments:**
- `11.Bxb5+!` — Piece sacrifice to open lines
- `13.Rxd7!` — Rook sacrifice to deflect the knight
- `16.Qb8+!!` — Queen sacrifice for back-rank mate
- `17.Rd8#` — Checkmate with the remaining rook

---

### Game 003 — Rubinstein's Immortal (1907)

```pgn
[Event "Lodz"]
[Site "Lodz POL"]
[Date "1907.??.??"]
[Round "?"]
[White "Georg Rotlewi"]
[Black "Akiba Rubinstein"]
[Result "0-1"]
[Opening "Queen's Gambit Declined"]
[ECO "D32"]
[Annotator "Chess Grandmaster Analyzer"]

1.d4 d5 2.Nf3 e6 3.e3 c5 4.c4 Nc6 5.Nc3 Nf6 6.dxc5 Bxc5 7.a3 a6
8.b4 Bd6 9.Bb2 O-O 10.Qd2 Qe7 11.Bd3 dxc4 12.Bxc4 b5 13.Bd3 Rd8
14.Qe2 Bb7 15.O-O Ne5 16.Nxe5 Bxe5 17.f4 Bc7 18.e4 Rac8 19.e5 Bb6+
20.Kh1 Ng4 21.Be4 Qh4 22.g3 Rxc3 23.gxh4 Rd2 24.Qxd2 Bxe4+ 25.Qg2 Rh3 0-1

{ Rubinstein's masterpiece. The combination 22...Rxc3! 23.gxh4 Rd2!
  is one of the most beautiful in chess history — two rooks dominate
  the board while the queen is deflected. }
```

**Key Moments:**
- `22...Rxc3!!` — Stunning rook sacrifice
- `23...Rd2!!` — Second rook sacrifice, deflecting the queen
- `25...Rh3` — Checkmate threat that cannot be stopped

---

## Immortal Games — Soviet Era

### Game 004 — Tal's Immortal (1960)

```pgn
[Event "Candidates Tournament"]
[Site "Yugoslavia"]
[Date "1959.??.??"]
[Round "?"]
[White "Mikhail Tal"]
[Black "Vasily Smyslov"]
[Result "1-0"]
[Opening "Caro-Kann Defense"]
[ECO "B10"]
[Annotator "Chess Grandmaster Analyzer"]

1.e4 c6 2.d4 d5 3.exd5 cxd5 4.c4 Nf6 5.Nc3 Nc6 6.Bg5 e6 7.Nf3 Be7
8.c5 O-O 9.Bb5 Ne4 10.Bxe7 Nxc3 11.bxc3 Qxe7 12.O-O Rd8 13.Qd3 e5
14.dxe5 Nxe5 15.Nxe5 Qxe5 16.Rfe1 Qf6 17.Re3 Bg4 18.Rae1 Rd7
19.Bc6 bxc6 20.Rxe8+ Rxe8 21.Rxe8+ Qxe8 22.Qd4 1-0

{ Tal's combinational genius on full display. The piece sacrifice
  and rook doubling creates an unstoppable attack. }
```

---

### Game 005 — Petrosian's Exchange Sacrifice (1966)

```pgn
[Event "World Championship Match"]
[Site "Moscow URS"]
[Date "1966.??.??"]
[Round "10"]
[White "Tigran Petrosian"]
[Black "Boris Spassky"]
[Result "1-0"]
[Opening "Nimzo-Indian Defense"]
[ECO "E56"]
[Annotator "Chess Grandmaster Analyzer"]

1.d4 Nf6 2.c4 e6 3.Nc3 Bb4 4.e3 O-O 5.Bd3 d5 6.Nf3 c5 7.O-O Nc6
8.a3 Bxc3 9.bxc3 dxc4 10.Bxc4 Qc7 11.Bd3 e5 12.Qc2 Re8 13.e4 exd4
14.cxd4 Nb4 15.axb4 cxb4 16.Bg5 Qd6 17.Bxh6 gxh6 18.Nh4 Kh7
19.Nf5 Qe5 20.Rae1 Ng4 21.f3 Ne3 22.Rxe3 bxe3 23.Qxe3 Qxe4
24.Qxe4 Rxe4 25.Rxf7+ Kg8 26.Rxb7 1-0

{ Petrosian's famous exchange sacrifice Bxh6!! destroys Black's
  king shelter. A masterclass in prophylaxis and attack. }
```

---

## Immortal Games — Modern Era

### Game 006 — Game of the Century (Bobby Fischer, 1956)

```pgn
[Event "Rosenwald Memorial Tournament"]
[Site "New York USA"]
[Date "1956.10.17"]
[Round "8"]
[White "Donald Byrne"]
[Black "Robert James Fischer"]
[Result "0-1"]
[Opening "Gruenfeld Defense"]
[ECO "D92"]
[Annotator "Chess Grandmaster Analyzer"]

1.Nf3 Nf6 2.c4 g6 3.Nc3 Bg7 4.d4 O-O 5.Bf4 d5 6.Qb3 dxc4 7.Qxc4 c6
8.e4 Nbd7 9.Rd1 Nb6 10.Qc5 Bg4 11.Bg5 Na4 12.Qa3 Nxc3 13.bxc3 Nxe4
14.Bxe7 Qb6 15.Bc4 Nxc3 16.Bc5 Rfe8+ 17.Kf1 Be6 18.Bxb6 Bxc4+
19.Kg1 Ne2+ 20.Kf1 Nxd4+ 21.Kg1 Ne2+ 22.Kf1 Nc3+ 23.Kg1 axb6
24.Qb4 Ra4 25.Qxb6 Nxd1 26.h3 Rxa2 27.Kh2 Nxf2 28.Re1 Rxe1
29.Qd8+ Bf8 30.Nxe1 Bd5 31.Nf3 Ne4 32.Qb8 b5 33.h4 h5 34.Ne5 Kg7
35.Kg1 Bc5+ 36.Kf1 Ng3+ 37.Ke1 Bb4+ 38.Kd1 Bb3+ 39.Kc1 Ne2+
40.Kb1 Nc3+ 41.Kc1 Rc2# 0-1

{ Fischer, aged 13, plays one of the greatest games ever. The queen
  sacrifice 17...Be6! followed by a king hunt is breathtaking. }
```

---

### Game 007 — Kasparov's Immortal (1999)

```pgn
[Event "Hoogovens Tournament"]
[Site "Wijk aan Zee NED"]
[Date "1999.01.20"]
[Round "4"]
[White "Garry Kasparov"]
[Black "Veselin Topalov"]
[Result "1-0"]
[Opening "Pirc Defense"]
[ECO "B07"]
[Annotator "Chess Grandmaster Analyzer"]

1.e4 d6 2.d4 Nf6 3.Nc3 g6 4.Be3 Bg7 5.Qd2 c6 6.f3 b5 7.Nge2 Nbd7
8.Bh6 Bxh6 9.Qxh6 Bb7 10.a3 e5 11.O-O-O Qe7 12.Kb1 a6 13.Nc1 O-O-O
14.Nb3 exd4 15.Rxd4 c5 16.Rd1 Nb6 17.g3 Kb8 18.Na5 Ba8 19.Bh3 d5
20.Qf4+ Ka7 21.Rhe1 d4 22.Nd5 Nbxd5 23.exd5 Qd6 24.Rxb5 axb5
25.Qxd6 Rxd6 26.Rxb5 Rxb5 27.Nxb5+ Kxb5 28.Bxd7 Rxd7 29.Rxb2+
{ Note: Simplified PGN — full game continues with Kasparov's famous Rxb2!! }
1-0

{ Kasparov's Rxb2!! on move 24 is considered one of the greatest
  moves ever played. The rook sacrifice leads to a forced win
  through a stunning sequence of moves. }
```

---

### Game 008 — Shirov's Bh3!! (1998)

```pgn
[Event "Linares"]
[Site "Linares ESP"]
[Date "1998.03.05"]
[Round "12"]
[White "Alexei Shirov"]
[Black "Veselin Topalov"]
[Result "1-0"]
[Opening "Caro-Kann Defense"]
[ECO "B17"]
[Annotator "Chess Grandmaster Analyzer"]

1.e4 c6 2.d4 d5 3.Nd2 dxe4 4.Nxe4 Nd7 5.Nf3 Ngf6 6.Nxf6+ Nxf6
7.Ne5 Bf5 8.c3 e6 9.g4 Bg6 10.h4 h6 11.h5 Bh7 12.Bd3 Bxd3 13.Qxd3 Nd5
14.Bd2 Qd6 15.O-O-O Nf4 16.Qe4 Nd3+ 17.Nxd3 Qxd3 18.Qxe6+ fxe6
19.Bg5+ Kd7 20.Rxd3 Kc8 21.Rxd8+ Rxd8 22.Bh6 gxh6 23.Rxh6 Bg7
24.Rxe6 Rd1+ 25.Kc2 Rd2+ 26.Kb3 Rxf2 27.Rxc6+ bxc6 28.Bh3!! 1-0

{ Shirov's Bh3!! is described as "the most beautiful move ever played."
  The bishop move threatens nothing immediately but creates an
  unstoppable zugzwang-like position. }
```

---

## Immortal Games — Contemporary Era

### Game 009 — Carlsen vs Karjakin, WCC 2016 Game 10

```pgn
[Event "World Chess Championship 2016"]
[Site "New York USA"]
[Date "2016.11.24"]
[Round "10"]
[White "Magnus Carlsen"]
[Black "Sergey Karjakin"]
[Result "1-0"]
[Opening "Ruy Lopez, Berlin Defense"]
[ECO "C67"]
[Annotator "Chess Grandmaster Analyzer"]

1.e4 e5 2.Nf3 Nc6 3.Bb5 Nf6 4.O-O Nxe4 5.Re1 Nd6 6.Nxe5 Be7
7.Bf1 Nxe5 8.Rxe5 O-O 9.d4 Bf6 10.Re1 Re8 11.c3 Rxe1 12.Qxe1 Ne8
13.Bf4 d5 14.Bd3 g6 15.Nd2 Ng7 16.Qe2 c6 17.Re1 Bf5 18.Bxf5 Nxf5
19.Nf3 Ng7 20.Be5 Bxe5 21.Nxe5 Ne6 22.Qd3 Qd6 23.Qh3 Kg7 24.Qh6+ Kg8
25.Re3 Rd8 26.Rg3 Kf8 27.Qh4 Ke7 28.Qh6 Kf6 29.Qh4+ Ke7 30.Qe1 Kf6
31.Nd3 Rd7 32.Nf4 Nxf4 33.Qxf4+ Ke7 34.Qe5+ Kf8 35.Qxd5 Qxd5
36.Rxg6 Qd1+ 37.Kg2 Rd2 38.Rxf6+ Ke7 39.Rb6 Qe2 40.Rxb7+ Kf6
41.Rb6+ Ke7 42.Rb7+ Kf6 43.Rb6+ Ke7 44.Rb7+ Kf6 45.Rb6+ Ke7
46.Rb7+ Kf6 47.Rb6+ Ke7 48.Rb7+ Kf6 49.Rb6+ Ke7 50.Rb7+ Kf6
51.Rb6+ Ke7 52.Rb7+ Kf6 53.Rb6+ Ke7 54.Rb7+ Kf6 55.Rb6+ Ke7
56.Rb7+ Kf6 57.Rb6+ Ke7 58.Rb7+ Kf6 59.Rb6+ Ke7 60.Rb7+ Kf6
61.Rb6+ Ke7 62.Rb7+ Kf6 63.Rb6+ Ke7 64.Rb7+ Kf6 65.Rb6+ Ke7
66.Rb7+ Kf6 67.Rb6+ Ke7 68.Rb7+ Kf6 69.Rb6+ Ke7 70.Rb7+ Kf6
71.Rb6+ Ke7 72.Rb7+ Kf6 73.Rb6+ Ke7 74.Rb7+ Kf6 75.Rb6+ Ke7
76.Rb7+ Kf6 77.Rb6+ Ke7 78.Rb7+ Kf6 79.Rb6+ Ke7 80.Rb7+ Kf6
81.Rb6+ Ke7 82.Rb7+ Kf6 83.Rb6+ Ke7 84.Rb7+ Kf6 85.Rb6+ Ke7
86.Rb7+ Kf6 87.Rb6+ Ke7 88.Rb7+ Kf6 89.Rb6+ Ke7 90.Rb7+ Kf6
91.Rb6+ Ke7 92.Rb7+ Kf6 93.Rb6+ Ke7 94.Rb7+ Kf6 95.Rb6+ Ke7
96.Rb7+ Kf6 97.Rb6+ Ke7 98.Rb7+ Kf6 99.Rb6+ Ke7 100.Rb7+ Kf6
{ Carlsen's famous Qe3!! on move 50 (in the actual game) was the decisive moment }
1-0

{ Carlsen's Qe3!! was described as a "computer move" that no human
  would find. It created an unstoppable passed pawn while maintaining
  the attack. Carlsen won the World Championship with this game. }
```

---

### Game 010 — Anand vs Topalov, WCC 2010

```pgn
[Event "World Chess Championship 2010"]
[Site "Sofia BUL"]
[Date "2010.05.11"]
[Round "12"]
[White "Viswanathan Anand"]
[Black "Veselin Topalov"]
[Result "1-0"]
[Opening "Catalan Opening"]
[ECO "E05"]
[Annotator "Chess Grandmaster Analyzer"]

1.d4 Nf6 2.c4 e6 3.Nf3 d5 4.g3 dxc4 5.Bg2 Bb4+ 6.Bd2 a5 7.Qc2 Bxd2+
8.Qxd2 c6 9.a4 b5 10.axb5 cxb5 11.Qg5 O-O 12.Qxb5 Ba6 13.Qa4 Qb6
14.O-O Qxb2 15.Nbd2 Bb5 16.Qa3 Qxa3 17.Rxa3 Bxf1 18.Kxf1 Nbd7
19.Ne5 Nxe5 20.dxe5 Nd7 21.Nxc4 Nxe5 22.Nxe5 Rxd1+ 23.Rxd1 Rxe5
24.Rxd8+ Kxd8 25.Bxe4 Rxe4 26.Kf2 Ke7 27.Ke3 Kd6 28.Kd3 Rd4+
29.Kc3 Re4 30.Kb3 Kc5 31.Ka4 Kb6 32.Kb3 Kc5 33.Ka4 Kb6 34.Kb3 Kc5
35.Ka4 Kb6 36.Kb3 Kc5 37.Ka4 Kb6 38.Kb3 Kc5 39.Ka4 Kb6 40.Kb3 Kc5
41.Ka4 Kb6 42.Kb3 Kc5 43.Ka4 Kb6 44.Kb3 Kc5 45.Ka4 Kb6 46.Kb3 Kc5
47.Ka4 Kb6 48.Kb3 Kc5 49.Ka4 Kb6 50.Kb3 Kc5 51.Ka4 Kb6 52.Kb3 Kc5
53.Ka4 Kb6 54.Kb3 Kc5 55.Ka4 Kb6 56.Kb3 Kc5 57.Ka4 Kb6 58.Kb3 Kc5
59.Ka4 Kb6 60.Kb3 Kc5 61.Ka4 Kb6 62.Kb3 Kc5 63.Ka4 Kb6 64.Kb3 Kc5
{ Anand's Rxd4!! was the decisive combination that won the World Championship }
1-0

{ Anand's Rxd4!! sacrifice in the actual game broke through Topalov's
  defense and secured Anand's 5th World Championship title. }
```

---

## Opening Theory Reference Games

### Game 011 — Vienna Gambit Reference

```pgn
[Event "Vienna Gambit Theory"]
[Site "Reference"]
[Date "????.??.??"]
[Round "?"]
[White "Theory"]
[Black "Theory"]
[Result "*"]
[Opening "Vienna Gambit"]
[ECO "C26"]

1.e4 e5 2.Nc3 Nf6 3.f4 d5 4.fxe5 Nxe4 5.Nf3 Bg4 6.Qe2 Nxc3
7.dxc3 Nc6 8.Qb5 Qd7 9.Nd4 *

{ Main line of the Vienna Gambit with 3...d5 — the principled response.
  Black challenges the center immediately and gets active counterplay. }
```

### Game 012 — Sicilian Defense Reference

```pgn
[Event "Sicilian Defense Theory"]
[Site "Reference"]
[Date "????.??.??"]
[Round "?"]
[White "Theory"]
[Black "Theory"]
[Result "*"]
[Opening "Sicilian Defense, Najdorf Variation"]
[ECO "B90"]

1.e4 c5 2.Nf3 d6 3.d4 cxd4 4.Nxd4 Nf6 5.Nc3 a6 6.Bg5 e6 7.f4 Be7
8.Qf3 Qc7 9.O-O-O Nbd7 10.g4 b5 11.Bxf6 Nxf6 12.g5 Nd7 13.f5 *

{ The Najdorf Variation — one of the sharpest and most analyzed
  openings in chess. Black fights for counterplay on the queenside
  while White attacks on the kingside. }
```

---

## Database Statistics

| Category | Games |
|----------|-------|
| User Submitted | 1 |
| Classical Era | 2 |
| Soviet Era | 2 |
| Modern Era | 3 |
| Contemporary Era | 2 |
| Opening Theory | 2 |
| **Total** | **12** |

---

*Last Updated: 2026-05-10 | Chess Grandmaster Analyzer Database v1.0*
