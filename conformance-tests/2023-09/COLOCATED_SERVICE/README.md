# COLOCATED_SERVICE Conformance Tests

Conformance tests for the `COLOCATED_SERVICE` extension defined in [RFC 0014 — Service
Daemons](../../../rfcs/0014-service-daemons.md). The extension is unreleased: the runner skips this folder unless it is
named or `--include-unreleased` is given.

## What this extension does

`COLOCATED_SERVICE` adds `placement` to RFC 0009's `<Service>` (Template Schemas §9 item 11, §9.10). `ANY_HOST`, the
default, is RFC 0009's behavior. `WITH_CONSUMERS` gives the Service a *host instance* on each Worker Host that runs
Tasks in its scope, with its own Service Sessions, state, and count of restarts, and only that host's Tasks wait for it
(How Jobs Are Run, *Services placed with their consumers*). `COLOCATED_SERVICE` requires `SERVICE`, and so `EXPR` and
`ENV_PARAMS`.

```yaml
# <Service> (§9)
placement: ANY_HOST | WITH_CONSUMERS   # optional, default ANY_HOST, case-sensitive
```

## RFC rules these tests verify

- **Extension gating** (§1.1 item 3, §9 item 11): `placement` needs `COLOCATED_SERVICE`, which needs `SERVICE`.
- **Values** (§9.10): `ANY_HOST` and `WITH_CONSUMERS`, case-sensitive; any other value is rejected.
- **No fixed port numbers** (§9.10 constraint 3): a `WITH_CONSUMERS` Service gives no `port` number, literal or format
  string; an `ANY_HOST` Service still may.
- **Dependencies** (§9.10 constraints 1 and 2): an `ANY_HOST` Service may not depend on a `WITH_CONSUMERS` Service, by
  listing it or by entering a Job Environment that lists it. It is checked at template validation where the dependency
  is known then, and otherwise when the Job is created: where whether the Service's Sessions enter the Environment
  depends on a Job Parameter, and across documents, by entering an attached Environment Template's client Environment
  that lists that template's `WITH_CONSUMERS` Service or by listing an `externalServices` requirement that one
  satisfies. A `WITH_CONSUMERS` Service may depend on either.
- **Combined attribute requirements** (§9.10, checked when the Job is created): a Step's attribute requirements and
  those of every `WITH_CONSUMERS` Service whose scope includes it are checked together, and a conflict rejects the Job.
- **Scope** (§9.1): a `WITH_CONSUMERS` Service is scoped as any Service, including through a Job Environment that lists
  it, and an Environment Template may supply one, with an `ON_REQUEST` client Environment.

Every valid fixture also follows RFC 0009's rules, for example that a Service does not enter a client Environment that
lists it.

## Fixtures

### `job_templates/`

