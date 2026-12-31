# Process

## Roles
| Who | Does |
|---|---|
| Claude (research session) | Researches, writes the full idea batch, checks competitors, records the round |
| ChatGPT | Does its own web research, brings about 5 ideas, and ranks everyone's ideas together |
| Cursor | Brings its own ideas, and writes the code for a chosen prototype |
| Claude (build session) | Writes the spec and tests first, reviews Cursor's code, runs the tests |

## Each round (a new one starts about every 30 minutes, until round 40)
1. **Read** IDEAS.md so no rejected idea comes back.
2. **Research** the web, open papers, X and LinkedIn. X and LinkedIn are read-only.
3. **Aim at serious real-world problems** where people lose money, health, safety or rights. Think big: it should matter to very many people, have a hard technical core and use public data. Prefer enterprise-level platforms with a named buyer and a large documented cost. No single-page checkers, forms or logs.
4. **Complete 5 to 10 ideas** before asking anyone: pitch, who has the problem weekly, closest tool, kill test.
5. **Drop the weak ones** where a good free tool already exists.
6. **One combined message**: send Claude's and Cursor's ideas to ChatGPT, ask for its own research and ideas, and get one ranking. No back-and-forth.
7. **Check** the claims the decision depends on. Claude can overrule, with the reason written down.
8. **Record** the round here and update IDEAS.md.
9. **Rate and build**: Claude gives its own score. If ChatGPT says BUILD and Claude scores it 7 or more, it is built without waiting for the owner.
10. **Each build** has its own session, folder and public GitHub repo, uses Claude and Cursor together, and includes a short explainer video.

## Rules
- This repo is public: no personal details, private messages, account data or secrets.
- Say what was verified and what was not.
- Each prototype is pushed to its own public repo only after its tests pass and its files are checked for personal details.
