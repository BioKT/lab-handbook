# BIOKT Lab Handbook, Chapter 4: Working with AI Agents

**Status:** v1 · **Last revised:** 2026-12-14

---

## 1. Why this chapter exists

Coding agents (Claude Code, Codex, Antigravity and the like) no longer suggest code: they
run commands, write files and submit jobs. In our field, where much of the
craft is scripting, that changes what a day's work looks like. The limiting
factor is no longer execution but **judgment**: knowing what to ask, what the
answer should look like, and when it is wrong.

The danger is not that an agent fails spectacularly; visible failures are
easy. The danger is that **you do not learn enough as it succeeds**: output that looks right,
uses the right words and hides a silent error, produced by someone who can no
longer tell. An agent can generate inputs for months of trajectories in seconds.
But nobody can review the amount of output that is being produced.

So this chapter has one principle and a short list of rules. **The rules are
not optional.** They apply to everyone in the group, at every career stage, on
every machine, and to every agent, not only Claude.

> **The principle.** *Never let an agent generate more than you can
> understand.* No calculation is run until you can say what it computes, why,
> what a correct result looks like, and how you would notice a wrong one.

---

## 2. The rules

### A. Responsibility

1. **You are the author.** Everything an agent writes or runs on your behalf
   is yours. You sign it, you defend it in group meeting and to referees.
   "The agent did it" is never an explanation.
2. **Start with what you already know how to do.** Use agents first on tasks
   you could do by hand, so you can tell when they get it right and when they
   do not. When you use an agent to learn a new method, tell your supervisor
   and first reproduce a known result (a tutorial or a published case)
   before applying it to your own system.
3. **Agents produce drafts. Validation is always yours.** Agents are
   confidently wrong in exactly the places where you know least: rare force
   field combinations, unusual collective variables, edge cases of your system.

### B. Before any calculation: the shield

No job, local or on a cluster, is launched until all of these hold.

4. **Write the pre-flight note.** In the project `LABNOTEBOOK.md` or README,
   in your own words: the question, the system, the method, the expected
   outcome (at least the order of magnitude), the cost in core- or GPU-hours,
   and how you will know it failed. If you cannot write it, you are not ready
   to run. `/preflight` asks the questions one at a time and records your
   answers word for word; it never suggests them. One note can cover a whole
   campaign, as long as it says which runs it covers and how many at most.
   With the group hook installed (§3), the agent cannot launch a job that no
   open note covers.
5. **Pilot before campaign.** Run the smallest calculation that tests the
   protocol (one replica, one window, a short run) and inspect it fully before
   scaling up.
6. **Campaigns need a human sign-off.** A new system, a new method, or any
   batch larger than you have agreed with your supervisor is discussed
   with them before submission. For larger campaigns, also run the
   plan through `/council plan` (§4) and bring its report.
7. **Check the inputs where they will run.** Use `/sim-paths` before
   submitting to a remote machine.

### C. While the agent works

8. **The agent proposes, you decide what matters.** Routine work inside
   the project (reading files, editing scripts, running quick analyses) can
   go ahead without asking each time. You approve anything that submits
   jobs, deletes or overwrites files, touches `data/` or acts outside the
   project. Never switch permission prompts off entirely on shared
   machines. Agents never submit to the HPC clusters (agamede, hyperion)
   unattended.
9. **Ask, do not improvise.** Ambiguous parameters (force field, water model,
   protonation, box, ions, cutoffs) are decided by you, not defaulted by the
   agent. Your `CLAUDE.md` or `AGENTS.md` must say so (§3).
10. **Validate every stage before the next.** After minimisation,
    equilibration and production, look at energy, temperature, pressure,
    density and RMSD yourself. Never assume a previous step succeeded:
    check exit codes, logs and output files ([Chapter 3, §7](03_md_checklist.md)).
11. **Warnings are blockers.** GROMACS/AMBER notes and warnings are
    understood and resolved, never suppressed (`-maxwarn` only with a written
    reason your supervisor has seen).
12. **Keep the context clean.** The agent sees only what is in its context:
    its instructions, the conversation, every file it read and every output
    it got, dead ends included. As a session grows its attention dilutes, and
    old mistakes keep steering its answers. One task per session; at a task
    boundary, save (`/bitacora`, `/checkpoint save`) and `/clear`. Do not
    wait for a crisis (§4).

### D. Code and record

13. **Understand the code that makes your numbers.** You need not read every
    line an agent writes, but you must read, and be able to explain, the
    parts that decide the science: atom selections, units, parameters,
    averaging, error estimates, anything that ends up in a figure or table.
    Check the rest by its behaviour: run it on a case whose answer you
    already know (a reference trajectory, a published value, a hand
    calculation). Code you can neither explain nor test produces no results.
14. **Everything goes in git**, following
    [Chapter 2](02_project_organisation.md): one well-parameterised script
    rather than three near-duplicates the agent produced in three sessions.