| Fixture | Expect | What it checks |
|---|---|---|
| [`9.10--any-host-depends-on-with-consumers.invalid.yaml`](job_templates/9.10--any-host-depends-on-with-consumers.invalid.yaml) | invalid | Section 9.10 constraint 1 (RFC 0014): an ANY_HOST Service may not list a WITH_CONSUMERS Service, since the host chosen for it need run no instance. The default placement is ANY_HOST. |
| [`9.10--any-host-enters-environment-listing-with-consumers.invalid.yaml`](job_templates/9.10--any-host-enters-environment-listing-with-consumers.invalid.yaml) | invalid | Section 9.10 constraint 1 (RFC 0014): an ANY_HOST Service whose Sessions enter a Job Environment that lists a WITH_CONSUMERS Service depends on it. Client is BY_DEFAULT with no enableIf, and Central does not decline it, so its Sessions are known to enter it at template validation. Local declines Client, since it cannot wait for itself. |
| [`9.10--any-host-explicit.yaml`](job_templates/9.10--any-host-explicit.yaml) | valid | Section 9.10 (RFC 0014): placement: ANY_HOST is the default, RFC 0009's behavior, and may be given explicitly. |
| [`9.10--any-host-fixed-port.yaml`](job_templates/9.10--any-host-fixed-port.yaml) | valid | Section 9.10 constraint 3 (RFC 0014): an ANY_HOST Service may still fix a port number, as under RFC 0009. |
| [`9.10--colocated-service-without-service.invalid.yaml`](job_templates/9.10--colocated-service-without-service.invalid.yaml) | invalid | Section 1.1 item 3, Section 9.10 (RFC 0014): a document that lists COLOCATED_SERVICE must also list SERVICE. |
| [`9.10--placement-lowercase.invalid.yaml`](job_templates/9.10--placement-lowercase.invalid.yaml) | invalid | Section 9.10 (RFC 0014): placement values are case-sensitive. |
| [`9.10--placement-without-extension.invalid.yaml`](job_templates/9.10--placement-without-extension.invalid.yaml) | invalid | Section 9 item 11 (RFC 0014): placement requires the COLOCATED_SERVICE extension. |
| [`9.10--step-lists-both-placements-with-daemon.yaml`](job_templates/9.10--step-lists-both-placements-with-daemon.yaml) | valid | Section 9.10 (RFC 0014), with Section 4.6: one Step lists an ANY_HOST and a WITH_CONSUMERS Service and runs an ENV_DAEMON daemon in a Step Environment, as in the RFC's driving simulator example. |
| [`9.10--unknown-placement.invalid.yaml`](job_templates/9.10--unknown-placement.invalid.yaml) | invalid | Section 9.10 (RFC 0014): an unrecognized placement is rejected. |
| [`9.10--with-consumers-depends-on-any-host.yaml`](job_templates/9.10--with-consumers-depends-on-any-host.yaml) | valid | Section 9.10 constraint 1 (RFC 0014): a WITH_CONSUMERS Service may depend on an ANY_HOST Service; it reads that Service's cross-host endpoint. |
| [`9.10--with-consumers-depends-on-with-consumers.yaml`](job_templates/9.10--with-consumers-depends-on-with-consumers.yaml) | valid | Section 9.10 constraint 1 (RFC 0014): a WITH_CONSUMERS Service may depend on another; its host instance on each host uses the other's host instance there. |
| [`9.10--with-consumers-fixed-port.invalid.yaml`](job_templates/9.10--with-consumers-fixed-port.invalid.yaml) | invalid | Section 9.10 constraint 3 (RFC 0014): a WITH_CONSUMERS Service's ports have no fixed number. |
| [`9.10--with-consumers-listed-by-job-environment.yaml`](job_templates/9.10--with-consumers-listed-by-job-environment.yaml) | valid | Section 9.10 (RFC 0014), Section 9.1 rule 3: a Job Environment that lists a WITH_CONSUMERS Service puts every Step whose Sessions enter it in the scope, and reads the host instance's endpoint on each host. Detector declines Client, since it cannot wait for itself. |
| [`9.10--with-consumers-minimal.yaml`](job_templates/9.10--with-consumers-minimal.yaml) | valid | Section 9 item 11, Section 9.10 (RFC 0014): a Service with placement: WITH_CONSUMERS, listed by one Step. Each host that runs the Step's Tasks runs a host instance. |
| [`9.10--with-consumers-own-environment.yaml`](job_templates/9.10--with-consumers-own-environment.yaml) | valid | Section 9.10 (RFC 0014): a WITH_CONSUMERS Service requests an ON_REQUEST Job Environment with values of its own, as a Docker Environment with its own image would be, and the Step requests it with different values. |
| [`9.10--with-consumers-port-format-string.invalid.yaml`](job_templates/9.10--with-consumers-port-format-string.invalid.yaml) | invalid | Section 9.10 constraint 3 (RFC 0014): a WITH_CONSUMERS Service provides no port number, as a literal or as a format string. |

### `env_templates/`

