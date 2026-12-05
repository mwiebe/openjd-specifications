# ENV_DAEMON Conformance Tests

Conformance tests for the `ENV_DAEMON` extension defined in [RFC 0014 — Service Daemons](../../../rfcs/0014-service-daemons.md).
The extension is unreleased: the runner skips this folder unless it is named or `--include-unreleased` is given.

## What this extension does

`ENV_DAEMON` lets an Environment run a *daemon*, a long-lived process in each Session that enters the Environment,
beside the Session's Tasks (Template Schemas §4.6). The daemon is the action `onDaemonRun`; the Session launches it
after the Environment's `onEnter`, holds back what could race it (§4.6 item 2: entering the next Environment, launching or
relaunching a later daemon, Tasks and Chunks, and a Service's `onEnter` and launches of its `onRun`) until it is READY, keeps it running and probed while
the Session runs Tasks, relaunches it in place under its `restartPolicy`, and cancels it before the Environment's
`onExit`. `ENV_DAEMON` requires `EXPR` and not `SERVICE`: the `healthCheck` is RFC 0009's `<ServiceHealthCheck>`,
available with `ENV_DAEMON` alone.

```yaml
# <Environment> (§4), each new field permitted only with onDaemonRun
ports: [ { name: <Identifier>, protocol?: TCP | UDP }, ... ]   # 1–10, unique names, no number: runtime-allocated
                                                             #   on 127.0.0.1, read as Env.Port.<name>
healthCheck: <ServiceHealthCheck>                            # §9.4; required, no default; TCP_CONNECT needs a TCP
                                                             #   port, and is an error on a wrapped daemon
restartPolicy: { maxRestarts?: <int> }                       # default 0; no completedTasks
# <EnvironmentActions> (§4.3)
onDaemonRun: <Action>                                        # the daemon; meets "onEnter or onExit"
onDaemonHealthCheck: <Action>                                # iff healthCheck.type is COMMAND
onWrapDaemonRun / onWrapDaemonHealthCheck: <Action>          # WRAP_ACTIONS and ENV_DAEMON; together or not at all
```

| Value | Type | In scope |
|---|---|---|
| `Env.Port.<name>` | `int` | The declaring Environment only: its `variables`, script `let`, actions' `command` and `args`, and embedded files. Not `timeout`, `cancelation`, `hostRequirements`, `enableIf`, `healthCheck`, or `restartPolicy`. |

## RFC rules these tests verify

- **Extension gating** (§1.1 item 3, §4.6 constraints 1 and 7): `onDaemonRun` and the new fields need `ENV_DAEMON`, which
  needs `EXPR`; the daemon wrap hooks need both `WRAP_ACTIONS` and `ENV_DAEMON`; an Environment Template that defines a
  daemon lists `ENV_DAEMON` itself. `SERVICE` is not needed for `healthCheck`.
- **Fields need a daemon** (§4.6 constraint 2): `ports`, `healthCheck`, `restartPolicy`, and `onDaemonHealthCheck`
  are rejected on an Environment without `onDaemonRun`, and `healthCheck` is required with it.
- **Health check** (§4 item 13, §4.6 constraint 4, §9.4): `onDaemonHealthCheck` exactly when the type is `COMMAND`;
  a `TCP_CONNECT` check needs a TCP port and names only TCP ports of the Environment; §9.4's `STDOUT` rules on
  `readinessIntervalSeconds` and `failureThreshold` hold.
- **Ports** (§4 item 12, §4.6.1): 1–10, unique names, `TCP` or `UDP`, and no `port` number.
- **Restart policy** (§4.6.2): `maxRestarts` only, 0 or more, literal or a format string; `completedTasks` is unknown.
- **`Env.Port` scope** (§4 scope item 10, §4.6 constraint 6, §4.6.2): a declared port of the same Environment, read where the
  table above says; not from a Step's script, another Environment, a `timeout`, a `cancelation`, an `enableIf`, or
  `hostRequirements`, nor in a format string `maxRestarts` or health check number, which in a Step Environment may read
  the Step's `let` bindings.