15. **Leave a trail.** End each session with `/bitacora` (what was done and
    decided), record jobs with `/jobs`, and note which agent and model were
    used for anything that ends up in a paper.

### E. Confidentiality and safety

16. **Peer review is confidential.** Manuscripts and proposals you are
    reviewing never go into an agent, not even for proofreading.
17. **Unpublished science stays local.** Do not paste novel sequences,
    unreleased structures or collaborators' data into a chat. Point the agent
    to files in the project instead, and only in projects where that is
    allowed.
18. **No secrets.** Passwords, SSH keys and tokens are never typed into, or
    shown to, an agent.

### F. Writing and authorship

19. **You write the science.** Claims, interpretation and conclusions are
    yours. Agents may proofread, restructure and check consistency, and may
    draft descriptive text taken from your files: simulation details,
    methods paragraphs and SI tables of parameters. Check every value in
    such a draft against the actual input and log files.
20. **Verify every reference.** Every citation is checked against the
    actual record, never against the model's memory: that it exists with
    that DOI, authors and year, and that it says what is claimed. An agent
    can do this for you through a literature connector (MCP) such as PubMed,
    bioRxiv or Crossref. Read yourself the papers your argument rests on.
    An unverified reference is a fabricated one.
21. **Disclose.** State the use of AI tools as the journal or funder
    requires, and in theses as the doctoral school requires.

---

## 3. Getting set up

