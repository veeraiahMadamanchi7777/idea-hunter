# Process

## Roles
| Who | Does |
|---|---|
| Claude (research session) | Researches, writes the full idea batch, checks competitors, records the round |
| ChatGPT | Does its own web research, brings about 5 ideas, and ranks everyone's ideas together |
| Cursor | Brings its own ideas, and writes the code for a chosen prototype |
| Claude (build session) | Writes the spec and tests first, reviews Cursor's code, runs the tests |

## Each round (back to back, rounds 30 to 59)
1. **Read** IDEAS.md so no rejected idea comes back.
2. **Research** the web, open papers, X and LinkedIn. X and LinkedIn are read-only.
3. **Aim at technical problems we can solve and prove** (from round 29): sharp failures in AI agents, MCP, git, builds, databases, browsers, terminals and similar tools. Each must be triggered on demand and shown before and after. Small is fine if it is real and interesting. Rounds 1 to 28 followed earlier aims.
4. **Complete 5 to 10 ideas** before asking anyone: pitch, who has the problem weekly, closest tool, kill test.
5. **Drop the weak ones** where a good free tool already exists.
6. **One combined message**: ChatGPT searches for 10 ideas of its own, Claude brings 10, and ChatGPT compares all 20 in one ranking. No back-and-forth.
7. **Check** the claims the decision depends on. Claude can overrule, with the reason written down.
8. **Record** the round here and update IDEAS.md.
9. **Rate and build**: Claude gives its own score. If ChatGPT says BUILD and Claude scores it 7 or more, it is built without waiting for the owner.
10. **Each build** has its own session, folder and public GitHub repo, uses Claude and Cursor together, and includes a short explainer video.

## Rules
- This repo is public: no personal details, private messages, account data or secrets.
- Say what was verified and what was not.
- Each prototype is pushed to its own public repo only after its tests pass and its files are checked for personal details.
