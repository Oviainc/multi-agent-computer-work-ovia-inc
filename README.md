# Multi-Agent Computer Work, an OVIA original

OVIA is a studio and a lab that designs, builds and runs technology for anyone, in any domain: systems that answer, learn, create, immerse, secure and last, all of it managed end to end.

## What this programme is

One home for the multi-agent computer-work programme: agents working on real computers, across Windows, macOS and Linux, driving desktops, browsers and terminals, and running coding sessions in parallel, under one set of control rules and one connection architecture. This repository holds the programme map, the cross-platform matrix and the rules the work runs under. The pieces themselves live in their own repositories, linked below. Nothing here is a finished product yet: this is the scaffold the programme is organised around, and the documents state plainly what is verified, what is design, and what is still open.

## The pieces already in motion

- **NOCA** (fork: https://github.com/Oviainc/noca-ovia-inc, forked Dec 22, 2026). A computer-use agent with controls held outside the model: the agent runs in a sandbox, plans and acts through desktop, browser and terminal tools on an isolated target machine, and works under tool approvals and a recorded action trail. Fork verdict: keep as reference, pending the use evaluation. Apache 2.0 upstream.
- **Switch** (fork: https://github.com/Oviainc/switch-ovia-inc, forked Dec 23, 2026). Shared project rooms for coding agents: open-source AI teammates working alongside a team in Slack, Teams, Discord, Telegram and Mattermost, with a console that installs on macOS, Windows and Linux and a server that can be self-hosted. Fork verdict: keep as reference; the upstream licence (Apache 2.0 plus Commons Clause) bars selling the software or a derivative, so the fork is a design reference, not a build base.
- **Agent of Empires** (fork in preparation Dec 23, 2026; link to be added: https://github.com/Oviainc/agent-of-empires-ovia-inc). Parallel coding-agent sessions with git worktree isolation, watched from a tmux terminal dashboard and a web dashboard served by the tool itself. Runs on Linux and macOS, and on Windows through WSL2.

## The connection layer: the tunnel

The programme is organised around a tunnel, the way ConnectWise remote sessions work. Each machine in the programme, Windows, macOS or Linux, runs a small agent that connects out through a tunnel to one central session point. The connection starts from the machine side, so a machine is reachable and drivable without inbound access, without open ports, and without being on the same network as the operator. Each machine carries its own identity at the central point, and sessions open against that identity.

The tunnel is a design rule for the programme, not a built component. None of the three pieces above supplies it on its own: NOCA expects its controllers reachable over HTTPS services on the target machine, and Agent of Empires sessions stay on the host they run on. Closing that gap is the reason this repository exists.

## The session layer: drive controls and direct chat

A session over the tunnel carries two things side by side: the drive controls (desktop, browser, terminal, or a coding-agent session, depending on the piece) and a direct chat channel inside the session itself. The operator can talk straight to the machine session, and to whoever sits at that machine, without switching to a separate tool, the way chat rides inside a ConnectWise remote support session. Chat is part of the session record: it is logged with the session evidence, so what was said sits beside what was done. Like the tunnel, the in-session chat channel is part of the architecture this repository is organised around, not a component already built.

## Control rules

The control rules come from the NOCA work and apply across the whole programme, on top of the tunnel:

- **No credentials inside the agent sandbox.** Provider credentials stay outside the sandbox and reach the work through a router or an equivalent gate, never as files or values the agent itself holds.
- **Approval bound to the exact action.** An approval covers the specific action shown, not a class of actions and not the session as a whole.
- **Evidence before a task closes.** A task closes on recorded evidence: the action trail, the session log, the chat record and the result, open to inspection.
- **Throwaway targets for trials.** Experiments run against throwaway target accounts or virtual machines, so a trial can be discarded whole.

## The matrix

The cross-platform matrix is the spine of the programme and lives in [MATRIX.md](MATRIX.md): one row per piece, its standing on Windows, macOS and Linux, what it can drive, and the control rules that apply to it. Cells rest on the verified fork records; anything not yet verified is marked as such rather than filled in by guesswork.

## Story

The programme grew out of three arrivals in two days. NOCA landed first, forked on Dec 22, 2026 on an order to fork it and see how to use it, and it brought the control shape with it: an agent in a sandbox, credentials held outside, approvals on actions, and a recorded trail an assessor can read. Switch followed on Dec 23, 2026, bringing shared rooms where agents and people work in the same chat platforms, and Agent of Empires came the same day, bringing parallel coding sessions kept apart by worktrees. Each piece solves a different layer of the same problem, and each one assumes the machines it works on are simply reachable. Ja's ruling on Dec 23, 2026 named the missing layer: the connection should be a tunnel, like ConnectWise, with chat inside the session. This repository is where the pieces, the matrix and that connection architecture are held together as one programme, so the next build starts from a map instead of from three separate forks.

Got questions?

Licensing: Free to run and read. Anyone may download, run and read this repository, including inside a company, at no charge. Redistribution, resale, hosting as a service, and embedding in a paid product need a written OVIA licence. Copyright OVIA. All other rights reserved.