1. Install [Claude Code](https://claude.com/claude-code) on the machines you
   work on (Chapter 1 lists them).
2. Install the group skills from
   [BioKT/Skills-BIOKT](https://github.com/BioKT/Skills-BIOKT)
   (`git clone`, then `bash install.sh`; `git pull && bash install.sh` to update).
3. Put the group's scientific standards in your `~/.claude/CLAUDE.md`. This
   block is the minimum; add your own context below it. For Codex,
   Antigravity or any other agent, put the same block in the instruction
   file it reads (`AGENTS.md` in the project root).

```markdown
## Scientific standards: correctness over speed
- Ask rather than improvise. If a parameter, topology, force field, cutoff
  or protocol step is ambiguous, stop and ask. Never pick a default silently.
- Validate before proceeding. After each major step, report key metrics
  (energy, temperature, pressure, RMSD) and flag anything suspicious.
- Never assume a prior step succeeded. Check exit codes, logs and outputs.
- Prefer known-good protocols. No new flags or workarounds without
  explaining why and getting confirmation.
- Surface uncertainty explicitly.
- Errors and warnings are blockers: understand and resolve them.
- Propose, then execute: describe each non-trivial step before running it.
```

4. Install the pre-flight hook. Add this to `~/.claude/settings.json` on
   every machine where an agent may launch jobs:

```json
"hooks": {
  "PreToolUse": [
    { "matcher": "Bash",
      "hooks": [ { "type": "command", "timeout": 10,
        "command": "python3 ~/.claude/skills/preflight/hooks/preflight_gate.py" } ] }
  ]
}
```

   Before the agent runs `sbatch`, `mdrun`, `pmemd` or a QM code, the hook
   reads the project's `LABNOTEBOOK.md` and `JOBS.md`. No open pre-flight note:
   the launch is blocked. Every open note has used up its runs: you are asked.
   It never approves anything on its own, and it does not see jobs you start
   yourself in a terminal (rule 4 still applies to those).

### Where you run it

The same agent runs in several places. On one machine, the terminal, the
desktop app's Code tab and the editor extensions all read the same
`~/.claude/`, so your standards, permissions, skills and hooks apply in all
of them. Two places do not carry that setup.

| Where | Use it for | Our setup applies? |
|-------|------------|--------------------|
| Terminal (`claude`) | Everything; the only option on rubisco, villin, insulin and calmodulin, over SSH | Yes |
| Desktop app, Code tab | Your Mac or laptop: diffs before you accept, task list, browser pane | Yes, same `~/.claude/` |
| VS Code, JetBrains | Inside your editor | Yes, same `~/.claude/` |
| Mobile, Remote Control | Checking on and steering a session that runs on your own machine | Yes, it is your session |
| Web (claude.ai/code) | Cloud sessions that keep running with the laptop closed | **No**: Anthropic's machine, a copy of the GitHub repository; no `data/`, no access to our machines, no personal skills, deny rules or pre-flight hook |
| Claude app (chat) | Literature (PubMed and bioRxiv connectors), writing, documents | **No**: it does not read `CLAUDE.md`; rules 16 and 17 apply |

**Cloud sessions are for code repositories only** (Skills-BIOKT, an analysis
package). Never use them for simulation projects, unpublished data, or
manuscripts and proposals under review.

The slides from our introductory seminar are in
[BioKT/claude-biokt-slides](https://github.com/BioKT/claude-biokt-slides).

---

## 4. Our workflows

Each stage points to the skill or repository that implements it. Read the
skill's `SKILL.md` before first use: it is short and tells you what it will
ask you.

| Stage | Tool | Where |
|-------|------|-------|
| Start a project | `new_simulation_project.sh` | [BioKT/simulation-project-template](https://github.com/BioKT/simulation-project-template) |
| Stress-test a plan | `/council plan`, `/review-plan` | [Skills-BIOKT](https://github.com/BioKT/Skills-BIOKT) |
| Set up MD (GROMACS) | `/gmx-prep` + [Chapter 3](03_md_checklist.md) | Skills-BIOKT |
| Parameterise a ligand | `/amber-parameterize` | Skills-BIOKT |
| Enhanced sampling | `/plumed-us`, `/plumed-metad`, `/plumed-remd` | Skills-BIOKT |
| Quantum chemistry | `/dft-homo-lumo` | Skills-BIOKT |
| Pre-flight note | `/preflight`, `/preflight check` + the launch hook (§3) | Skills-BIOKT |
| Paths and tracking | `/sim-paths`, `/jobs` | Skills-BIOKT |
| Analysis | Jupyter + MDtraj in `analysis/` | your project repo |
| Record and resume | `/bitacora`, `/checkpoint`, `/todo` | Skills-BIOKT |
| Literature | `/tyler` | Skills-BIOKT |

### Managing context

Context is everything the agent can see right now: its instructions,
`CLAUDE.md`, the skills it loaded, the conversation, every file it read and
every output it got. It is finite, and the more it fills, the worse the agent
attends to any one part of it. A longer session is not a better one.

<img src="figures/context_window.svg" alt="Two context windows: at the start of a session most of the window is free; two hours later it is filled with conversation, files read, tool outputs and dead ends. Below, four habits: one task per session, save then /clear, /compact with a hint, /rewind" width="100%">

*Figure 1. The context window at the start of a session and two hours
later. `/context` shows your own.*

Break at task boundaries, not in the middle of a crisis. Before `/clear`,
write down what matters: `/checkpoint save` records where you are, and the
next session starts from it. `/compact <hint>` carries on with a summary;
the hint says what must survive (the mdp choices, the topology decisions,
the job IDs). `/rewind` (`Esc Esc`) takes the conversation back to before a
wrong turn, but it does not undo edits made from the shell: git is your
undo for those.

### A typical simulation day

Every session has the same frame, whatever you do inside it:

<img src="figures/session_frame.svg" alt="Every session opens with /checkpoint load and /jobs, alternates between planning and acting while /todo captures tasks, and closes with /bitacora, /checkpoint save and /clear" width="100%">

*Figure 2. The frame of a session.*

Open by reading where you left off and what is running. Close by
recording what was done and where to pick up. What happens in between
changes from day to day; the frame does not.

### Preparing and submitting a campaign

When the work of the day is a new calculation, it follows this path:

<img src="figures/campaign_pipeline.svg" alt="Plan, /council plan, /preflight, /gmx-prep, pilot, validate, sign-off, /sim-paths, submit, /jobs" width="100%">

*Figure 3. Preparing and submitting a campaign.*

The agent drafts inputs and scripts; **you** write the pre-flight note
(`/preflight` asks, you answer),
inspect the pilot, get the sign-off and press the button.

---

## 5. Agents in training

Manual fluency comes first. Agent use widens as you show you can evaluate
the output:

| Stage | Agent use |
|-------|-----------|
| BSc / early MSc | **Tutor.** The agent explains concepts, code and errors, and gives hints; you write and debug the scripts yourself. |
| Late MSc / early PhD | **Co-pilot.** Routine plumbing (setup, plotting, file handling) allowed; the code that computes your results you write, or understand well enough to rewrite. Question what the agent tells you. |
| Mid–late PhD, postdoc | **Direct and verify.** Full use, within the rules above, with a reviewable trail. |

Three competencies are non-negotiable, whatever agents can do:

- [ ] Reading and debugging unfamiliar code.
- [ ] Writing a clean script from scratch.
- [ ] Interpreting a trajectory or an output file by inspection.

Your supervisor decides when you move up a stage.

---

## 6. Self-check

### Before you launch anything

- [ ] The pre-flight note is written, in my words, and this run is inside
      the runs it covers.
- [ ] I know the expected result and what a wrong one would look like.
- [ ] I ran and inspected a pilot.
- [ ] My supervisor has seen the plan if it is a new system, a new method or
      a large batch.
- [ ] I can explain the code that computes my numbers, and I tested it on a
      case with a known answer.

### The two-minute test

> **Pick any number you got with an agent's help. Could you explain to
> your supervisor, without the agent open, how it was computed and why it is
> believable?**

If not, you generated more than you understood. Stop and catch up before
running anything else.

---

*BIOKT Lab Handbook, BIOKT group (UPV/EHU – DIPC). Chapter 4.*