- **Wrapping** (§4.3 `WRAP_ACTIONS` constraints 4 and 6, §4.6.3): a wrapper that a Session enters before a daemon's Environment
  defines both daemon hooks, reported at template validation when both are in the Job Template and some Step's or
  Service's Sessions are known to enter both. The fixtures cover a wrapping Job Environment, a wrapping Step
  Environment, an `ON_REQUEST` wrapper that a Step requests, and a wrapper that only a Service Session enters before a
  daemon's Environment. A wrapper needs no daemon hooks for its own daemon, for a daemon entered before it, or when no
  daemon is entered after it, as for an `ON_REQUEST` wrapper that no daemon's Step requests;
  `WrappedEnv.*` is in scope in the daemon hooks and not in a daemon's own `onDaemonRun`; a wrapped daemon has no
  `TCP_CONNECT` health check and uses `COMMAND` or `STDOUT`.

## Fixtures

### `job_templates/`

| Fixture | Expect | What it checks |
|---|---|---|
| [`4.3--daemon-hooks-without-env-daemon.invalid.yaml`](job_templates/4.3--daemon-hooks-without-env-daemon.invalid.yaml) | invalid | Section 4.3 item 9, Section 4.6 constraint 7 (RFC 0014): onWrapDaemonRun and onWrapDaemonHealthCheck need ENV_DAEMON as well as WRAP_ACTIONS. |
| [`4.3--daemon-hooks-without-wrap-actions.invalid.yaml`](job_templates/4.3--daemon-hooks-without-wrap-actions.invalid.yaml) | invalid | Section 4.3 item 9, Section 4.6 constraint 7 (RFC 0014): onWrapDaemonRun and onWrapDaemonHealthCheck need WRAP_ACTIONS as well as ENV_DAEMON. |
| [`4.3--on-request-wrapper-not-before-daemon.yaml`](job_templates/4.3--on-request-wrapper-not-before-daemon.yaml) | valid | Section 4.3 WRAP_ACTIONS constraint 6 (RFC 0014) with ENV_PARAMS: the ON_REQUEST wrapper is requested only by a Step that runs no daemon, and the Step with a daemon does not request it, so no Session enters a daemon's Environment after the wrapper, and the wrapper needs no daemon hooks. |
| [`4.3--only-one-daemon-hook.invalid.yaml`](job_templates/4.3--only-one-daemon-hook.invalid.yaml) | invalid | Section 4.6 constraint 7 (RFC 0014): onWrapDaemonRun and onWrapDaemonHealthCheck are defined together or not at all. |
| [`4.3--requested-wrapper-missing-hooks.invalid.yaml`](job_templates/4.3--requested-wrapper-missing-hooks.invalid.yaml) | invalid | Section 4.3 WRAP_ACTIONS constraint 6 (RFC 0014) with ENV_PARAMS: an ON_REQUEST wrapping Job Environment that a Step requests is known to be entered by that Step's Sessions, which then enter a Step Environment with a daemon, so the wrapper must define the daemon hooks. |
| [`4.3--service-session-wrapper-before-daemon.invalid.yaml`](job_templates/4.3--service-session-wrapper-before-daemon.invalid.yaml) | invalid | Section 4.3 WRAP_ACTIONS constraint 6 and Section 4.6 item 11 (RFC 0014): the Step declines the daemon's Job Environment, but the Service's Sessions enter the wrapper and then the daemon's Environment, so the wrapper must define the daemon hooks. It defines RFC 0008's and RFC 0009's hooks, so that is the only error. |
| [`4.3--service-session-wrapper-with-all-hooks.yaml`](job_templates/4.3--service-session-wrapper-with-all-hooks.yaml) | valid | Section 4.3 WRAP_ACTIONS constraint 6 and Section 4.6 item 11 (RFC 0014): a Service's Sessions enter a wrapper that defines RFC 0008's, RFC 0009's and the daemon hooks, and then a daemon's Job Environment, which the Step declines. |
| [`4.3--step-wrapper-before-daemon-missing-hooks.invalid.yaml`](job_templates/4.3--step-wrapper-before-daemon-missing-hooks.invalid.yaml) | invalid | Section 4.3 WRAP_ACTIONS constraint 6 (RFC 0014): a wrapping Step Environment is entered before the Step Environment with a daemon that follows it, so it must define the daemon hooks. |
| [`4.3--wrapped-env-in-daemon-run.invalid.yaml`](job_templates/4.3--wrapped-env-in-daemon-run.invalid.yaml) | invalid | Section 4 scope item 7 (RFC 0014): WrappedEnv.* may be referenced only in onWrapEnvEnter, onWrapEnvExit, and the onWrapDaemon* hooks, not in a daemon's own onDaemonRun. |
| [`4.3--wrapper-missing-daemon-hooks.invalid.yaml`](job_templates/4.3--wrapper-missing-daemon-hooks.invalid.yaml) | invalid | Section 4.3 WRAP_ACTIONS constraint 6 (RFC 0014): every Session enters the wrapping Job Environment (the template does not list ENV_PARAMS) and then the Step Environment with a daemon, so the wrapper must define the daemon hooks. Both are in the Job Template, so the error is reported at template validation. |
| [`4.3--wrapper-own-daemon.yaml`](job_templates/4.3--wrapper-own-daemon.yaml) | valid | Section 4.3 WRAP_ACTIONS constraint 4 (RFC 0014): a wrapping Environment may run a daemon of its own, which is not wrapped, so it needs no daemon hooks. |
| [`4.3--wrapper-with-daemon-hooks.yaml`](job_templates/4.3--wrapper-with-daemon-hooks.yaml) | valid | Section 4.3 item 9 and WRAP_ACTIONS constraint 6 (RFC 0014): a wrapping Job Environment that every Session enters, and a Step Environment with a daemon entered after it. The wrapper defines onWrapDaemonRun and onWrapDaemonHealthCheck, which read WrappedEnv.Name and WrappedAction.*. |
| [`4.3--wrapper-without-daemon-hooks-daemon-entered-first.yaml`](job_templates/4.3--wrapper-without-daemon-hooks-daemon-entered-first.yaml) | valid | Section 4.3 WRAP_ACTIONS constraints 4 and 6 (RFC 0014): the daemon's Environment is entered before the wrapper, so its daemon is not wrapped, and the wrapper needs only RFC 0008's three hooks. |
| [`4.3--wrapper-without-daemon-hooks-no-daemon.yaml`](job_templates/4.3--wrapper-without-daemon-hooks-no-daemon.yaml) | valid | Section 4.3 WRAP_ACTIONS constraint 6 (RFC 0014): a Job Template that lists ENV_DAEMON but whose Sessions enter no daemon's Environment after the wrapper needs no daemon hooks. |
| [`4.6--command-health-check.yaml`](job_templates/4.6--command-health-check.yaml) | valid | Section 4.3 item 8, Section 4.6 constraint 4 (RFC 0014): a COMMAND health check with onDaemonHealthCheck, which may read Env.Port. |
| [`4.6--command-without-health-check-action.invalid.yaml`](job_templates/4.6--command-without-health-check-action.invalid.yaml) | invalid | Section 4.6 constraint 4 (RFC 0014): a COMMAND health check needs onDaemonHealthCheck. |
| [`4.6--daemon-fields-with-service-only.invalid.yaml`](job_templates/4.6--daemon-fields-with-service-only.invalid.yaml) | invalid | Section 4 items 12 and 13 (RFC 0014): ports and healthCheck on an Environment need ENV_DAEMON; listing SERVICE, whose health check object they use, does not enable them. |
| [`4.6--daemon-in-on-request-environment.yaml`](job_templates/4.6--daemon-in-on-request-environment.yaml) | valid | Section 4.6 (RFC 0014) with ENV_PARAMS: an ON_REQUEST Job Environment with a daemon runs only in the Sessions of the Steps that request it. |
| [`4.6--daemon-with-enter-and-exit.yaml`](job_templates/4.6--daemon-with-enter-and-exit.yaml) | valid | Section 4.6 items 1 and 6 (RFC 0014): a daemon with onEnter, which runs before it is launched, and onExit, which runs after it is stopped, and embedded files that all three actions read. |
| [`4.6--daemon-without-health-check.invalid.yaml`](job_templates/4.6--daemon-without-health-check.invalid.yaml) | invalid | Section 4 item 13, Section 4.6 constraint 2 (RFC 0014): an Environment that defines onDaemonRun must give a healthCheck; it has no default. |
| [`4.6--env-daemon-without-expr.invalid.yaml`](job_templates/4.6--env-daemon-without-expr.invalid.yaml) | invalid | Section 1.1 item 3, Section 4.6 constraint 1 (RFC 0014): a document that lists ENV_DAEMON must also list EXPR. |
| [`4.6--env-port-in-cancelation.invalid.yaml`](job_templates/4.6--env-port-in-cancelation.invalid.yaml) | invalid | Section 4 scope item 10 (RFC 0014): Env.Port is not in scope in an Action's cancelation, which with FEATURE_BUNDLE_1 is resolved when the Job is created. |
| [`4.6--env-port-in-enable-if.invalid.yaml`](job_templates/4.6--env-port-in-enable-if.invalid.yaml) | invalid | Section 4 scope item 10 (RFC 0014) with ENV_PARAMS: Env.Port is not in scope in an Environment's enableIf, which is evaluated when the Job is created. |
| [`4.6--env-port-in-enter-and-exit.yaml`](job_templates/4.6--env-port-in-enter-and-exit.yaml) | valid | Section 4 scope item 10 (RFC 0014): Env.Port is in scope in the args of the Environment's onEnter and onExit, which run before the daemon is launched and after it is stopped. |
| [`4.6--env-port-in-host-requirements.invalid.yaml`](job_templates/4.6--env-port-in-host-requirements.invalid.yaml) | invalid | Section 4 scope item 10 (RFC 0014) with ENV_PARAMS: Env.Port is not in scope in a Job Environment's hostRequirements, which are resolved when the Job is created. FEATURE_BUNDLE_1 is listed so that the amount may be a format string. |
| [`4.6--env-port-in-let-and-embedded-file.yaml`](job_templates/4.6--env-port-in-let-and-embedded-file.yaml) | valid | Section 4 scope item 10 (RFC 0014): Env.Port is in scope in the Environment's script let and embedded files. |
| [`4.6--env-port-in-other-environment.invalid.yaml`](job_templates/4.6--env-port-in-other-environment.invalid.yaml) | invalid | Section 4 scope item 10, Section 4.6 constraint 6 (RFC 0014): another Environment cannot read a daemon's Env.Port, even one entered after it. |
| [`4.6--env-port-in-step-script.invalid.yaml`](job_templates/4.6--env-port-in-step-script.invalid.yaml) | invalid | Section 4 scope item 10, Section 4.6 constraint 6 (RFC 0014): only the Environment that declares a port can read Env.Port; a Step's script cannot. |
| [`4.6--env-port-in-timeout.invalid.yaml`](job_templates/4.6--env-port-in-timeout.invalid.yaml) | invalid | Section 4 scope item 10 (RFC 0014): Env.Port is not in scope in an Action's timeout, which with FEATURE_BUNDLE_1 is resolved when the Job is created. |
| [`4.6--env-port-undeclared.invalid.yaml`](job_templates/4.6--env-port-undeclared.invalid.yaml) | invalid | Section 4.6 constraint 6 (RFC 0014): Env.Port.&lt;name> must name a port of the same Environment. |
| [`4.6--health-check-action-with-stdout-type.invalid.yaml`](job_templates/4.6--health-check-action-with-stdout-type.invalid.yaml) | invalid | Section 4.6 constraint 4 (RFC 0014): onDaemonHealthCheck is defined only when the health check type is COMMAND. |
| [`4.6--health-check-without-daemon.invalid.yaml`](job_templates/4.6--health-check-without-daemon.invalid.yaml) | invalid | Section 4 item 13, Section 4.6 constraint 2 (RFC 0014): healthCheck is permitted only on an Environment that defines onDaemonRun. |
| [`4.6--health-check-without-service-extension.yaml`](job_templates/4.6--health-check-without-service-extension.yaml) | valid | Section 4.6 (RFC 0014): ENV_DAEMON does not require SERVICE. A Job Template that lists only ENV_DAEMON and EXPR uses the full ServiceHealthCheck object, here a STDOUT heartbeat. |
| [`4.6--job-environment-daemon.yaml`](job_templates/4.6--job-environment-daemon.yaml) | valid | Section 4.6 (RFC 0014): a Job Environment may run a daemon. Without ENV_PARAMS every Session enters it, so every Session of the Job runs one. |
| [`4.6--on-daemon-run-without-extension.invalid.yaml`](job_templates/4.6--on-daemon-run-without-extension.invalid.yaml) | invalid | Section 4.3 item 7 (RFC 0014): onDaemonRun requires the ENV_DAEMON extension. Without it, it is an unknown field. The Environment also has an onEnter, so that it meets the base rule that it defines onEnter or onExit. |
| [`4.6--ports-without-daemon.invalid.yaml`](job_templates/4.6--ports-without-daemon.invalid.yaml) | invalid | Section 4 item 12, Section 4.6 constraint 2 (RFC 0014): ports are permitted only on an Environment that defines onDaemonRun. |
| [`4.6--restart-policy-without-daemon.invalid.yaml`](job_templates/4.6--restart-policy-without-daemon.invalid.yaml) | invalid | Section 4 item 14, Section 4.6 constraint 2 (RFC 0014): restartPolicy is permitted only on an Environment that defines onDaemonRun. |
| [`4.6--stdout-failure-threshold-without-interval.invalid.yaml`](job_templates/4.6--stdout-failure-threshold-without-interval.invalid.yaml) | invalid | Section 4 item 13 constraint 2 (RFC 0014), Section 9.4 item 6: a STDOUT check that gives failureThreshold must give healthIntervalSeconds. |
| [`4.6--stdout-readiness-interval.invalid.yaml`](job_templates/4.6--stdout-readiness-interval.invalid.yaml) | invalid | Section 4 item 13 constraint 2 (RFC 0014), Section 9.4 item 3: a STDOUT check may not give readinessIntervalSeconds. |
| [`4.6--step-environment-daemon-stdout.yaml`](job_templates/4.6--step-environment-daemon-stdout.yaml) | valid | Section 4.3 item 7 / Section 4.6 (RFC 0014): a Step Environment that runs a daemon, with a STDOUT health check, so it needs no port. An Environment that defines onDaemonRun meets the rule that it defines onEnter or onExit. |
| [`4.6--tcp-connect-named-ports.yaml`](job_templates/4.6--tcp-connect-named-ports.yaml) | valid | Section 4 item 13 constraint 2 (RFC 0014): a TCP_CONNECT check that names one of two TCP ports, beside a UDP port it does not probe. |
| [`4.6--tcp-connect-names-udp-port.invalid.yaml`](job_templates/4.6--tcp-connect-names-udp-port.invalid.yaml) | invalid | Section 4 item 13 constraint 2 (RFC 0014), Section 9.4 item 2: a TCP_CONNECT check may not name a UDP port. |
| [`4.6--tcp-connect-names-undeclared-port.invalid.yaml`](job_templates/4.6--tcp-connect-names-undeclared-port.invalid.yaml) | invalid | Section 4 item 13 constraint 2 (RFC 0014), Section 9.4 item 2: a TCP_CONNECT check names only ports of the Environment. |
| [`4.6--tcp-connect-without-ports.invalid.yaml`](job_templates/4.6--tcp-connect-without-ports.invalid.yaml) | invalid | Section 4 item 13 constraint 1, Section 4.6 constraint 4 (RFC 0014): a TCP_CONNECT check needs a TCP port; this daemon declares no ports. |
| [`4.6--tcp-connect-without-tcp-port.invalid.yaml`](job_templates/4.6--tcp-connect-without-tcp-port.invalid.yaml) | invalid | Section 4 item 13 constraint 1, Section 4.6 constraint 4 (RFC 0014): a TCP_CONNECT check needs a TCP port; this daemon's only port is UDP. |
| [`4.6--two-daemons-in-one-session.yaml`](job_templates/4.6--two-daemons-in-one-session.yaml) | valid | Section 4.6 item 9 (RFC 0014): a Job Environment and a Step Environment each run a daemon in the same Session. |
| [`4.6--wrapped-daemon-command-check.yaml`](job_templates/4.6--wrapped-daemon-command-check.yaml) | valid | Section 4.6.3 (RFC 0014): a wrapped daemon with a TCP port uses a COMMAND health check, whose probe runs through onWrapDaemonHealthCheck. |
| [`4.6--wrapped-daemon-tcp-connect.invalid.yaml`](job_templates/4.6--wrapped-daemon-tcp-connect.invalid.yaml) | invalid | Section 4.6.3 (RFC 0014): a TCP_CONNECT health check is an error on a daemon that a wrapper wraps, since the probe connects from the Worker Host. The wrapper defines the daemon hooks, so that is the only error. |
| [`4.6.1--duplicate-port-name.invalid.yaml`](job_templates/4.6.1--duplicate-port-name.invalid.yaml) | invalid | Section 4 item 12 constraint 3 (RFC 0014): no two ports may have the same name. |
| [`4.6.1--empty-ports.invalid.yaml`](job_templates/4.6.1--empty-ports.invalid.yaml) | invalid | Section 4 item 12 constraint 1 (RFC 0014): ports, if given, has at least one element. |
| [`4.6.1--more-than-ten-ports.invalid.yaml`](job_templates/4.6.1--more-than-ten-ports.invalid.yaml) | invalid | Section 4 item 12 constraint 2 (RFC 0014): at most 10 ports. |
| [`4.6.1--port-number.invalid.yaml`](job_templates/4.6.1--port-number.invalid.yaml) | invalid | Section 4.6.1 (RFC 0014): a daemon's port has no fixed number; `port` is an unknown property of EnvironmentDaemonPort. |
| [`4.6.1--port-tcp-connect-health-check.yaml`](job_templates/4.6.1--port-tcp-connect-health-check.yaml) | valid | Section 4 items 12 and 13, Section 4.6.1 (RFC 0014): a daemon with one TCP port and a TCP_CONNECT health check, which probes that port. The Environment reads Env.Port.main in its variables and in onDaemonRun's args, and hands the number to the Tasks through the variable. |
| [`4.6.1--ten-ports.yaml`](job_templates/4.6.1--ten-ports.yaml) | valid | Section 4 item 12 constraint 2 (RFC 0014): an Environment may declare 10 ports. |
| [`4.6.1--udp-port-with-stdout.yaml`](job_templates/4.6.1--udp-port-with-stdout.yaml) | valid | Section 4.6.1 (RFC 0014): a daemon whose only port is UDP gives a STDOUT (or COMMAND) health check, since TCP_CONNECT would have nothing to probe. |
| [`4.6.1--unknown-protocol.invalid.yaml`](job_templates/4.6.1--unknown-protocol.invalid.yaml) | invalid | Section 4.6.1 item 2 (RFC 0014): protocol is TCP or UDP. |
| [`4.6.2--completed-tasks.invalid.yaml`](job_templates/4.6.2--completed-tasks.invalid.yaml) | invalid | Section 4.6.2 (RFC 0014): a daemon's restart policy has no completedTasks; it is an unknown property of EnvironmentDaemonRestartPolicy. |
| [`4.6.2--env-port-in-health-check-number.invalid.yaml`](job_templates/4.6.2--env-port-in-health-check-number.invalid.yaml) | invalid | Section 4.6.2 (RFC 0014): a health check's numeric format string is resolved when the Job is created and may not read Env.Port. |
| [`4.6.2--env-port-in-max-restarts.invalid.yaml`](job_templates/4.6.2--env-port-in-max-restarts.invalid.yaml) | invalid | Section 4.6.2 item 1 (RFC 0014): a format string maxRestarts is resolved when the Job is created and may not read Env.Port. |
| [`4.6.2--negative-max-restarts.invalid.yaml`](job_templates/4.6.2--negative-max-restarts.invalid.yaml) | invalid | Section 4.6.2 item 1 (RFC 0014): maxRestarts must be 0 or greater. |
| [`4.6.2--restart-policy-fmtstring.yaml`](job_templates/4.6.2--restart-policy-fmtstring.yaml) | valid | Section 4.6.2 (RFC 0014): maxRestarts and a health check's numeric fields may be format strings resolved at Job creation from Job Parameters. |
| [`4.6.2--restart-policy-max-restarts.yaml`](job_templates/4.6.2--restart-policy-max-restarts.yaml) | valid | Section 4 item 14, Section 4.6.2 (RFC 0014): maxRestarts alone; a daemon's restart policy has no completedTasks. |
| [`4.6.2--restart-policy-step-let.yaml`](job_templates/4.6.2--restart-policy-step-let.yaml) | valid | Section 4.6.2 item 1 (RFC 0014): in a Step Environment, a format string maxRestarts may read the Step's let bindings, which are fixed when the Job is created, as the Step's stepEnvironments may. |
| [`4.6.3--tcp-connect-daemon-entered-before-wrapper.yaml`](job_templates/4.6.3--tcp-connect-daemon-entered-before-wrapper.yaml) | valid | Section 4.6.3 (RFC 0014): a daemon whose Environment is entered before the wrapper is not wrapped, so its TCP_CONNECT check is allowed, and the wrapper needs no daemon hooks. |

