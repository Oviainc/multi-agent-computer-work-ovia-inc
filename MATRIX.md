# The cross-platform matrix

The spine of the multi-agent computer-work programme. One row per piece: where it stands on Windows, macOS and Linux, what it can drive, and the control rules that apply to it. Cells rest on the verified fork records named at the foot of this document. Anything the records do not settle is marked not yet verified rather than filled in by guesswork.

## The layers the matrix sits in

| Layer | What it is | Standing |
| --- | --- | --- |
| Connection layer: the tunnel | A small agent on each machine (Windows, macOS, Linux) connects out through a tunnel to one central session point, the way ConnectWise remote sessions work. Outbound-only from the machine side, per-machine identity at the central point, no inbound access, no open ports, no shared network needed. | Design rule for the programme (Ja, Dec 23, 2026). Not a built component. None of the three pieces supplies it: NOCA expects its controllers reachable over HTTPS on the target machine, and Agent of Empires sessions stay on the host they run on. The tunnel is the gap this repository exists to close. |
| Session layer | What a session over the tunnel carries: the drive controls for the piece in use, and beside them a direct chat channel per machine session, so the operator talks straight to the session, and to whoever sits at that machine, inside the session itself. Chat is logged with the session evidence. | Design rule for the programme (Ja, Dec 23, 2026). Not a built component. |
| Agent layer | The three pieces in the matrix below: the computer-use agent, the shared rooms, and the parallel coding sessions. | Forks held in the Oviainc collection, verdicts recorded in their fork packages. |
| Control rules, on top of every layer | No credentials inside the agent sandbox. Approval bound to the exact action. Evidence before a task closes. Throwaway target accounts or virtual machines for trials. | Carried from the NOCA work; applies across the programme, tunnel included. |

## The matrix

| Piece | Windows | macOS | Linux | What it can drive | Control rules that apply |
| --- | --- | --- | --- | --- | --- |
| NOCA (fork: https://github.com/Oviainc/noca-ovia-inc) | Not yet verified. The fork record describes target machines provisioned as virtual machines or reached over SSH, and does not settle per-OS target coverage. | Not yet verified, same basis as the Windows cell. | Verified in part: the agent sandbox image is Ubuntu 24.04. Target desktop coverage on Linux hosts is not yet verified. | Desktop, browser and terminal, on an isolated target machine, through services running on that machine. Verified from the upstream description held in the fork record. | Source of the programme rules, and all four apply: provider credentials kept out of the sandbox by the CLI router, configurable tool approvals, recorded actions and outcomes open to inspection, isolated target machines. |
| Switch (fork: https://github.com/Oviainc/switch-ovia-inc) | Verified: the console installs on Windows (installer from the upstream releases). | Verified: the console installs on macOS, Apple Silicon and Intel builds. | Verified: the console installs on Linux, AppImage and DEB, x64 and ARM64. The server can be self-hosted. | No desktop, browser or terminal driving of its own. Shared project rooms in Slack, Teams, Discord, Telegram and Mattermost, where agents and people work side by side. | Its own controls are verified in its record: per-room access control and connectors switched per workspace. The programme control rules apply on top wherever Switch pieces are used. Upstream licence (Apache 2.0 plus Commons Clause) bars selling the software or a derivative, so reference use only. |
| Agent of Empires (fork in preparation; link to be added: https://github.com/Oviainc/agent-of-empires-ovia-inc) | Via WSL2, per the programme handover record. | Yes, per the programme handover record. | Yes, per the programme handover record. | Terminal: parallel coding-agent sessions watched from a tmux dashboard. Browser, in part: a web dashboard served by the tool itself (aoe serve). Desktop driving is not claimed. Sessions are isolated from each other by git worktrees. | Worktree isolation per session is its own, per the handover record. The programme control rules apply on top wherever its sessions run. |

## Verification basis

- NOCA cells rest on the fork package at github-new-forks-2026-12-22-noca (STATUS.md and VERDICT.md, upstream verified live Dec 22, 2026).
- Switch cells rest on the fork package at github-new-forks-2026-12-23-switch (STATUS.md, VERDICT.md and the upstream README saved there, upstream verified live Dec 23, 2026).
- Agent of Empires cells rest on the programme handover facts of Dec 23, 2026. Its fork package is in preparation; when it lands, the cells get rechecked against its STATUS and VERDICT files.
- The tunnel and the in-session chat channel are design rules set by Ja on Dec 23, 2026. They describe the architecture the programme is organised around. No cell in this matrix claims either one is built or running.
