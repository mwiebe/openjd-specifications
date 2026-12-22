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
  a `TCP_CONNECT` check needs a TCP port and names only TCP ports of the Environment, and its `ports`, if given, has 1
  to 10 entries and no name twice (§9.4 item 2's constraints); §9.4's `STDOUT` rules on `readinessIntervalSeconds`
  and `failureThreshold` hold.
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
| [`4.6--tcp-connect-empty-ports.invalid.yaml`](job_templates/4.6--tcp-connect-empty-ports.invalid.yaml) | invalid | Section 4 item 13 constraint 2 (RFC 0014), Section 9.4 item 2 constraint 1: a TCP_CONNECT check that gives ports names at least one. |
| [`4.6--tcp-connect-named-ports.yaml`](job_templates/4.6--tcp-connect-named-ports.yaml) | valid | Section 4 item 13 constraint 2 (RFC 0014): a TCP_CONNECT check that names one of two TCP ports, beside a UDP port it does not probe. |
| [`4.6--tcp-connect-names-udp-port.invalid.yaml`](job_templates/4.6--tcp-connect-names-udp-port.invalid.yaml) | invalid | Section 4 item 13 constraint 2 (RFC 0014), Section 9.4 item 2: a TCP_CONNECT check may not name a UDP port. |
| [`4.6--tcp-connect-names-undeclared-port.invalid.yaml`](job_templates/4.6--tcp-connect-names-undeclared-port.invalid.yaml) | invalid | Section 4 item 13 constraint 2 (RFC 0014), Section 9.4 item 2: a TCP_CONNECT check names only ports of the Environment. |
| [`4.6--tcp-connect-repeated-port.invalid.yaml`](job_templates/4.6--tcp-connect-repeated-port.invalid.yaml) | invalid | Section 4 item 13 constraint 2 (RFC 0014), Section 9.4 item 2 constraint 3: a TCP_CONNECT check names no port of the Environment twice. |
| [`4.6--tcp-connect-too-many-ports.invalid.yaml`](job_templates/4.6--tcp-connect-too-many-ports.invalid.yaml) | invalid | Section 4 item 13 constraint 2 (RFC 0014), Section 9.4 item 2 constraint 2: a TCP_CONNECT check names at most 10 ports, the limit on the Environment's ports; 11 entries, which must repeat one. |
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

### `jobs/`

Run with `openjd run`. No fixture checks §4.6 item 8's rule that every daemon and probe line is tagged with its
Environment and action, since item 8 gives the tag's form only as an example and the runner matches exact text. The
Service Session fixtures use a PATH parameter whose default, `.`, the openjd CLI resolves to
the template's directory, as a directory every Session of the Job can write.

No fixture checks how a runtime orders a daemon's exit against an event close to it (§4.6 items 2, 3, 5, 6, and 11: it
acts on events in the order in which it learns of them and, where it can ask the operating system, never takes the exit
as later than it was), since a fixture cannot make the runtime fall behind at a chosen moment. An implementation tests
that with its own runtime blocked across both events.