### `env_templates/`

| Fixture | Expect | What it checks |
|---|---|---|
| [`1.2--daemon-without-extension.invalid.yaml`](env_templates/1.2--daemon-without-extension.invalid.yaml) | invalid | Section 1.2 item 3 (RFC 0014): an Environment Template that defines a daemon must list ENV_DAEMON itself. It has an onEnter, so the Environment is valid apart from that. |
| [`1.2--environment-template-daemon.yaml`](env_templates/1.2--environment-template-daemon.yaml) | valid | Section 1.2 / Section 4.6 (RFC 0014): an Environment Template whose Environment runs a license proxy daemon for every Session of every Job it is attached to. It lists ENV_DAEMON and EXPR; the Job Templates need not. |
| [`1.2--wrapper-with-daemon-hooks.yaml`](env_templates/1.2--wrapper-with-daemon-hooks.yaml) | valid | Section 4.3 items 2 to 5 and 9 (RFC 0014): a wrapping Environment Template that defines all nine hooks, so it may be attached to any queue. |

## Job-run fixtures to add with the prototype

No job-run fixtures yet: they need an implementation that runs daemons. These are the ones to add under `jobs/`:

- the order of actions: `onEnter`, `onDaemonRun` launched, READY, later Environments and Tasks, then the daemon
  canceled after the later Environments' `onExit` and before its own `onExit`;
