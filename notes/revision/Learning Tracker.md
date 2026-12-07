---
tags:
  - study/revision
status: active
created: 2026-11-18
updated: 2026-11-25
---

# Learning Tracker

This is the memory of your learning sessions. The `teach`, `quiz` and `revise` skills read and update it, and you can edit it by hand too. Keep the table columns as they are, so the skills can parse them.

## Learner Profile

- **Current focus:** Week 1 of the [Learning Plan](Learning%20Plan.md) (23 to 29 Nov 2026): Networking I on Monday, Wednesday and Friday, Linux I on Tuesday and Thursday.
- **Goals and deadlines:** proposed, not yet confirmed: AWS SAA by late January 2027, CKA by late March 2027, capstone platform project by early May 2027. Each moved one week after the placement quiz added a Linux block.
- **Preferred session length:** assumed 60 to 75 minutes on weekdays and a 3-hour Saturday lab block; confirm.
- **Learning style:** stated on 2026-11-23: dense, jargon-heavy explanations don't land. Start with an everyday analogy, define every term before using it, teach in short chunks with a worked example after each, and keep chat explanations equally plain. Networking now starts from [0 - Networking in Plain Language](../shared-foundations/networking/0%20-%20Networking%20in%20Plain%20Language.md). On 2026-11-24: multi-column reference tables in chat didn't land, so cover one feature per chunk. A short hands-on WSL demo fixed a misconception that two analogies couldn't; reach for one early.
- **Known strengths:** from the resume, not yet tested in a session: CI/CD with GitHub Actions and Jenkins, Docker and ECS, CloudFormation, Ansible, Git and SCM migration, Bash, PowerShell and Python scripting. Tested on 2026-11-23: systemd basics (start versus enable, `systemctl status`).
- **Known weak areas:** tested in the placement quiz on 2026-11-23 (2.25 / 8): reading errors to locate how far a request got, CIDR sizing, longest prefix match, the order of DNS, TCP, TLS and HTTP, Linux permissions, exit codes under `set -euo pipefail`, and finding the process on a port. Not yet tested: no project experience with Kubernetes, Terraform, or Prometheus with Grafana and Loki; algorithms practice not started. After Linux I on 2026-11-24: listen addresses (`127.0.0.1` versus `0.0.0.0`) and explaining rules in their own words. The learner applies first-match correctly but doesn't yet state it.

## Review Queue

Each row is something worth recalling. A correct recall moves it up one box; a miss sends it back to box 1 and adds 1 to Misses. An item with 3 or more misses gets re-taught instead of drilled again.

| Box | Review again after |
| --- | --- |
| 1 | 1 day |
| 2 | 3 days |
| 3 | 7 days |
| 4 | 16 days |
| 5 | 35 days |

