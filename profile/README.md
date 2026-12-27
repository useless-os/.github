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

**Experimental on `main`.** A resident or paired agent can [delegate a job](https://github.com/rpgeeganage/useless_os/blob/main/docs/SOFTWARE_FACTORY.md#delegate-one-job), disconnect and collect the result with `factory.status`.

- [Run a factory program](https://useless-os.github.io/how-to/program/). Give Useless OS one goal across approved projects. It can coordinate builders and reviewers, verify a change and [advance a checked release](https://useless-os.github.io/how-to/rollout/).
- [Export scoped metrics](https://useless-os.github.io/how-to/metrics/) as JSON or Prometheus gauges. Track queue times, retries, cleanup and rollout health.
- [Verify a first job](https://useless-os.github.io/how-to/first-run/). Ask `factory.onboard` for the intended task. Pair once, run the example and reconnect to check cleanup.
- [Choose the isolation requirement](https://useless-os.github.io/isolation/). A job can request a container, an OpenShell gateway, gVisor or a Kata microVM. Unavailable routes stop. [Track live tests and physical devices](https://useless-os.github.io/validation/), including pending microVM and Raspberry Pi trials.
- Start with the [agent task index](https://useless-os.github.io/how-to/tasks.json) and [check access](https://github.com/rpgeeganage/useless_os/blob/main/skills/factory-preflight/SKILL.md). A paired agent can reuse a verified profile. A resident agent loads the device recipe through `skill.read`. Routine jobs need no console.
- [Follow a refund bug through two attempts](https://useless-os.github.io/#workflow). Ask `factory.discover` for an approved pipeline, then send a goal or proposed files with `factory.execute`. The device rebuilds in a clean sandbox, runs private checks and signs the verified change.
- [Connect a monitor or specialist](https://github.com/rpgeeganage/useless_os/blob/main/docs/FACTORY_WORKFLOWS.md) for diagnosis, bounded repairs and optional OpenTelemetry logs, metrics and traces. Incident jobs cannot publish. A separately authorized change can open a Git branch or draft pull request.
- Give `factory.solve` a Python goal, tests and an expected answer. A configured model can write the worker and make one correction. The device returns source only after the checks pass.
- [Inspect a repository](https://useless-os.github.io/how-to/prepare/) with `factory.prepare`. Check tools and approved dependencies before running code. A Python pipeline can [require regression tests and coverage](https://useless-os.github.io/how-to/quality/).
- [Schedule jobs across enrolled devices](https://useless-os.github.io/how-to/pool/) with a private controller. [Promote or roll back a signed worker](https://useless-os.github.io/how-to/delivery/) for on-demand sandbox calls. The [local benchmark](https://useless-os.github.io/#delivery) used two services sharing one engine.
- Send an approved Python, Make, Rust, Go or Node.js project to `factory.submit`. [See how a test failure stops the job](https://useless-os.github.io/#openshell).
- Already have Python code? [Compare the resident and A2C requests](https://useless-os.github.io/#factory-request) for `sandbox.run`.

[One runtime adapts to the hardware](https://github.com/rpgeeganage/useless_os/blob/main/docs/FEATURES.md). A small board can use a remote gateway. Larger hosts can run up to four jobs across enrollments. Use the [runtime setup guide](https://github.com/rpgeeganage/useless_os/blob/main/docs/OPENSHELL.md) to prepare approved profiles.

The device handles sandbox cleanup. Supplied Python and model generation require explicit opt-in. You can also ask `factory.plan` how to add a role from `SKILL.md` or install a reviewed worker.

[Browse the factory how-tos](https://useless-os.github.io/how-to/). Try a [local model and two A2A specialists](https://useless-os.github.io/how-to/model/), [verify a signed change offline](https://useless-os.github.io/how-to/evidence/), [recover an interrupted check](https://useless-os.github.io/how-to/recovery/) or [trace a job](https://useless-os.github.io/how-to/observability/). The [GitHub guide](https://useless-os.github.io/how-to/github/) marks the optional live publication step.

Use the [software factory skill](https://github.com/rpgeeganage/useless_os/blob/main/skills/software-factory/SKILL.md) to choose a job and verify its result. In the [Factory console](https://github.com/rpgeeganage/useless_os/blob/main/docs/GUIDE.md#monitor-the-factory), operators can check a specific runtime, open dashboards, confirm cleanup and distinguish failed tests from delayed telemetry.

Managed builds require a configured runtime. Native workers share the service account’s permissions. [Check what’s available](https://github.com/rpgeeganage/useless_os/blob/main/docs/CURRENT_STATUS.md) before choosing a build.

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
