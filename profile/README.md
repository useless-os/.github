<p align="center">
  <a href="https://useless-os.github.io/"><img src="https://raw.githubusercontent.com/rpgeeganage/useless_os/main/docs/logo-banner.png" width="460" alt="Useless OS"></a>
</p>

<h2 align="center">Every AI agent deserves its own computer.</h2>

<p align="center">
  <a href="https://useless-os.github.io/#demo"><strong>Try a sample task</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/rpgeeganage/useless_os"><strong>Source code</strong></a> &nbsp;·&nbsp;
  <a href="https://useless-os.github.io/how-to/">How-tos</a> &nbsp;·&nbsp;
  <a href="https://useless-os.github.io/skills/">Skills</a> &nbsp;·&nbsp;
  <a href="https://github.com/rpgeeganage/useless_os/blob/main/docs/INDEX.md">Documentation</a> &nbsp;·&nbsp;
  <a href="https://github.com/rpgeeganage/useless_os/releases/latest">Latest release</a>
</p>

**Useless OS turns a Debian computer into an agent.** Another agent can ask what tools it can use, give the computer a job and come back for the result. Useless OS handles the OS details. You decide what the device permits.

Start in a container or on a Debian machine you control. Keep its storage and a named caller can reconnect to its files. Core runs direct tools without a model. For delegated reasoning, configure a provider or build the Local image.

### Agent software factory

**Experimental on `main`.** A resident or paired agent can bring a goal to an approved project, leave while it runs and collect signed evidence. The [agent task index](https://useless-os.github.io/how-to/tasks.json) gives each task’s skills, inputs and checks.

| Task | How an agent does it |
| --- | --- |
| [Verify a first job](https://useless-os.github.io/how-to/first-run/) | Pair once, check access with `factory.onboard` and [run code in a sandbox](https://useless-os.github.io/#factory-request). Reconnect to verify output and cleanup. |
| [Start with a requirement](https://useless-os.github.io/how-to/application/) | A provisioning agent selects an approved [template](https://useless-os.github.io/how-to/templates/) or prepares a pinned repository. [Preview the plan](https://useless-os.github.io/how-to/planning/), dependencies and estimated cost before submission. |
| [Build a project](https://useless-os.github.io/how-to/build/) | [Inspect the repository](https://useless-os.github.io/how-to/prepare/), then test an approved Python, Make, Rust, Go or Node.js project. |
| [Repair a bug](https://useless-os.github.io/how-to/repair/) | Submit a goal or proposed files. Check the fix against independent tests and [verify the signed change](https://useless-os.github.io/how-to/evidence/). Publishing a [draft pull request](https://useless-os.github.io/how-to/github/) requires separate permission. |
| [Run a program](https://useless-os.github.io/how-to/program/) | Coordinate work across approved projects, continue from an active release and [test a canary](https://useless-os.github.io/how-to/rollout/) before promotion. |
| [Operate a service](https://useless-os.github.io/how-to/service/) | Use the authenticated agent API with a fresh sandbox per request. Choose [SQLite, PostgreSQL or MySQL](https://useless-os.github.io/how-to/storage/) for records. Schedule [signed backups and restore drills](https://useless-os.github.io/how-to/backup/) or [transfer a verified application](https://useless-os.github.io/how-to/transfer/) for fresh checks on another device. |
| [Monitor and recover](https://useless-os.github.io/how-to/maintenance/) | Inspect paused work, [export scoped metrics](https://useless-os.github.io/how-to/metrics/), [check service targets](https://useless-os.github.io/how-to/targets/) and follow a checked rollback or a single preauthorized repair. |

Use the [software factory skill](https://github.com/rpgeeganage/useless_os/blob/main/skills/software-factory/SKILL.md) and [how-tos](https://useless-os.github.io/how-to/) to start. Routine work runs through agent tools. The [Factory console](https://github.com/rpgeeganage/useless_os/blob/main/docs/GUIDE.md#monitor-the-factory) helps an operator investigate failures.

[Hardware limits](https://github.com/rpgeeganage/useless_os/blob/main/docs/FEATURES.md) control concurrency. Choose a configured [isolation route](https://useless-os.github.io/isolation/) for managed builds. Native workers share service permissions. The [validation register](https://useless-os.github.io/validation/) distinguishes local Docker results from independent onboarding, live OpenShell, gVisor, Kata microVM and physical Raspberry Pi trials.

### Give your agent a computer

| Start with | What the agent can do |
| --- | --- |
| [Setup skill](https://github.com/rpgeeganage/useless_os/blob/main/SKILL.md) | Prepare a device, request pairing and verify its workspace with a write and readback. |
| [Docker](https://github.com/rpgeeganage/useless_os/blob/main/docs/DOCKER.md) or [ISO, VM and Raspberry Pi images](https://github.com/rpgeeganage/useless_os/blob/main/docs/IMAGE.md) | Choose a build for the target. Physical boot of the Pi image still needs verification. |
| [Agent API](https://github.com/rpgeeganage/useless_os/blob/main/docs/DEBIAN_AGENT_API.md) | Discover permitted tools with `GET /a2c/tools`. Call a tool over A2C or delegate a task over A2A. |
| [Evaluation](https://github.com/rpgeeganage/useless_os/blob/main/docs/EVALUATION.md) | Check the deliverable and report any missing evidence. |

### The dog sleeps. The machine remembers.

A camera disconnects during a test. Five minutes later the test stops. Would you replace the camera?

[Try the guided console](https://useless-os.github.io/#demo) and check the log. Try the second run to see when the only honest answer is “unknown.” The demo uses the device’s Talk, Factory and Files views with scripted responses, sample jobs and public test data. [Compare direct tools and delegation](https://useless-os.github.io/#paths) on the same log.

Have a small log where the first warning points to the wrong cause? [Share a reproducible example](https://github.com/rpgeeganage/useless_os/issues/new) with the evidence and expected answer. Use synthetic or anonymized data and leave out credentials.

[What we’ve tested](https://github.com/rpgeeganage/useless_os/blob/main/docs/CURRENT_STATUS.md) · [Known limits](https://github.com/rpgeeganage/useless_os/blob/main/docs/LIMITS.md) · [Non-commercial license](https://github.com/rpgeeganage/useless_os/blob/main/LICENSE)