| Fixture | Expect | What it checks |
|---|---|---|
| [`1.2--external-with-consumers-service.yaml`](env_templates/1.2--external-with-consumers-service.yaml) | valid | Section 1.2 item 6 / Section 9.10 (RFC 0014): an Environment Template may supply a WITH_CONSUMERS Service with a client Environment. The client is ON_REQUEST, as How Jobs Are Run recommends, so a Job Template's ANY_HOST Services do not enter it, and the Service's own Sessions do not either. |
| [`9.10--any-host-depends-on-with-consumers.invalid.yaml`](env_templates/9.10--any-host-depends-on-with-consumers.invalid.yaml) | invalid | Section 9.10 constraints 1 and 2 (RFC 0014): within one Environment Template, an ANY_HOST Service that lists a WITH_CONSUMERS Service is rejected when the template is validated, since the dependency is known then. |

### `jobs/`

Run with `openjd run`. Each is checked when the Job is created.

| Fixture | Expect | What it checks |
|---|---|---|
| [`any-host-depends-on-with-consumers-known-at-job-creation.invalid.test.yaml`](jobs/any-host-depends-on-with-consumers-known-at-job-creation.invalid.test.yaml) | fails | Section 9.10 constraint 1 (RFC 0014): whether an `ANY_HOST` Service's Sessions enter a Job Environment that lists a `WITH_CONSUMERS` Service depends on a Job Parameter, so the dependency is checked when the Job is created, and with the parameter true the Job is rejected. |
| [`any-host-depends-on-with-consumers-of-another-document.invalid.test.yaml`](jobs/any-host-depends-on-with-consumers-of-another-document.invalid.test.yaml) | fails | Section 9.10 constraints 1 and 2 (RFC 0014): a Job Template's Service, `ANY_HOST` since its document does not list `COLOCATED_SERVICE`, requests an attached client Environment that lists the attachment's `WITH_CONSUMERS` Service, and the Job is rejected. |
| [`any-host-lists-required-with-consumers.invalid.test.yaml`](jobs/any-host-lists-required-with-consumers.invalid.test.yaml) | fails | Section 9.10 constraints 1 and 2 (RFC 0014): a Job Template's `ANY_HOST` Service lists an `externalServices` requirement that an attached `WITH_CONSUMERS` Service satisfies, and the Job is rejected. |
| [`with-consumers-attributes-conflict-through-job-environment.invalid.test.yaml`](jobs/with-consumers-attributes-conflict-through-job-environment.invalid.test.yaml) | fails | Section 9.10 (RFC 0014), Section 9.1 rule 3: a Step is in a `WITH_CONSUMERS` Service's scope because its Sessions enter a Job Environment that lists it, and the Step's combined host requirements, its Environment's included, conflict with the Service's attribute requirements, so the Job is rejected. |
| [`with-consumers-attributes-conflict-with-a-step.invalid.test.yaml`](jobs/with-consumers-attributes-conflict-with-a-step.invalid.test.yaml) | fails | Section 9.10 (RFC 0014): a Step's attribute requirements and those of the `WITH_CONSUMERS` Service it lists are checked together, and a conflict rejects the Job. |

## Job-run fixtures to add with the prototype

`openjd run` has one host, so it can show only part of the extension: a `WITH_CONSUMERS` Service there behaves as an
`ANY_HOST` one on loopback. The fixtures to add are:

- a `WITH_CONSUMERS` Service starts before the scope's first Task and stops after the last, as an `ANY_HOST` one does;
- its Service Session enters its own requested Environment with its own values while the Step's Sessions enter it with
  theirs;
- under `RERUN`, a failure returns the completed Tasks of the scope (on one host, all of them);
- `connectAddress` reaches the service process from a Task on the same host.

Rules that need several hosts, such as readiness per host, restarts per host, ending a `KEEP` host instance early, and
host loss, need a multi-host scheduler to test.