| Fixture | Expect | What it checks |
|---|---|---|
| [`daemon-action-order.test.yaml`](jobs/daemon-action-order.test.yaml) | runs | §4.6 items 1, 2, 6: onEnter, the daemon launched, READY, then the later Environment and the Task; on the way out the later Environment exits while the daemon runs, then the daemon is canceled, then its Environment's onExit runs. |
| [`daemon-stdout-readiness-gates-the-task.test.yaml`](jobs/daemon-stdout-readiness-gates-the-task.test.yaml) | runs | §4.6 item 2, `STDOUT`: no Task runs before the daemon prints `openjd_service_ready`. |
| [`daemon-command-readiness-gates-the-task.test.yaml`](jobs/daemon-command-readiness-gates-the-task.test.yaml) | runs | §4.6 item 2, `COMMAND`: no Task runs before a probe of `onDaemonHealthCheck` succeeds. |
| [`daemon-tcp-connect-port-reaches-the-task.test.yaml`](jobs/daemon-tcp-connect-port-reaches-the-task.test.yaml) | runs | §4.6 items 1 and 2, §4.6.1, §4 scope item 10: the port is allocated before the variables resolve, a `TCP_CONNECT` probe of `127.0.0.1` makes the daemon READY, and the number reaches the Task through `variables`. |
| [`daemon-readiness-timeout-fails-the-session.test.yaml`](jobs/daemon-readiness-timeout-fails-the-session.test.yaml) | runs | §4.6 items 3 and 5: a readiness timeout with no restarts left fails the Session before any Task; `onExit` runs. |
| [`daemon-relaunch-in-place-keeps-ports.test.yaml`](jobs/daemon-relaunch-in-place-keeps-ports.test.yaml) | runs | §4.6 items 3 and 4: a daemon that exits while a Task runs is relaunched in place, without `onEnter` and with the same port, and the Task completes. |
| [`daemon-no-restarts-left-cancels-the-task.test.yaml`](jobs/daemon-no-restarts-left-cancels-the-task.test.yaml) | runs | §4.6 item 5: with `maxRestarts: 0`, a daemon that exits while a Task runs cancels the Task, which fails, fails the Session, and its Environment's `onExit` still runs. |
| [`daemon-openjd-fail-is-a-failure.test.yaml`](jobs/daemon-openjd-fail-is-a-failure.test.yaml) | runs | §4.6 items 3, 5, 7: `openjd_fail` from `onDaemonRun` is a failure, even after `openjd_service_ready`. |
| [`daemon-ignores-env-progress-and-status-messages.test.yaml`](jobs/daemon-ignores-env-progress-and-status-messages.test.yaml) | runs | §4.6 item 7: `openjd_env`, `openjd_unset_env`, `openjd_progress` and `openjd_status` from `onDaemonRun` are ignored. |
| [`daemon-unhealthy-command-probe-relaunches.test.yaml`](jobs/daemon-unhealthy-command-probe-relaunches.test.yaml) | runs | §4.6 items 2 to 4, `COMMAND`: `failureThreshold` failed probes after READY make the daemon UNHEALTHY, and it is relaunched. |
| [`daemon-missed-stdout-heartbeat-relaunches.test.yaml`](jobs/daemon-missed-stdout-heartbeat-relaunches.test.yaml) | runs | §4.6 items 2 to 4, `STDOUT` with `healthIntervalSeconds`: missed heartbeats make the daemon UNHEALTHY, and it is relaunched. |
| [`daemon-two-daemons-start-in-order-and-stop-in-reverse.test.yaml`](jobs/daemon-two-daemons-start-in-order-and-stop-in-reverse.test.yaml) | runs | §4.6 items 2, 6, 9: the second daemon launches once the first is READY; they stop in reverse order. |
| [`daemon-exit-while-the-session-exits-is-not-a-failure.test.yaml`](jobs/daemon-exit-while-the-session-exits-is-not-a-failure.test.yaml) | runs | §4.6 items 3 and 6: a daemon that exits well after the runtime has acted on the Session's start of the exit of its Environment is no failure, and the next Step runs. |
| [`daemon-not-ready-is-canceled-at-once-when-the-session-fails.test.yaml`](jobs/daemon-not-ready-is-canceled-at-once-when-the-session-fails.test.yaml) | runs | §4.6 items 5 and 6: when the Session fails, a daemon that is not READY is canceled at once, without waiting for its readiness timeout. |
| [`daemon-exit-before-ready-re-enters-with-new-ports.test.yaml`](jobs/daemon-exit-before-ready-re-enters-with-new-ports.test.yaml) | runs | §4.6 item 4, §4.6.1: an Environment with ports whose daemon exits on its own, without `openjd_fail`, before it has been READY is re-entered: `onExit` and `onEnter` run again, and the variables and embedded files hold the new numbers. |
| [`daemon-without-ports-exit-before-ready-relaunches-in-place.test.yaml`](jobs/daemon-without-ports-exit-before-ready-relaunches-in-place.test.yaml) | runs | §4.6 item 4: a daemon without ports that exits before it has been READY is relaunched in place, and `onEnter` does not run again. |
| [`daemon-canceled-before-ready-relaunches-in-place.test.yaml`](jobs/daemon-canceled-before-ready-relaunches-in-place.test.yaml) | runs | §4.6 items 3 and 4: a daemon with ports that the runtime cancels for `openjd_fail` before it is READY is relaunched in place, with the same port and without `onEnter`. |
| [`daemon-openjd-fail-then-exit-before-ready-relaunches-in-place.test.yaml`](jobs/daemon-openjd-fail-then-exit-before-ready-relaunches-in-place.test.yaml) | runs | §4.6 items 3 and 4, item 4: a daemon with ports that prints `openjd_fail` and exits at once before it is READY is relaunched in place: 30,000 lines first, 60,000 bytes, leave the line most likely unread when the exit is learned of, and item 4 cases 1 to 3 make it the instance's own output, which counts as emitted, since all the instance wrote is within case 2's minimum of 65,536 bytes. |
| [`daemon-ready-then-exit-relaunches-in-place.test.yaml`](jobs/daemon-ready-then-exit-relaunches-in-place.test.yaml) | runs | §4.6 items 2 and 4, item 4: an `openjd_service_ready` that 30,000 lines first, 60,000 bytes, leave most likely unread when the daemon's exit is learned of is the instance's own output (item 4 cases 1 to 3), since all the instance wrote is within case 2's minimum of 65,536 bytes, and counts as the daemon's having been READY for the re-entry test, though it does not make the daemon READY, so the daemon is relaunched in place rather than re-entered. |
| [`daemon-readiness-timeout-with-ports-relaunches-in-place.test.yaml`](jobs/daemon-readiness-timeout-with-ports-relaunches-in-place.test.yaml) | runs | §4.6 items 3 and 4: a daemon with ports that the runtime cancels for its readiness timeout is relaunched in place, with the same port and without `onEnter`. |
| [`daemon-run-timeout-before-ready-with-ports-relaunches-in-place.test.yaml`](jobs/daemon-run-timeout-before-ready-with-ports-relaunches-in-place.test.yaml) | runs | §4.6 items 3 and 4: a daemon with ports that the runtime cancels at the expiry of `onDaemonRun`'s `timeout`, before it is READY, is relaunched in place, with the same port and without `onEnter`. |
| [`daemon-earlier-relaunch-while-later-not-ready.test.yaml`](jobs/daemon-earlier-relaunch-while-later-not-ready.test.yaml) | runs | §4.6 item 2: an earlier daemon that fails while a later one is not READY is relaunched, and the later one's probes go on. |
| [`daemon-later-relaunch-waits-for-earlier.test.yaml`](jobs/daemon-later-relaunch-waits-for-earlier.test.yaml) | runs | §4.6 item 2: a later daemon that fails while an earlier one is not READY is relaunched only once the earlier one is READY, using none of its restarts for the wait. |
| [`daemon-notify-cancel-writes-no-cancel-info.test.yaml`](jobs/daemon-notify-cancel-writes-no-cancel-info.test.yaml) | runs | §4.6 item 8 (POSIX): a daemon canceled with `NOTIFY_THEN_TERMINATE` while a Task runs sees no `cancel_info.json`. |
| [`daemon-environment-without-onenter-waits-for-earlier.test.yaml`](jobs/daemon-environment-without-onenter-waits-for-earlier.test.yaml) | runs | §4.6 items 1 and 2: an Environment with a daemon and no `onEnter`, entered after a daemon that is not READY, launches its daemon only once the earlier one is READY. |
| [`daemon-process-environment.test.yaml`](jobs/daemon-process-environment.test.yaml) | runs | §4.6 item 1: the daemon's process environment has the variables of earlier Environments and of its own `onEnter`, not of later ones. |
| [`daemon-process-group-holds-no-other-action.test.yaml`](jobs/daemon-process-group-holds-no-other-action.test.yaml) | runs | §4.6 item 4 case 5: the daemon's process group holds neither the Task, the Environment's `onEnter`, the daemon's `COMMAND` probe, nor any ancestor of the Task, the runtime among them. POSIX only. |
| [`daemon-wrapped-by-a-wrapping-environment.test.yaml`](jobs/daemon-wrapped-by-a-wrapping-environment.test.yaml) | runs | §4.6 item 10, §4.3.1: with `WRAP_ACTIONS` an inner daemon runs as `onWrapDaemonRun`, whose `WrappedAction.Environment` holds none of a later Environment's variables; the wrapper's own daemon is not wrapped. |
| [`daemon-on-request-environment-runs-only-where-requested.test.yaml`](jobs/daemon-on-request-environment-runs-only-where-requested.test.yaml) | runs | §4.6 with `ENV_PARAMS`: an `ON_REQUEST` daemon runs only in the Sessions of the Steps that request it. |
| [`daemon-stays-supervised-while-later-environments-change.test.yaml`](jobs/daemon-stays-supervised-while-later-environments-change.test.yaml) | runs | §4.6 item 6: a Session that exits only Environments entered after a daemon's keeps the daemon supervised, and relaunches it. |
| [`daemon-failed-in-a-service-session-is-an-instance-failure.test.yaml`](jobs/daemon-failed-in-a-service-session-is-an-instance-failure.test.yaml) | runs | §4.6 item 11: a FAILED daemon in a Service Session after `onRun` is launched is an instance failure, and the relaunch begins a new Service Session. |
| [`daemon-exit-after-the-service-scope-completes-is-not-a-failure.test.yaml`](jobs/daemon-exit-after-the-service-scope-completes-is-not-a-failure.test.yaml) | runs | §4.6 items 6 and 11: a daemon that exits after the Service's scope completed is not relaunched, and no failure. |
| [`daemon-failed-after-the-instance-failed-uses-no-restart.test.yaml`](jobs/daemon-failed-after-the-instance-failed-uses-no-restart.test.yaml) | runs | §4.6 item 11: a daemon that becomes FAILED after the Service's current instance failed, while its relaunch waits, uses no further restart, and the relaunch begins a new Service Session. |
| [`daemon-failed-after-a-start-failure-is-no-second-failure.test.yaml`](jobs/daemon-failed-after-a-start-failure-is-no-second-failure.test.yaml) | runs | §4.6 item 11: after the Service's `onEnter` failed, a daemon that then fails is not a second start failure. |
| [`daemon-redacted-env-value-is-redacted.test.yaml`](jobs/daemon-redacted-env-value-is-redacted.test.yaml) | runs | §4.6 item 7: an `openjd_redacted_env` value from `onDaemonRun` is redacted from the daemon's lines and the Task's, without `REDACTED_ENV_VARS` listed, and the Task does not see the variable. |
| [`daemon-run-timeout-is-a-failure.test.yaml`](jobs/daemon-run-timeout-is-a-failure.test.yaml) | runs | §4.6 items 3 and 4: the expiry of `onDaemonRun`'s `timeout` is a failure, and the daemon is relaunched while a Task runs. |
| [`daemon-wrapped-command-probe-runs-through-the-hook.test.yaml`](jobs/daemon-wrapped-command-probe-runs-through-the-hook.test.yaml) | runs | §4.6 item 10, §4.6.3: a wrapped daemon's `COMMAND` probe runs as `onWrapDaemonHealthCheck`, and the hook's exit status, not the wrapped probe's, is the probe result: the hook fails its first two invocations, and the Task runs only after the third. |
| [`daemon-gate-holds-back-the-service-onenter-and-onrun.test.yaml`](jobs/daemon-gate-holds-back-the-service-onenter-and-onrun.test.yaml) | runs | §4.6 items 2 and 11: in a Service Session, the Service's `onEnter`, and for a Service without `onEnter` the launch of its `onRun`, start only once the daemon of an Environment the Service Session entered is READY. |
| [`daemon-failed-before-the-service-runs-is-a-start-failure.test.yaml`](jobs/daemon-failed-before-the-service-runs-is-a-start-failure.test.yaml) | runs | §4.6 item 11: a daemon that becomes FAILED in a Service Session before the Service's `onRun` is launched there fails the Service Session: `onRun` never runs in it, and the Service's relaunch begins a new one, where it does. On one host this cannot tell a start failure from an instance failure; both use a restart. |
| [`daemon-wrapper-without-env-daemon-attached-before-a-daemon.invalid.test.yaml`](jobs/daemon-wrapper-without-env-daemon-attached-before-a-daemon.invalid.test.yaml) | fails | §4.6.3, §4.3 `WRAP_ACTIONS` constraint 6, at Job creation: an attached wrapper whose document does not list `ENV_DAEMON` is rejected when a Step's Sessions enter a daemon's Environment after it. |
| [`daemon-wrapped-tcp-connect-across-documents.invalid.test.yaml`](jobs/daemon-wrapped-tcp-connect-across-documents.invalid.test.yaml) | fails | §4.6.3, at Job creation: a `TCP_CONNECT` health check on a daemon that an attached Environment Template's wrapper wraps is rejected; the wrapper defines both daemon hooks, so that is the only error. |
| [`daemon-max-restarts-below-zero.invalid.test.yaml`](jobs/daemon-max-restarts-below-zero.invalid.test.yaml) | fails | §4.6.2, at Job creation: a format string `maxRestarts` that resolves to -1 is rejected. |
| [`daemon-readiness-timeout-zero.invalid.test.yaml`](jobs/daemon-readiness-timeout-zero.invalid.test.yaml) | fails | §4.6.2, §9.5.1, at Job creation: a `readinessTimeoutSeconds` format string that resolves to 0 is rejected. |
