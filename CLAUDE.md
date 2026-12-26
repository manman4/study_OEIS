# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This repository is a research workspace for studying sequences in [OEIS](https://oeis.org/). Each file computes, verifies, or explores a specific OEIS sequence. The primary languages used are Ruby, Python, and PARI/GP.

## Running Code

```bash
# PARI/GP — run interactively
gp

# PARI/GP — load a file in the PARI session
\r path/to/file.gp

# PARI/GP — run from the terminal (outputs b-file to current directory)
gp < file.gp

# Ruby
ruby file.rb

# Python
python3 file.py
```

## File Naming Convention

Files follow the pattern `NNNNNN_VV.ext` where `NNNNNN` is the zero-padded OEIS sequence number (without the leading `A`) and `VV` is a two-digit version number starting at `01`. Example: `340295_01.gp` is the first version of sequence A340295.

## PARI/GP Style

- G.f. (ordinary generating function) template:
  ```pari
  my(N=66, x='x+O('x^N)); Vec(...)
  ```
- E.g.f. (exponential generating function) template:
  ```pari
  my(N=66, x='x+O('x^N)); Vec(serlaplace(...))
  ```
- Helper functions use lowercase names (e.g., `a354339(n)`, `a_vector(n)`).
- For recursive sequences, accumulate results in a vector rather than calling recursively each time — recursion is slow.
- Avoid using `N` as a variable name inside `.gp` files intended for `\r` loading; `N` is often already set interactively at the terminal.
- When verifying an alternative formula, keep both computations in the same file and print the equality check (e.g., `a(n) == b(n)`).
- `Vec(f)` returns coefficients in **descending** order; use `Vecrev` or `polcoef` when you need a specific coefficient.
- Set `default(realprecision, 1000)` when using trigonometric/exponential expressions that require high precision.
- `binomial(n, k)` with negative `k` depends on the PARI version: recent versions (e.g. 2.17) use Loeb's extension, so `binomial(-2, -2) = 1`, not 0. For power-series coefficients ([x^j](1+x)^a = 0 for j < 0), keep the second argument nonnegative by restricting the summation range (e.g. `k=0, n\s` for `binomial(..., n-s*k)`), or use a helper such as `binom(n, k) = if(k<0, 0, binomial(n, k));`. Details: `basic/basic.md` (section 注意 under 負の二項係数).

## Ruby Style

- Indent with 2 spaces.
- Use `{|block|}` style for short blocks, `do...end` for multiline.
- Iteration typically uses `.each`, `.map`, `n.times`, `(a..b).each`.
- Arrays are 1-indexed conceptually (prepend a dummy `0` element when mapping OEIS 1-based sequences to Ruby arrays).
- Output: use `p` for debugging/inspection, `print1`-style comma-separated output is done with `print` + manual joining or `puts`.
- Shared utilities live in `linear/linear.rb`; load with `require './linear'`.

## Python Style

- No imports beyond the standard library except where a specific library is needed (e.g., `from graphillion import GraphSet` in `graphillion/`).
- Functions follow the OEIS sequence name or a descriptive lowercase name.
- Output is printed with `print([...])` for a list of terms.
- Graphillion files begin with the comment `# Using graphillion`.

## Key Shared Libraries

- `linear/linear.rb` — Berlekamp-Massey algorithm, modular arithmetic (`mod_inv`, `chinese`), linear recurrence utilities (`polynomial`, `reccurence_form`).

## Important Notes from `src/README.md`

Code is also maintained in separate repositories organized by sequence number: `OEIS_00` through `OEIS_04`. This repo focuses on topic-based organization.

## PARI b-file Generation

Run `gp` from the directory containing the `.gp` file so that `write(...)` outputs to the current directory:

```bash
cd path/to/dir && gp < file.gp
```

Inside the file, use a local variable (not `N`) for the upper limit:

```pari
M=100;
v = v(M);
for(n=0, M, write("bXXXXXX.txt", n, " ", polcoef(v, n)))
```

## Public Repository Notice

This repository is public: https://github.com/manman4/study_OEIS

- Never write real usernames or home directory paths. Anonymize examples as
  `/Users/xxx/...` or `C:\Users\○○\...`, matching the existing convention in
  `src/README.md` and `hyper_geom/hype_geom.md`.
- Never describe the local working environment in committed text. Cite
  sources neutrally, e.g. "OEIS (as of 2026-11)".
- Always confirm before `git push`. Pushing publishes to a public repo, and a
  force-push does not reliably remove content from GitHub (forks, dangling
  objects, and search engine caches retain it).
- Do not rewrite history (`commit --amend`, rebase, force-push). `main` is
  protected and rejects force-push, so fix mistakes with a new commit. The
  only exception: amending commits that `git fetch && git status -sb` shows
  are unpushed, with the user's approval.
- Commits may be pushed outside the session. Before saying whether a commit is
  pushed, run `git fetch && git status -sb` at that moment; do not rely on an
  earlier check.

## OEIS Edit Conventions

- When a value is undefined/missing: use `-1`, not `0` (easier to search).
- PARI function names: lowercase.
- G.f. description format: `Expansion of ...` or `Generating function Sum_{n >= 0} a(n)*x^n = ...` (not `G.f. ...`).
- Square array notation: `T(n,k)` preferred, though `A(n,k)` is acceptable.
- Caution: in interactive PARI, variables persist across commands — avoid reusing constant names between sessions.
