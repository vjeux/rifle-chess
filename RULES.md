# 🔫 Rifle Chess — Rules

A chess variant where **capturing is shooting**: when you take an enemy piece, your piece
does **not** move — it shoots the target from range and stays exactly where it is.

## The Board
Standard 8×8 board, standard start, standard movement (pawns, knights, bishops, rooks,
queens, kings — plus castling, en passant, and promotion).

## Capturing = Shooting
- When you "capture," the enemy piece is **removed**, but your piece **stays on its square**.
- Every piece captures along its normal lines (a rook down a rank/file, a bishop on a
  diagonal, etc.) — it just doesn't relocate to the captured square.
- **En passant**: the passing pawn is shot; your pawn stays put.

## Pawns & Promotion
A pawn promotes only by **advancing** (a non-capture move) to the last rank. Because a
capturing pawn never moves, it cannot promote by capturing.

## Escaping Check
Escape check the usual ways — **or just shoot the checking piece** while your king stays
where it is. That's the signature Rifle tactic.

## How to Win
**Checkmate**, as in normal chess. But tactics change completely: forks and pins are far
weaker, since a defended attacker can simply shoot from safety and never expose itself.

## The Bot
A ~1000-rated bot that plays standard chess adapted to the shooting rule, with human-like
imperfection.