- no later Environment is entered and no Task runs before READY, for each of `STDOUT`, `TCP_CONNECT`, and `COMMAND`,
  and a readiness timeout is a failure;
- a daemon that exits while a Task runs is relaunched in place with the same `Env.Port` values, without `onEnter`,
  and the running Task completes;
- a daemon with `maxRestarts: 0` that exits fails the Session, cancels the running Task, and still runs its
  Environment's `onExit`;
- `openjd_fail` from `onDaemonRun` is a failure; `openjd_progress`, `openjd_status`, and `openjd_env` from it are
  ignored;
- after READY, a `STDOUT` heartbeat or a `COMMAND` probe that fails `failureThreshold` times makes the daemon
  UNHEALTHY and relaunches it;
- two daemons in one Session start in entry order and stop in reverse;
- `Env.Port` values reach a Task through `variables`, and a `TCP_CONNECT` probe of `127.0.0.1` succeeds;
- an exit of the daemon after the Session has begun to exit is not a failure, and a Session canceled while its daemon
  is not READY exits at once without waiting for it;
- a daemon that exits before it has been READY since the Session entered its Environment may be re-entered with new
  port numbers, using one restart, and its `variables` and embedded files then hold the new numbers;
- an earlier daemon that fails while a later one is not READY is relaunched, and the later one's probes go on;
- a later daemon that fails while an earlier one is not READY is relaunched only once the earlier one is READY, and
  the wait uses none of its restarts;