| Topic | Note | What to recall | Box | Misses | Last reviewed | Next due |
| --- | --- | --- | --- | --- | --- | --- |
| Networking: TCP failure modes | [Fundamentals of Networking](../shared-foundations/networking/1%20-%20Fundamentals%20of%20Networking.md), "Hidden Details / Caveats" | What "connection refused" and "connection timed out" each prove about how far a TCP connection got, and why security groups and NACLs cause timeouts, never refusals | 1 | 1 | 2026-11-25 | 2026-11-26 |
| Networking: CIDR sizing | [Internet Protocol (IP)](../shared-foundations/networking/2%20-%20Internet%20Protocol%20%28IP%29.md), "CIDR Notation" | Size and range of a CIDR block by the block-size method (10.0.4.0/22 is 10.0.4.0 to 10.0.7.255), and the five addresses AWS reserves in every subnet | 2 | 1 | 2026-11-25 | 2026-11-28 |
| Networking: longest prefix match | [Internet Protocol (IP)](../shared-foundations/networking/2%20-%20Internet%20Protocol%20%28IP%29.md), "Route Tables" | Why the most specific matching route wins over 0.0.0.0/0, and how to predict the target for a destination | 1 | 2 | 2026-11-25 | 2026-11-26 |
| Networking: request stages | [Fundamentals of Networking](../shared-foundations/networking/1%20-%20Fundamentals%20of%20Networking.md), "HTTP And HTTPS" | The order DNS, TCP, TLS, HTTP and why; naming the failed step from an error (an expired certificate is TLS; any HTTP status code means the network path worked) | 1 | 2 | 2026-11-24 | 2026-11-25 |
| Networking: CIDR overlap and peering | [Networking in Plain Language](../shared-foundations/networking/0%20-%20Networking%20in%20Plain%20Language.md), "Small Details That Matter Later" | Can `10.0.0.0/16` peer with `10.0.128.0/17`? With `10.0.0.0/8`? Why does containment in either direction block peering (each side's `local` route claims the other's addresses)? | 1 | 3 | 2026-11-25 | 2026-11-26 |
| Networking: firewalls see post-NAT addresses | [Networking in Plain Language](../shared-foundations/networking/0%20-%20Networking%20in%20Plain%20Language.md), Part 3 | A security group allows only the office's `/32`: who in the office can log in, who can't, and what error do the blocked people see? (The firewall sees the NAT'd public address; blocked people see a timeout.) | 1 | 2 | 2026-11-25 | 2026-11-26 |
| Linux: file permissions | [Users Groups and File Permissions](../shared-foundations/linux/1%20-%20Users%20Groups%20and%20File%20Permissions.md), Parts 3 and 4 | Reading a permission string: owner, then group, then others, with exactly one set applying; octal 4, 2, 1; scripts need both read and execute | 2 | 2 | 2026-11-25 | 2026-11-28 |
| Linux: systemd and journald | [systemd and journald](../shared-foundations/linux/3%20-%20systemd%20and%20journald.md), Parts 3, 4 and 7 | `start` versus `enable` (the `.wants` symlink); `journalctl -u`, `-b` and `-f`; `daemon-reload` after editing a unit | 1 | 1 | 2026-11-25 | 2026-11-26 |
| Bash: exit codes and pipefail | [Bash](../shared-foundations/linux/Bash.md), "Script Header And Safety Options" | Tracing exit codes under `set -euo pipefail`: grep exits 1 when nothing matches, pipefail fails the pipeline, `set -e` stops the script; tolerating expected failures explicitly | 1 | 1 | 2026-11-25 | 2026-11-26 |
| Linux: ports and signals | [Processes Ports and Signals](../shared-foundations/linux/2%20-%20Processes%20Ports%20and%20Signals.md), Parts 4 and 6 | Finding which process holds a port with `ss -ltnp` or `lsof -i` (not `ps`), and why SIGTERM comes before SIGKILL | 2 | 1 | 2026-11-25 | 2026-11-28 |
| Linux: listen address and refused | [Processes Ports and Signals](../shared-foundations/linux/2%20-%20Processes%20Ports%20and%20Signals.md), Part 3 | An app shows `127.0.0.1:5432` in `ss -ltnp`: what happens connecting from the same machine, and from another machine whose traffic the firewall allows? Why is it refused rather than timed out, and what is the fix? | 1 | 1 | 2026-11-25 | 2026-11-26 |
| Linux: ownership of new files and setgid folders | [Users Groups and File Permissions](../shared-foundations/linux/1%20-%20Users%20Groups%20and%20File%20Permissions.md), Parts 1, 5 and 8 | Who owns a new file, and which group does it get (the creator's primary group)? What changes inside a setgid folder (`drwxrwsr-x`)? Who may run `chgrp` or `chown`? | 1 | 1 | 2026-11-25 | 2026-11-26 |

## Session Log

Newest first. Each entry uses this shape:

```text
### YYYY-MM-DD: Topic (teach | quiz | revise)
- Covered:
- Score:
- Misconceptions:
- Added to queue:
- Next step:
```

### 2026-11-25: Second spaced review (revise)

- Covered: 11 of 12 queue items, interleaved Linux, Bash and networking, with fresh scenarios. Request stages held back: quizzed twice but never taught, so it is tested after today's lesson. Started in one session and finished in another, because an answer beginning with `/20` was swallowed as an unknown slash command.
- Score: 3 correct, 4 partly correct, 4 incorrect. Correct: file permissions (first match applied and stated as a rule, a clear step up), CIDR sizing (`10.20.48.0/20`: 4,096, 10.20.48.0 to 10.20.63.255, 4,091 usable; didn't know which five AWS reserves), ports and signals (`ss -lntp` with `-p` this time, SIGTERM then SIGKILL; didn't say why not `ps`). Partly: pipefail (outcome and `|| true` fix right, but blamed empty output rather than grep's exit code 1; didn't know what each of `-e`, `-u`, `pipefail` does until taught, then reasoned grep exit 2 for a missing file and that `|| true` hides it), TCP failure modes (refused versus timed out and the SG cause right; Monday's refusal blamed on username and password again; first check was `ping`), systemd (`enable` and `daemon-reload` right, the symlink location vague, missed `-b` for the current boot), longest prefix match (all three targets right, but described `pcx -> vgw` as chained and defined `0.0.0.0/0` as the internet gateway again). Incorrect: CIDR overlap and peering (X and Y right, the direction no longer inverted, but missed that `/8` containing A is overlap too; no local-route reason; called peering a VPN), post-NAT firewalls (knew the SG sees the public IP, but said refused instead of timed out, and didn't give the `/32` of the NAT address or its effect on the other 24 people), listen address (said timed out; didn't know why a bind to `127.0.0.1` refuses), setgid (called the group the owner of `index.html`; thought setgid keeps other teams out instead of new files inheriting the folder's group; `chown`/`chgrp` rules right).
- Misconceptions: empty output read as failure (Bash only sees exit codes); refused blamed on authentication (it happens before the app); `ping` used as a port test; routes thought to chain; `0.0.0.0/0` still equated with the IGW; containment only checked one way for overlap; SG blocks thought to refuse; owner and group labels mixed up again.
- Fell back to box 1: CIDR overlap and peering (Misses 3, re-teach rather than drill), post-NAT firewalls, listen address, setgid. Moved to box 2: file permissions, CIDR sizing, ports and signals (due 2026-11-28).
- Next step: today's routing and NAT lesson, then the request stages lesson and its first test. Re-teach CIDR overlap and peering with a drawing and a worked example from the `local` route. Run the leftover permissions lab, adding the `127.0.0.1` versus `0.0.0.0` refused case and a setgid folder demo in WSL. Refused versus timed out came up in three items today (TCP failure modes, post-NAT, listen address): teach it as one rule with a lab, not three separate facts.

### 2026-11-24: Linux I: permissions, ports, systemd (teach)

- Covered: [Users Groups and File Permissions](../shared-foundations/linux/1%20-%20Users%20Groups%20and%20File%20Permissions.md) (owner and group labels, `id`, `/etc/passwd` and `/etc/group`, re-login after a group change, new-file ownership, `chgrp`/`chown`, setgid folders, the file-type character, the first-match rule, octal, the meaning of r/w/x on directories); [Processes Ports and Signals](../shared-foundations/linux/2%20-%20Processes%20Ports%20and%20Signals.md) (PIDs, EADDRINUSE, `sudo ss -ltnp`, `kill $(lsof -t -i :PORT)`, `127.0.0.1` versus `0.0.0.0` with a WSL lab); [systemd and journald](../shared-foundations/linux/3%20-%20systemd%20and%20journald.md) (unit files, `start` versus `enable` and the `.wants` symlink, `is-enabled`/`is-active`, `daemon-reload` versus `reload`). All three notes were written this session.
- Score: the first-match rule applied correctly three times (`r--rw-rw-` owner, `604` group member versus stranger, the lab prediction); octal 640 correct; `enable` without `start` correct; restart without `daemon-reload` correct. New-file group was right, but the owner and the no-setgid case were left out. Kill order right, but no PID was given at first. The `127.0.0.1` bind needed three attempts: an analogy, a phone-number analogy, then a WSL lab, after which the learner predicted refused on the same machine correctly. Explain-back was weak: permissions were stated as "r on your user" without the rule; ports didn't answer how a running app can refuse; systemd named `daemon-reload` but missed `enable`.
- Misconceptions: read `priya devs` as "priya is in devs" (they are two independent labels); thought a password problem causes "connection refused" (authentication comes after the connection); read localhost as "the server" rather than one of its addresses, and at one point inverted which side works; tried `ss | grep pid | kill` (kill takes arguments, not stdin, and the grep matches every line); uses "ping" for any connection test.
- Added to queue: listen address and refused; ownership of new files and setgid folders.
- Learner feedback: a chunk with three reference tables (file type, s/S, setuid/setgid/sticky) didn't land, so cover one feature per chunk in chat. The hands-on WSL demo resolved what two analogies couldn't.
- Next step: tomorrow's `/revise` (12 items). Open the explain-backs with the first-match rule stated in words. On Wednesday, routing and NAT, plus a short lesson on request stages. Unfinished: the permissions lab was predicted correctly but not yet run, and its cleanup is in the session. Thursday: Linux continued (journalctl, `Restart=`, exit codes).

### 2026-11-24: First spaced review (revise)

- Covered: all 10 queue items, interleaved networking and Linux, with fresh scenarios.
- Score: 0 correct, 6 partly correct, 4 incorrect. Partly: TCP failure modes (knew refused means host reached, still blamed the security group), CIDR sizing (/21 size and 2,043 right, last address 172.16.10.255 from adding 3 bits instead of block size 8), systemd (start versus enable right, no symlink, no daemon-reload), pipefail (outcome right, blamed wc instead of grep's exit 1), ports and signals (SIGTERM before SIGKILL well reasoned, `ss -tln` without `-p`), post-NAT firewalls (timeout reasoning correct, missed that all 40 office users share the NAT IP). Incorrect: file permissions, request stages, longest prefix match, CIDR overlap and peering.
- Misconceptions: permissions combined across sets ("others has x, so a group member can run it") instead of first match; `0.0.0.0/0` read as the IGW's address rather than "any destination"; local route confused with the VPN route; peering rule inverted (non-overlapping is "outside our zone, can't connect", overlap and containment "can"); 502 read as server unreachable, and TLS read as the server checking the user. The learner noted, correctly, that the request stages were never taught, only quizzed.
- Fell back to box 1: all 10 stay in box 1, due 2026-11-25. Misses now 2 on permissions, request stages, longest prefix match and peering.
- Next step: teach rather than drill request stages (never taught) and CIDR overlap and peering (the same misconception twice, now reversed). Longest prefix match and `0.0.0.0/0` fit Wednesday's routing lesson. Linux I (Tuesday) should cover permissions first-match, `enable` symlinks with `daemon-reload`, and `ss -ltnp`. Note gap: still no Linux notes for permissions, systemd or ports and signals.

### 2026-11-23: CIDR in real life (teach)

- Covered: Rewrote the networking on-ramp in plain language at the learner's request: [0 - Networking in Plain Language](../shared-foundations/networking/0%20-%20Networking%20in%20Plain%20Language.md). Then CIDR sizing and range by hand, and three real-world stories: a too-wide SSH rule, EKS subnet exhaustion, and overlapping ranges (home VPN, company merger, Docker's bridge network).
- Score: `10.0.32.0/19` fully correct (8,192 addresses, ends `10.0.63.255`), with no help beyond the step prompts. Correctly reasoned that a task outside the security group's range times out, but didn't say why (silent drop) until prompted. On `/32`: right that it's one address, but missed the timeout error and NAT. On peering: answered "yes" for a `/17` inside the VPC; reasoned out the local-route mechanism; then, on the three-option question, got a) and b) right but chose c) (`/8` containing the VPC) as safe.
- Misconceptions: treats containment as compatibility for separate networks, "their range inside mine is bad, mine inside theirs is fine" (corrected: no shared address in either direction); thought subtraction had to start from the lower prefix (both routes work, both give the same free bits); didn't connect a firewall rule with NAT (the firewall sees the shared public address).
- Added to queue: CIDR overlap and peering; firewalls see post-NAT addresses.
- Learner feedback: the upgraded notes were too dense and jargon-heavy, so lead with analogies, define terms first and keep chunks short. Recorded in the learner profile. Real-world stories ("what's the use of this?") landed well; use them for each new topic.
- Next step: tomorrow's `/revise` (10 items due, including today's). Then Linux I on Tuesday. On Wednesday, Part 2 (routing) and NAT, with an explain-back of today's overlap rule as the warm-up.

### 2026-11-23: Placement quiz, networking and Linux (quiz)

- Covered: TCP failure modes, CIDR sizing, longest prefix match, the stages of an HTTPS request, Linux permissions, systemd and journald, exit codes under `set -euo pipefail`, ports and signals. Started 2026-11-18. The remaining four networking questions were skipped because no result on them could have shortened the networking block.
- Score: 2.25 / 8. Networking 1.0 / 4, Linux 1.25 / 4. By type: debugging 0.25 / 1, calculation 0 / 1, prediction 0.75 / 3, ordering 0.25 / 1, scenario 1.0 / 2.
- Misconceptions: reads "connection refused" as a network failure, when it proves the host was reached; believes NACL drops don't cause timeouts; assumes every subnet is a /24; puts TLS before TCP; places an expired certificate at DNS and an HTTP 503 at TCP; reads permissions without the owner, group, others first-match rule; predicts script behaviour from intent rather than exit codes; uses `ps` to find the owner of a port. Two patterns underneath: errors are read as "connectivity is broken" instead of "how far did the request get?", and tools are known by name from daily use without the mechanism underneath.
- Added to queue: 8 items, all in box 1, due 2026-11-24.
- Next step: Week 1 of the Learning Plan. Phase 1 grew to nine weeks with a Linux block. Note gaps found: the VPC note doesn't list the five reserved addresses or say that security groups and NACLs drop silently, and the vault has no Linux notes beyond Bash.