- a daemon canceled with `NOTIFY_THEN_TERMINATE` while a Task runs writes no `cancel_info.json`, and a wrapped
  daemon's `WrappedAction.Environment` holds none of a later Environment's variables;
- a daemon's Environment without `onEnter`, entered after a daemon that is not yet READY, is entered, and its daemon
  launched, only once the earlier daemon is READY;
- the daemon's process environment has the variables of earlier Environments and of its own `onEnter`, not of later
  ones;
- with `WRAP_ACTIONS`, an inner daemon runs as `onWrapDaemonRun` and the wrapper's own daemon is not wrapped;
- with `ENV_PARAMS`, an `ON_REQUEST` daemon runs only in the Sessions of the Steps that request it;
- a Session that exits only Environments entered after the daemon's keeps the daemon supervised;
- a FAILED daemon in a Service Session after `onRun` launched is an instance failure of the Service, and a relaunch, if
  restarts remain, begins a new Service Session;
- in a Service Session, a daemon that exits after the Service's scope has completed is not relaunched, and the exit is
  not a failure of the daemon or of the Service;
- in a Service Session, a daemon that becomes FAILED after the Service's current instance has failed, while a relaunch
  of `onRun` in the same Service Session is pending, uses no further restart of the Service, and the relaunch begins a
  new Service Session;
- in a Service Session whose Service's `onEnter` failed, a daemon that then becomes FAILED is not a second start
  failure and uses no further restart.

Job creation fixtures to add, with Environment Templates: a wrapper from a document without `ENV_DAEMON`, attached
before a daemon's Environment, is rejected; a format string `maxRestarts` that resolves below 0 is rejected, and so is a health check number, such as
`readinessTimeoutSeconds`, given as a format string that resolves to 0.
