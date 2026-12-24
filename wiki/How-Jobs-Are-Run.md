# How Jobs Are Run

Before reading this we recommend diving into [How Jobs Are Constructed](How-Jobs-Are-Constructed).

## Sessions

Open Job Description's Tasks are run within the context of a **Session**. A **Session** is an ephemeral runtime
environment on a Worker Host created to run a set of Tasks from the same Job, and is destroyed when the Worker Host is
done running Tasks for that Job. The **Session** provides a way for you to customize the environment that your Tasks
run within, such as defining a shared set of environment variables or starting a container to run Tasks. Allowing
multiple tasks to execute within the same **Session** **Environment** also allows for costly set up and tear down operations
to be used for multiple Tasks, resulting in more efficient job execution. This additionally allows for operations like
installing software or downloading files to the host.

A temporary **Working Directory** is created on the Worker Host for each **Session**, and deleted once all the Tasks
within that session have completed running, any **Environments** exited, and the **Session** terminated. The
**Working Directory** is available as scratch space for the Tasks running within the **Session**, which enables things
like sharing data between Tasks.

A Job and/or Step can define zero or more **Environments** that must be entered in a defined order at the start of
a **Session** prior to running any Tasks, and exited in the reverse order prior to terminating the **Session**. An
**Environment** defines **Actions**, command-lines with arguments, to run when it is entered or exited, and may also
define a set of environment variable values that become available in all subsequent **Actions** run in the **Session**
until the **Environment** is exited.

A render management system can also attach **Environments** to a Job from Environment Templates, such as a queue's Conda
**Environment**. A **Session** enters those first, in the order they are attached, and then the Job's own
**Environments**, so the Job's **Environments** can use what the attached ones set up.

Once the **Environments** have been created and entered for a **Session**, a series of Tasks are run within that
**Session** and the **Environments**. Tasks from any Step in a Job can run within the same **Session** provided that
the set of **Environments** that are required to run those Tasks are identical. With the ENV_PARAMS extension, Steps
can differ in which **Environments** their **Sessions** enter, and Steps that share a **Session** must also use the
same **Environment** parameter values (see [Environment Parameters](#environment-parameters)). If the parameter space
of a Step includes a task parameter with type `CHUNK[INT]` (part of the TASK_CHUNKING extension), then the **Session**
runs Chunks for that Step instead of individual Tasks. A Chunk is a set of Tasks with all of the Task parameter
values identical except for the chunked Task parameter. It takes values from an integer range expression
like "1-3" or 1-3,5,7" depending on whether the chunks are constrained to be contiguous or not.

With the ENV_DAEMON extension, an **Environment** can also run a daemon, a long-lived process that serves the
**Session**'s Tasks from after the **Environment** is entered until before it is exited (see [Daemons](#daemons)).

If exactly one Environment in the session stack defines the wrap hooks (`onWrapEnvEnter`, `onWrapTaskRun`,
`onWrapEnvExit`, part of the WRAP_ACTIONS extension introduced in [RFC
0008](https://github.com/OpenJobDescription/openjd-specifications/blob/mainline/rfcs/0008-environment-wrap-actions.md)),
the lifecycle actions of inner Environments and tasks are intercepted: an inner Environment's `onEnter` is replaced by
the wrapping Environment's `onWrapEnvEnter`, a task's `onRun` is replaced by the wrapping Environment's `onWrapTaskRun`,
and an inner Environment's `onExit` is replaced by the wrapping Environment's `onWrapEnvExit`. The wrapping
Environment's own `onEnter` and `onExit` are never wrapped; they always run normally. A wrap hook runs only in place of
an action the inner Environment defines: if an inner Environment defines no `onExit` (or defines no script at all),
there is nothing to replace and the corresponding wrap hook does not run for it. If more than one Environment in the
session stack defines any wrap hook, the session is invalid and the scheduler must reject it before entering any
Environment. If an Environment defines any wrap hook, it must define all three; when its document lists the SERVICE or
ENV_DAEMON extension, it must instead define the hook for every kind of action that may run inside it, for each kind of
**Session** that enters it (see [Section 4.3](2023-09-Template-Schemas#43-environmentactions)). Whatever its own
template lists, a wrapping Environment that the **Service Session** of a **Service** with a non-empty scope enters must
define the four `onWrapService*` hooks ([Section
1.2.2](2023-09-Template-Schemas#122-services-from-environment-templates) item 4), and one that a **Session** of a Step,
or of a **Service** with a non-empty scope, enters before an **Environment** that runs a daemon must define
`onWrapDaemonRun` and `onWrapDaemonHealthCheck` (ENV_DAEMON, see [Daemons](#daemons)).

A wrap hook is treated as the action it replaces. A failed `onWrapEnvEnter` is an inner `onEnter`
failure, a failed `onWrapTaskRun` is a task `onRun` failure, and a failed `onWrapEnvExit` is an inner
`onExit` failure; the **Session** handles each failure exactly as it would in the unwrapped case. Wrap
scripts must propagate the wrapped process's exit status as their own.

Wrap hooks extend the **Session**'s cleanup guarantee symmetrically: if `onWrapEnvEnter` starts for an
inner Environment, that inner Environment's `onWrapEnvExit` must run, and the wrapping Environment's own
`onExit` must run on top of that. Resources allocated by the wrapping Environment's `onEnter` (for
example, a container) must remain available until every `onWrapEnvExit` returns.

The wrap hook's own cancelation method governs how the wrap script is canceled. The wrapped action's
cancelation semantics are surfaced to the wrap script via the `WrappedAction.Cancelation.Mode` and
`WrappedAction.Cancelation.NotifyPeriodInSeconds` template variables, so the wrap script may honor the
inner action's cancelation semantics when it propagates the termination signal — for example, allowing
a graceful notification period equal to `WrappedAction.Cancelation.NotifyPeriodInSeconds` before
terminating when the wrapped action requested `NOTIFY_THEN_TERMINATE`. When the wrap script receives a
termination signal, it must cause the wrapped process to receive a termination signal within the
cancelation grace period; after the grace period the wrap script receives SIGKILL, which cannot be
trapped.

When the EXPR extension is used, format strings evaluated on the Worker Host support the full
[expression language](2026-02-Expression-Language) including arithmetic, conditionals, function calls,
path manipulation, and script embedding functions like `repr_sh()` for safe shell quoting.

All failures and cancellations in a **Session** are terminal for the **Session**, as the system generally does not know
what state a failure or cancellation leaves the **Session** in. Think of a Task failure which inadvertently terminates
the container that was set up in an **Environment** for the Tasks to run
within. A failed Task will result in a failed **Session**, which will subsequently exit all **Environments** that the
**Session** entered or attempted to enter, and then be terminated itself. With the SERVICE extension, a **Service
Session** has two exceptions to this rule (see [Services](#services)). With the ENV_DAEMON extension, a daemon gives any
**Session** the same two: a failed or canceled `onDaemonHealthCheck`, which is one probe result, and an `onDaemonRun`
that fails and is relaunched in place under its **Environment**'s `restartPolicy`, or whose **Environment** is exited
and entered again with new ports in its place (see [Daemons](#daemons); [Template Schemas
§4.6](2023-09-Template-Schemas#46-environment-daemons-extension-env_daemon) item 4 says when).

The following diagram provides an overview of the steps taken to run a Session.

![Actions Run in a Session](./images/2023-09_how_jobs_are_run.png)

## Environment Parameters

With the ENV_PARAMS extension, introduced in
[RFC 0010](https://github.com/OpenJobDescription/openjd-specifications/blob/mainline/rfcs/0010-environment-parameters.md),
each Step can configure the **Environments** that its Tasks run in. Think of a Job whose first Step decodes a video with
ffmpeg and whose next Step solves the camera motion with COLMAP. Both Steps can get their software from the same Conda
**Environment**, but each needs different packages from it.

An **Environment** declares the parameters a Step may set, and reads their values as `{{Env.Param.<name>}}`. A Step
asks for an **Environment** with an `environment:` entry in its `dependencies`, and gives values for the parameters it
wants to set:

```yaml
steps:
  - name: SolveSfM
    dependencies:
      - environment: Conda
        parameters:
          Packages: "colmap=3.11"
```

Any parameter the Step leaves out takes its default, which can come from a Job Parameter. The entry can name one of
the Job's own Job Environments, or an **Environment** that the render management system attaches from an Environment
Template. An entry with `required: false` lets the Job run where that **Environment** is not attached, so one Job can
work with a Conda **Environment**, a Docker **Environment**, or neither. It does not let the Job supply values to an
**Environment** that declares no parameters, as a Conda **Environment** written before ENV_PARAMS does: an enabled entry
that supplies parameters to it is an error, whatever `required` says, so the Job is rejected rather than run with
software the Step didn't ask for. The queue's operator then upgrades that **Environment** to declare the parameters
([Template Schemas §3.2](2023-09-Template-Schemas#32-stepdependency) constraint 5).

With this extension, a **Session** need not enter every **Environment** of the Job. An **Environment**'s `activation`
decides which **Sessions** enter it:

* `BY_DEFAULT`, the default for a Job's or an Environment Template's **Environment** in a template that lists
  ENV_PARAMS: every **Session**, except those of a Step that declines the **Environment** with an entry whose `enableIf`
  is false, and those of a Step for which the **Environment**'s own `enableIf` is false. A Conda **Environment** can use
  its `enableIf` to skip the Steps that have no packages to install.
* `ALWAYS`: every **Session**. Use it for an **Environment** that every **Session** must enter, such as one that sets up
  licensing or auditing. A Job in which some Step declines it, or its `enableIf` is false for some Step, is rejected.
* `ON_REQUEST`: only the **Sessions** of the Steps that ask for it, less any for which its `enableIf` is false. Other
  **Sessions** never enter it.

The **Environment** of an Environment Template that does not list ENV_PARAMS, such as one written before the extension,
attached to a Job whose template lists ENV_PARAMS, is entered by every **Session**, as an `ALWAYS` one is. A Step's
entry for it whose `enableIf` is false has no effect, so a Job cannot leave out an **Environment** that a render
management system attached for licensing or auditing before it adopted ENV_PARAMS. A Job whose template does not list
ENV_PARAMS has no `environment:` entries, and neither its Job Environments nor an attached **Environment** whose
template does not list ENV_PARAMS can have an `activation` or an `enableIf`, so every **Session** enters the Job
Environments and every attached **Environment** whose template does not list ENV_PARAMS, as before.

The **Environments** a **Session** does enter keep the order they have in the Job.

Several **Environments** can provide the same thing in different ways, such as Conda, Docker, Rez, and Singularity. Give
them the same `exclusiveGroup`, and each Step's **Sessions** enter only the first of them, in the Job's order, that is
enabled for that Step. Attached **Environments** come first, in the order they were attached. A Job Template then has
one `environment:` entry for each kind it can use, and the system that attaches the **Environments** decides which one
each Step gets. [Environment Name Conventions](Environment-Name-Conventions) lists the names that such **Environments**
and the Job Templates that use them should share.

A parameter without a default must be supplied by every Step that the **Environment** applies to: every Step for an
`ALWAYS` one, every Step that does not decline a `BY_DEFAULT` one, and every Step that requests an `ON_REQUEST` one.
This holds even for a Step for which the **Environment**'s own `enableIf` turns out to be false, so a missing value is a
mistake in the Step. Checking the Job Template reports it for the Job's own **Environments** wherever the `enableIf` of
each of the Step's `environment:` entries for it is known then, and for them in other cases as Template Schemas
[§7.6](2023-09-Template-Schemas#76-expression-fields) rule 6 says; creating the Job reports it in every case, attached
**Environments** included. The `enableIf` is then evaluated with the Step's actual values. If it reads a value that
cannot be worked out, such as `"many"` for an INT parameter, it is not evaluated, and the Job is rejected.

An **Environment**'s own `enableIf` and `hostRequirements` are checked when the Job is created even where no Step's
**Sessions** enter it, so a mistake such as `1 / 0` is reported then. For a Step whose **Sessions** enter an earlier
**Environment** of the same `exclusiveGroup`, its `enableIf` is checked with the Step's values, and so are its
`hostRequirements` unless that `enableIf` is false, and a value that cannot be worked out is not an error. An `enableIf`
that no Step evaluates, such as that of an `ON_REQUEST` **Environment** that no Step asks for, is checked once for the
Job without the **Environment**'s parameter values, and an error is reported only where every value would give it.
`hostRequirements` that no Step resolves are checked the same way.

All of these values and decisions are worked out once, when the Job is created, from the Job Parameters and the
templates. So before anything runs, the render management system knows which **Environments** each Step's
**Sessions** enter and with which values. [Template Schemas §3.2](2023-09-Template-Schemas#32-stepdependency) and
[§4](2023-09-Template-Schemas#4-environment) give the exact rules, including when a submission is rejected.

When a **Session** enters an **Environment**, it keeps the same parameter values until it exits that **Environment**.
The **Environment**'s `onEnter`, its `onExit`, and what it provides to every Task run while it is entered, such as its
`variables` and wrap hooks, all use the same values. A Task's own script still cannot read them. This
adds a condition to sharing a **Session** between Steps. A **Session** can run Tasks of a Step only when the
**Environments** it has entered, and not yet exited, are exactly the ones that Step's **Sessions** enter, and the Step's
values for each of them are equal to the values the **Session** entered it with
([Template Schemas §3.2.2](2023-09-Template-Schemas#322-effective-environment-parameter-values) states this rule and
defines equality). Two values are equal when they have the same type and the same text, the text
`{{Env.RawParam.<name>}}` gives each value before path mapping. So an INT parameter given as `1` by one Step and as
`"1"` by another has equal values, while a FLOAT given as `"3.10"` by one Step and as `"3.1"` by another does not,
because a FLOAT keeps the text it was written with.

The render management system does not need to know in advance which Steps a **Session** will serve. It can add a
Step's Tasks to a **Session** that is already running whenever these conditions hold. To move on to a Step that needs
different **Environments** or values, a **Session** can exit **Environments**, in the reverse of the order it entered
them, and enter others, or enter the same **Environment** again with the other Step's values. The render management
system can also use another **Session** instead.

Because the values are known when the Job is created, a render management system can group a Job's **Sessions** by
them, and can prefer a Worker Host that recently entered an **Environment** with the same values, such as one that has
a matching Conda environment or container image cached. In the video pipeline above, each Step's **Sessions** then
install or pull only the software that Step needs.

Path mapping rules are applied on the Worker Host to PATH and LIST[PATH] parameter values, as they are to PATH Job
Parameters. A Step's own script cannot read `Env.Param.*`. A Step that needs a value in both places can bind it with
`let` and use the binding in its `environment:` entry and its script.

## Daemons

With the ENV_DAEMON extension, introduced in [RFC
0014](https://github.com/OpenJobDescription/openjd-specifications/blob/mainline/rfcs/0014-service-daemons.md), an
**Environment** can run a **daemon**: a long-lived process that serves the Tasks of each **Session** that enters the
**Environment**, such as a local asset cache, a license proxy, or a model that is loaded once and queried by every Task.
The daemon is the **Environment**'s `onDaemonRun` **Action**. It runs on the Worker Host of the Tasks, in their
**Session**, with the software of the **Environments** entered before it, so it can share files with the Tasks in the
**Session**'s **Working Directory** and talk to them over a Unix domain socket there or over a loopback port. Each
**Session** that enters the **Environment** runs its own daemon, so a host that runs several **Sessions** at once runs
one for each; a daemon that the **Sessions** of a Job on one host should share is a **Service** placed with its
consumers (see [Services placed with their consumers](#services-placed-with-their-consumers)).

```yaml
stepEnvironments:
  - name: AssetCache
    variables:
      ASSET_CACHE_SOCKET: "{{ Session.WorkingDirectory }}/asset-cache.sock"
    healthCheck:
      type: STDOUT  # The cache prints "openjd_service_ready: ..." once it serves.
    script:
      actions:
        onDaemonRun:
          command: asset-cache
          args: ["serve", "--socket", "{{ Session.WorkingDirectory }}/asset-cache.sock"]
```

A **Session** enters an **Environment** with a daemon as it enters any other: in the Job's order, and, with the
ENV_PARAMS extension, when the **Environment**'s `activation` and `enableIf` and the Step's `environment:` entries say
it does (see [Environment Parameters](#environment-parameters)). As a Step **Environment**, as above, a daemon runs in
every **Session** of its Step, unless its `enableIf` is false for the Step. The **Session** runs the **Environment**'s
`onEnter`, launches `onDaemonRun`, and probes it with the **Environment**'s `healthCheck`. Nothing that could race the
daemon starts until a probe succeeds and the daemon is **READY**: not the entry of a later **Environment**, from
allocating its ports and setting its `variables` on, nor a launch or relaunch of its daemon, and not a Task. The daemon
keeps running, and is probed for its health, while the **Session** runs its Tasks. When the **Session** exits the
**Environment**, it first exits every **Environment** entered after it, then cancels `onDaemonRun` with its
`cancelation` method, and then runs the **Environment**'s `onExit`, which can clean up or collect the daemon's logs. For
a **Session** with a Job Environment `E`, a Step **Environment** `D` with a daemon, and Tasks `T1` and `T2`:

```
E.onEnter
  D.onEnter
  D.onDaemonRun (starts)
  D health probe -> READY
    T1.onRun                  (D.onDaemonRun runs alongside, and is probed)
    T2.onRun
  D.onDaemonRun (canceled)
  D.onExit
E.onExit
```

The health check, and the states **READY**, **UNREADY**, **UNHEALTHY**, and **FAILED**, are the ones that the SERVICE
extension defines for a **Service** (see [Service lifecycle](#service-lifecycle)), and a template uses them without
listing SERVICE ([Template Schemas §4.6](2023-09-Template-Schemas#46-environment-daemons-extension-env_daemon)): a
`TCP_CONNECT` probe of the daemon's ports, a `COMMAND` probe that runs the **Environment**'s `onDaemonHealthCheck`, or
a `STDOUT` probe that waits for the daemon to print `openjd_service_ready`. Every daemon gives a health check;
one that declares no TCP port gives a `COMMAND` or `STDOUT` check, since there is nothing to connect to. A daemon that
has neither a port nor anything to print, such as a log shipper, gives a `COMMAND` check whose `onDaemonHealthCheck`
checks that it is doing its work, for example that its output file has grown.

A daemon that speaks only TCP or UDP declares named `ports`. The runtime chooses a free number on the Worker Host's
loopback interface `127.0.0.1` for each when the **Session** enters the **Environment**, before its `variables` are
set, and the **Environment** reads it as
`{{ Env.Port.<name> }}`. Only the **Environment** that declares a port can read it. As with everything else an
**Environment** provides, it passes the number to the **Environments** entered after it and to the Tasks through its
`variables`:

```yaml
stepEnvironments:
  - name: LicenseProxy
    ports:
      - name: main
    variables:
      # Tasks read this variable; the number is chosen when the Session enters the Environment.
      FOO_LICENSE_SERVER: "127.0.0.1:{{ Env.Port.main }}"
    healthCheck:
      type: STDOUT  # The proxy prints "openjd_service_ready: ..." once it has reached the server.
    script:
      actions:
        onDaemonRun:
          command: license-proxy
          args: ["--listen", "127.0.0.1:{{ Env.Port.main }}", "--upstream", "{{ Param.LicenseServer }}"]
```

The `healthCheck` is required. A `TCP_CONNECT` probe of `main` would also work, but only where no wrapping
**Environment**, such as a Docker **Environment**, wraps the daemon: a Step **Environment** is entered after every
attached **Environment**, so on a queue whose Docker **Environment** wraps the Step's **Sessions**, a `TCP_CONNECT`
check is rejected, and `STDOUT` or `COMMAND` works on any queue. A port keeps its number for as long as the **Session**
is inside the **Environment**, so a daemon that is relaunched binds the same number. The one exception is a daemon with
ports that exits on its own before it has been **READY** since the **Session** entered the **Environment**, perhaps
because another process took its port. The **Session** may then exit the **Environment** and enter it again with new
numbers, running its `onExit` and `onEnter` again, which counts as one restart; [Template Schemas
§4.6](2023-09-Template-Schemas#46-environment-daemons-extension-env_daemon) item 4 says when. A daemon that cannot bind
its port should exit with a non-zero status without printing `openjd_fail`: a daemon that prints it is relaunched in
place on the same number.

The daemon has exited when the process the **Session** launched for `onDaemonRun` exits, even if processes it started go
on running, so `onDaemonRun` must keep the daemon in the foreground. Many daemons put themselves in the background by
default, and the **Session** then sees them exit at once: run such a daemon with its foreground option, for example
`nginx -g 'daemon off;'`, and in a shell command `exec` the foreground command, so that no shell stands between it and
the **Session**. The **Session** launches each `onDaemonRun` in a process group of its own, and what it does with that
group and with the daemon's output when `onDaemonRun` exits is in [Template Schemas
§4.6](2023-09-Template-Schemas#46-environment-daemons-extension-env_daemon) item 4. A process that the daemon starts
with `setsid` leaves the group and may survive the daemon's exit, and so may what a wrapper started in a container of
its own unless the wrapper ends it. What another process prints, and what anything prints once the daemon has exited,
may not count as the daemon's output, so the daemon's own process should print its ready line and any `openjd_fail` on
stdout, each ending with a newline, before it exits, and not just after more than 64 KiB of other output. On a
`NOTIFY_THEN_TERMINATE` cancelation, the process the **Session** launched for `onDaemonRun` should wait for its children
to stop before it exits, since any still in its group are killed when it exits.

A template that starts a server in an **Environment**'s `onEnter` with `nohup`, `&`, or `setsid`, and stops it in
`onExit`, moves it to a daemon with three changes (see [RFC 0014's form
A](https://github.com/OpenJobDescription/openjd-specifications/blob/mainline/rfcs/0014-service-daemons.md#form-a-an-environments-daemon)).
First, `onDaemonRun` runs the server in the foreground: drop the `nohup`, the trailing `&`, the `setsid`, and the
server's own option to put itself in the background, and in a shell command `exec` the server, as above. On Windows, run
the server's program directly rather than through `start` or `Start-Process`, which without `/wait` or `-Wait` return at
once. In `onEnter`, the detach let the **Session** go on to its Tasks. With `onDaemonRun`, the **Session** itself holds
back what could race the daemon until it is **READY**, as above, and it takes the exit of the process it launched as the
daemon's exit, so a server that detaches looks like a daemon that exited at once, which is a failure. Second, keep the
processes the server starts in its process group, by starting them without `setsid` or any other means that gives them a
process group or session of their own (on Windows, keep them in the grouping the **Session** launched the daemon in,
such as a Job Object: a child process is created inside it unless it breaks away or another service creates it). A
process that has left the group is not reached when the **Session** ends the group after the daemon exits: it can
outlive the daemon, and may still hold the port or the files that a relaunch of the daemon needs. Third, drop what the
old pattern did by hand: give the **Environment** the `healthCheck` that every daemon needs, in place of any loop in
`onEnter` that waited for the server, and drop the recorded process ID and the `kill` in `onExit`, since the **Session**
stops the daemon before it runs `onExit`.

When a daemon fails, the **Session** relaunches it in place, as many times as the **Environment**'s `restartPolicy`
allows. A daemon fails when `onDaemonRun` exits before the **Session** begins to exit its **Environment**, prints
`openjd_fail`, is not **READY** within `readinessTimeoutSeconds`, runs past its `timeout`, or fails its health check
`failureThreshold` times in a row after **READY**. The relaunch keeps the ports and the environment variables, and does
not run `onEnter` again. A Task that is running when the daemon fails keeps running; if it needed the daemon it fails on
its own, and is retried like any failed Task, and its failure ends the **Session**, and the daemon with it, as any Task
failure does. So the relaunch helps the Tasks that do not touch the daemon during the outage, and the ones that start
after it. No further Task starts until the relaunched daemon is **READY**. When no restarts remain, the **Environment**
has failed: the running Task, if any, is canceled and fails, and the **Session** fails as it does when an `onEnter`
fails, exiting every **Environment** it entered, so the **Environment**'s `onExit` still runs. The render management
system then handles the **Session**'s Tasks as for any failed **Session**. A Task that completed keeps its result: a
daemon serves only the Tasks of its own **Session**, and its relaunch changes nothing that a completed Task produced.
Each time a **Session** enters the **Environment**, other than by the re-entry described above, it starts with all of
its restarts and with newly chosen ports.

A **Session** never waits for a daemon to become **READY** in order to exit. Once it begins to exit the daemon's
**Environment**, for whatever reason, such as ending, failing, being canceled, moving to Tasks that need other
**Environments** in its place, or, with the SERVICE extension, a **Service**'s scope completing, when the daemon's
**Environment** lists that **Service**, is a Step **Environment** of a Step that lists it, or was entered after such an
**Environment**, a daemon that is not **READY** is canceled at once, a pending relaunch is dropped, the daemon is no
longer probed, and nothing it does that the runtime learns of from then on, exiting, printing `openjd_fail`, timing out,
or failing a probe, is a failure. The `onExit` of an **Environment** entered after the daemon's may then run without the
daemon, and should tolerate that. A **Session** that exits only **Environments** entered after the daemon's, to enter
others in their place, keeps the daemon running and supervised, and enters the others only once it is **READY**. In a
**Service Session**, the **Service**'s own `onEnter` and `onRun` also wait for the daemon to be **READY**, but a
relaunch of the daemon does not stop the **Service**'s health check, so the **Service** stays **READY** as long as its
own probes pass. A **Service Session** begins to exit its daemons' **Environments** as soon as the **Service**'s scope
completes, the scheduler decides to end the **Service Session** (see [Service failure and
restart](#service-failure-and-restart)), or it begins the steps of lifecycle constraint 7, whichever is first, so from
then on nothing a daemon there does that the runtime learns of is a failure, of the daemon or of the **Service**.

A runtime learns of a daemon's exit, and of each other event above, a little after it happens, later on a loaded
**Worker Host**, and acts on the events in the order in which it learns of them. Where it can ask the operating system
whether the daemon's process has exited, it asks whenever it acts on an event of the daemon, the start of the exit
included, decides whether the daemon holds back an action, or takes the end of a Task, Chunk, or `onEnter`, so it never
takes the exit as later than it was. So a daemon with no restarts left that exits just as a Task ends may still fail
that Task, and one that exits just as the **Session** begins to exit its **Environment** may still be a failure.
[Template Schemas §4.6](2023-09-Template-Schemas#46-environment-daemons-extension-env_daemon) items 2, 3, 5, 6, and 11
give the rule.

An **Environment** has at most one daemon. A **Session** that enters several **Environments** with daemons runs each,
makes each **READY** before it enters the next **Environment**, and stops them in the reverse order. A daemon's
environment variables are those of the **Environments** entered before it and of its own **Environment**, including
those its `onEnter` sets with `openjd_env`. The daemon's output is interleaved with the Tasks' in the **Session**'s log;
where the log is one plain-text stream, each line of the daemon and its probe is tagged with its **Environment** and
**Action**.

Under the WRAP_ACTIONS extension, a wrapping **Environment** wraps the daemon of an **Environment** entered after it
with its `onWrapDaemonRun` and `onWrapDaemonHealthCheck` hooks, so the daemon runs in the same container as the Tasks. A
wrapper that is entered by a **Session** that runs such a daemon must define both hooks, or the Job is rejected,
whatever the wrapper's own template declares. A wrapper without them still works for every Job whose daemons, if any,
are entered before it. A wrapped daemon must use a `STDOUT` or `COMMAND` health check, since a `TCP_CONNECT` probe
connects from the Worker Host and does not reach a daemon inside a container. A daemon entered before a container
wrapper runs on the host, where a Task inside a container without host networking cannot reach its loopback port, so a
daemon meant for such Tasks is entered after the wrapper. With the SERVICE extension, a **Service Session** that enters
an **Environment** with a daemon runs it too, and a daemon that fails for good while the scope has work and no end of
the **Service Session** has been decided is a failure of the **Service** (a start failure before `onRun` is launched in
that **Service Session**, an instance failure after) and ends the **Service Session**. After a start failure of that
**Service Session**, or once the current instance has failed in it, it is no further failure of the **Service**, but the
**Service Session** still ends and a relaunch begins a new one (see [Service failure and
restart](#service-failure-and-restart)).

[Template Schemas §4.6](2023-09-Template-Schemas#46-environment-daemons-extension-env_daemon) gives the exact rules.

## Services

When the SERVICE extension is in use (introduced in [RFC
0009](https://github.com/OpenJobDescription/openjd-specifications/blob/mainline/rfcs/0009-service.md)), a Job can
additionally declare **Services**. A **Service** is a long-lived process that the scheduler starts *before* scheduling
any Task in its scope, keeps **READY** for the lifetime of its scope apart from suspension (see [Service
lifecycle](#service-lifecycle)), and stops once the scope no longer needs it. The
**scope** of a **Service** is the set of Steps whose Tasks depend on it, declared in the template's `dependencies` lists
(see [Section 9.1](2023-09-Template-Schemas#91-service-scope)). A **Service** publishes one or more named ports; the
scheduler allocates a concrete address and port on the **Service**'s host and makes them available to every entity that
lists it in its `dependencies` through the `Service.*` format-string scope, so that a Task on any Worker Host knows
where to connect.

Unlike an **Environment**, a **Service** is not tied to the host that runs Tasks, unless COLOCATED_SERVICE's `placement:
WITH_CONSUMERS` ties it there. It runs in a **Session** of its own, the **Service Session**, on a **Service host**
chosen by the scheduler subject to the **Service**'s host requirements, combined with those of the **Environments** it
enters (see [Template Schemas §9](2023-09-Template-Schemas#9-service-extension-service) item 5), and it is started
before any Task that uses it runs. A **Service Session** enters the Job's **Environments** around the **Service**'s own
actions, chosen exactly as a **Session** for a Step's Tasks chooses them (see [Environment
Parameters](#environment-parameters)) and in the same order, so a **Service** is provisioned by the same Conda, Rez, or
container **Environments** as the Tasks. It chooses among the **Environments** of its own document and of the
Environment Templates attached before it: a Job Template's **Service** among all of the Job's **Environments**, while a
**Service** from an Environment Template enters none of the Job Template's or a later attachment's. A **Service**
belongs to no Step and enters no Step's **Environments**. Later **Environments** take precedence over earlier ones for
environment variables, the **Service**'s own `variables` over all of them, and variables the **Service**'s `onEnter`
sets with `openjd_env` over its `variables`. An **Environment** that configures clients of a **Service** lists `service:
<name>` in its `dependencies`, which is what lets it reference `Service.*`. Every **Session** that enters it, whether
for Tasks or for another **Service**, therefore waits for the listed **Service** to be **READY**, and a **Service**
whose **Sessions** enter it starts after the listed one. The listed **Service**'s own **Session** must not enter it,
since that **Service** cannot wait for itself: a template in which it would is rejected as a dependency cycle. The
template author keeps it out, for example by making the client **Environment** opt-in for the Steps that need it, or by
having the **Service** decline it. Under the WRAP_ACTIONS extension, a wrapping **Environment** that a **Service
Session** enters wraps the **Service**'s `onEnter`, `onRun`, `onHealthCheck`, and `onExit` with its
`onWrapServiceEnter`, `onWrapServiceRun`, `onWrapServiceHealthCheck`, and `onWrapServiceExit` hooks, exactly as
`onWrapTaskRun` wraps a Task's `onRun`, and wraps the inner **Environments** of the **Service Session** with
`onWrapEnvEnter` and `onWrapEnvExit` as in any **Session**. Placement is up to the scheduler: a distributed render
manager might dedicate a host to a **Service**, while a single-host runner starts it alongside the Tasks on loopback.
Wherever the scheduler places it, and except with `placement: WITH_CONSUMERS` (see [Services placed with their
consumers](#services-placed-with-their-consumers)), `connectAddress` and `port`, over the port's `protocol`, must reach
the service process from every host in the scope, and from the host of every **Service** that lists it in its
`dependencies` or whose **Sessions** enter an **Environment** that lists it. A **Service Session** is a **Session** in
every other respect too: it has its own working directory, and it receives [Path Mapping Rules](#path-mapping) for the
**Service host** the same way a **Session** running Tasks does, so `PATH` Job Parameters in a **Service**'s actions are
mapped for the host the **Service** runs on. Two failures that would end any other **Session** do not end a **Service
Session** (see [Sessions](#sessions)): a failed or canceled `onHealthCheck`, which is one probe result, and an `onRun`
that exits or is canceled and is then relaunched in the same **Service Session** ([Service failure and
restart](#service-failure-and-restart) step 3). A failed `onEnter`, of the **Service** or of an **Environment** it
enters, ends it as a start failure. With ENV_DAEMON, a daemon that fails for good while the scope has work and no end of
the **Service Session** has been decided ends it too: as a start failure before `onRun` is launched in that **Service
Session**, and as an instance failure after, except that after a start failure of that **Service Session**, or after the
current instance has failed in it, it is no further failure, and a relaunch decided for that instance begins a new
**Service Session** ([Service failure and restart](#service-failure-and-restart)). An **Environment** that a **Service
Session** enters runs its `onEnter` once per **Service Session**, on the **Service host**, in addition to once per
**Session** that runs Tasks.

### Service lifecycle

One launch of a **Service**'s `onRun` action is an **instance**; a **Service** has one instance at a time, and a
relaunch creates a new one. The **current instance** is the one most recently launched. After it fails it stays the
current instance, a failed one, until a relaunch launches `onRun` again, so a **Service** whose relaunch is still
entering **Environments** or running `onEnter` has a failed current instance. A **Service** is always in exactly one of
four states: **UNREADY** (it is none of the other three: no instance has been launched, the current one has not yet
passed a health-check probe, the previous one failed and a relaunch is pending or in progress, or the current one has
exited, lost its host, emitted `openjd_fail`, or reached its `timeout` without that being a failure), **READY** (the
current instance has passed a health-check probe and since then has not failed `failureThreshold` consecutive probes,
exited, lost its host, emitted `openjd_fail`, or reached its `timeout`, and, with ENV_DAEMON, no daemon of its **Service
Session** has failed for good), **UNHEALTHY** (the current instance has failed `failureThreshold` consecutive
health-check probes and is being stopped; a transient state in which, for every other purpose including Task scheduling,
the **Service** is not **READY**), or **FAILED** (the **Service** will not be relaunched and its scope has failed). A
**Service** is **UNREADY** from Job creation. Starting a **Service** means opening a **Service Session** on a host that
satisfies the **Service**'s combined host requirements and, within it, entering the **Environments** its **Sessions**
enter, running `onEnter` if defined, launching `onRun`, and probing it with its health check. When a probe succeeds, the
**Service** is **READY**, and the health check keeps probing it while `onRun` runs, until the scope completes or an end
of its current **Service Session** is decided (see [Service failure and restart](#service-failure-and-restart)):
`failureThreshold` consecutive failed probes after **READY** make the instance **UNHEALTHY**, which is an instance
failure (see [Service failure and restart](#service-failure-and-restart)).

A scheduler must satisfy the following constraints; how it satisfies them is its own concern.

1. All of a **Service**'s ports are allocated, and its `bindAddress` and `connectAddress` values determined, before any
   **Action** of its **Service Session** runs.
2. No **Action** of a **Service Session** (including the `onEnter` of an **Environment** it enters) begins until every
   *dependsOn*, *step*, and *service* entry in the **Service**'s `dependencies` is satisfied (every listed Step has
   completed and every listed **Service** is **READY**) and every **Service** that an **Environment** the **Service
   Session** enters lists is **READY**. **Services** neither of which depends on the other, directly or transitively,
   may start concurrently. A **Service** that lists a Step that has failed, or a Step that can never run because a Step
   it depends on has failed (constraint 6), is never started, and the Steps of its scope then have no Task that could
   still run (constraint 6).
3. No Task of a Step is scheduled until every **Service** whose scope includes that Step is **READY**, and no
   **Session** enters an **Environment** that lists a **Service**, or a Step **Environment** of a Step that lists one,
   until that **Service** is **READY**. Once they are, Tasks are scheduled exactly as described above, with no change to
   how **Sessions** are formed, except that a **Session** that entered an **Environment** that lists a **Service**, or a
   Step **Environment** of a Step that lists it, runs no further Tasks once the scheduler has decided that the
   **Service** will begin a new **Service Session** ([Service failure and restart](#service-failure-and-restart) steps 7
   and 8, and constraint 6). This applies also to a **Session** that is still running such an **Environment**'s
   `onEnter` at that moment. While a Task is held because a **Service** is not **READY**, the scheduler should show
   which **Services** it is waiting for, so that it can be told apart from a Task waiting for a host.
4. A **Service** is stopped before any **Service** it depends on, except one whose current instance has failed: after an
   instance or start failure, a **Service**'s **Service Session** ends without waiting for the **Services** that depend
   on it (constraint 6). Step 8 then stops them, or, when the **Service** becomes **FAILED**, they stop as their scopes
   fail (step 4, since each dependent's scope is within the **Service**'s). **Services** neither of which depends on the
   other may be stopped concurrently.
5. A **Service** has at most one live **Service Session** at a time, and at most one running `onRun` within it. A
   **Service Session** is live from when it is opened until constraint 7 has completed for it, or, after host loss (step
   6), until the scheduler has released the host's allocations; so a new **Service Session**, for a relocation or any
   other reason, is opened only once the old one is no longer live. Before `onRun` is launched again in the same
   **Session**, the previous `onRun` must be over (constraint 10): its process must have exited, on its own or because
   the scheduler canceled it, and its output drain must have ended.
6. A **Service Session** ends when the **Service**'s scope completes (no Step in the scope has a Task that could still
   run, whether because every Task completed or because the scope failed or was canceled; a Step that can never run
   because a Step it depends on, directly or transitively through *dependsOn*, *step*, or *service* entries or through a
   Step's or a **Service**'s **Sessions** entering an **Environment** that lists a **Service** ([Template Schemas
   §9.1](2023-09-Template-Schemas#91-service-scope) rules 2 and 3), has failed has no such Task), when the **Service**
   is relocated, suspended (constraint 9), or stopped under [Service failure and restart](#service-failure-and-restart)
   step 7 or 8, when step 3 relaunches it in a new **Service Session**, or when the **Session** fails to start. A
   **Service** whose scope completes must have its **Session** ended whatever its state, including **UNREADY**,
   **UNHEALTHY**, and **FAILED**, so that partial state is cleaned up. The rest of this constraint governs the stops a
   scheduler decides on: scope completion, suspension, and stops under [Service failure and
   restart](#service-failure-and-restart) step 7 or 8. Any other end of a **Service Session** is caused by an instance
   or start failure, and the **Service Session** then ends without waiting, as described below. A **Service** whose
   current instance has not failed is not stopped while any **Session** is still inside an **Environment** that lists
   it, or inside a Step **Environment** of a Step that lists it. This holds for every such stop: when the scope
   completes, when the **Service** is suspended (constraint 9), and when it is stopped under step 7 or step 8. In each
   such **Session** the scheduler first exits those **Environments**, together with every **Environment** entered after
   them, in reverse order, so an **Environment**'s `onExit` that reaches the **Service** finds it not yet stopped, at
   the endpoint the **Environment** read. When the scope completes, the **Session** may stay open for Tasks that need
   none of them. Before a suspension or a stop under step 7 or 8 the scheduler ends the whole **Session**, because the
   **Service** will begin a new **Service Session**, after which the **Session**'s Tasks would otherwise keep running
   with the old endpoint; after the scope completes, nothing later in the **Session** reads it. A **Session** on a host
   that the scheduler has lost (it has determined by its own means that the host is gone or unreachable, as step 6 says
   of a **Service host**) counts as having exited those **Environments**, and the scheduler does not wait for it; if
   that host reappears, the **Session** runs no further Tasks, and the scheduler ends it as at the end of any
   **Session**, where an `onExit` may not reach the **Service**, as below. After an instance failure or a start failure,
   whether the **Service** is relaunched in a new **Service Session** on the same host under step 3 or relocated under
   step 5, or becomes **FAILED**, its **Service Session** ends without waiting for these **Sessions**, or for the
   **Services** that depend on it (constraint 4): the instance has failed (step 2 cancels it if it is still running), or
   after a start failure none was launched, so their **Environments**' `onExit` cannot rely on reaching it. Step 8 ends
   such a **Session** once the scheduler has decided that the **Service** will begin a new **Service Session**, and a
   **Session** inside an **Environment** that lists a **FAILED** **Service** ends as any **Session** does once step 4
   has failed and canceled its Tasks. As after a failure, an **Environment**'s `onExit` cannot rely on reaching the
   **Service** after the **Service**'s scope completes, or once a suspension or a stop under step 7 or 8 has been
   decided. The scheduler does not stop the **Service** then, but its `onRun` may still exit on its own, and nothing
   observed then is a failure, so it is not relaunched, and once it has exited, or its host is lost, the **Service** is
   **UNREADY**; after a suspension or a stop under step 7 or 8 it is started again only in a new **Service Session**
   (constraint 8). An **Environment**'s `onExit` that reaches a **Service** should not fail when it cannot reach it,
   since a failed `onExit` fails its **Session**.
7. Before a **Service Session** ends: any running **Action** other than a daemon's, such as an **Environment**'s
   `onEnter`, the **Service**'s `onEnter` or `onRun`, or a probe of the **Service**, is canceled with its own
   cancelation method, and the output drain of one whose process has already exited is ended (constraint 10); `onExit`
   runs if it is defined and any **Action** of the **Service** has run; then any descendant of an `onRun` of the
   **Service Session** (constraint 10) that may still be running should be terminated; then every **Environment**
   entered is exited in reverse order, as at the end of any **Session**, which stops a **READY** daemon of one of them
   with its **Environment** ([Daemons](#daemons)); a daemon there has not been probed or relaunched since the scope
   completed or the end of the **Service Session** was decided, or at the latest since these steps began, and was
   canceled then if it was not **READY**. Then the working directory is deleted and the host's allocated amounts and
   ports are released. A scheduler should not give a released port to a different **Service** of the same Job on the
   same host while a Task may still hold the old endpoint, since that Task would then reach the wrong **Service**.
   Nothing orders a **Step** outside the scope after this; whether a **Step** that depends on a **Step** in the scope,
   but not on the **Service**, can see files the **Service** wrote is implementation-defined.
8. A **Service** that is started again after its **Session** has ended begins a new **Service Session**: new host
   selection, new ports, new working directory, **Environments** re-entered, `onEnter` re-run.
9. A scheduler may start a **Service** at any time consistent with these constraints, including lazily, when it is first
   prepared to schedule a Task in the **Service**'s scope, and may decline to start a **Service** whose scope will
   schedule no Task. Once started, a **Service** is kept **READY** until its scope completes or it fails, except when it
   is stopped under [Service failure and restart](#service-failure-and-restart) step 7 or 8 to start again, and when it
   is suspended. A scheduler may **suspend** a **Service** while no Task in its scope is running or can be scheduled. A
   suspension is not a failure: each **Session** still inside an **Environment** that lists the **Service**, or a Step
   **Environment** of a Step that lists it, is ended first (constraint 6), the **Service Session** ends as constraint 7
   requires, the **Service** becomes **UNREADY**, no restart is consumed, completed Tasks keep their results, and the
   **Service** is started again in a new **Service Session** (constraint 8) when the scheduler is next prepared to
   schedule a Task in its scope. A **Service** must not be suspended unless its `completedTasks` is `KEEP`, nor while
   any **Service** that lists it in its `dependencies`, or whose **Sessions** enter an **Environment** that lists it,
   has a **Service Session**; a **Service** that other **Services** depend on is therefore suspended only after they
   are, which requires them to be `KEEP` **Services** too.
10. `onRun`, like every **Action**, completes when its process exits, whether or not its descendants (processes it
    started, directly or through processes they started) still hold its stdout or stderr open; the output that is left
    may then be drained for at most 10 seconds, and, except as this constraint says below, `onRun`'s `timeout` still
    applies during that drain ([Template Schemas §5](2023-09-Template-Schemas#5-action)). The scheduler has learned that
    `onRun` has exited once it has found that process exited, and it must find it without waiting for `onRun`'s stdout
    or stderr to close: the scheduler, or the agent that runs `onRun` for it, observes the exit of the process itself,
    for example by waiting on it. It may end the drain early, for example once no output has come for a short time. What
    it reads in the drain is logged, and nothing read then is acted on as if `onRun` were still running. If the exit is
    an instance failure, an `openjd_fail` line read then, or read earlier and not yet acted on, may give its reason. The
    scheduler acts on the exit when it learns of it. A `timeout` of `onRun` that comes due after that, during the drain,
    applies, as §5 says: `onRun` has timed out, and the drain ends; its process has already exited, so nothing is
    canceled. When the exit is an instance failure, the timeout is not a second one, since an instance fails at most
    once ([Service failure and restart](#service-failure-and-restart)), but it may be recorded as the failure's reason
    when no `openjd_fail` line gives one. A `timeout` that came due, or a cancelation the scheduler decided, before it
    learned of the exit, and that it had not yet acted on, does not apply: it acts on the exit, and `onRun` has neither
    timed out nor been canceled, and its drain runs as after any exit. A cancelation the scheduler decides after it has
    learned of the exit has no process to reach and does not change how `onRun` ended. Its outcome is fixed by its exit
    and by these rules, but for constraint 5 and for the order of the **Service Session**'s actions `onRun` is over only
    when its drain ends, as an `onHealthCheck` invocation does ([Template Schemas
    §9.4](2023-09-Template-Schemas#94-servicehealthcheck), `COMMAND`): no later `onRun` and no `onExit` starts in the
    **Session** before then. A descendant is not `onRun`'s process: its exit is not `onRun`'s exit, but what it writes
    to `onRun`'s stdout or stderr is `onRun`'s output, read under these rules. Canceling `onRun` while its process runs
    reaches a descendant only as the cancelation method in use says. The scheduler does not wait for a descendant that
    is still running before it treats `onRun` as exited; [Service failure and restart](#service-failure-and-restart)
    steps 3 and 6, and constraint 7, say when it should be terminated, and the scheduler may terminate it as soon as the
    drain has ended. A health-check probe in flight when the scheduler learns that `onRun` has exited is canceled, with
    its cancelation method when it is an **Action** (or, if that **Action**'s own process has already exited, its drain
    is ended), and its result is discarded, whether the instance was **READY** or not. No probe result or
    `openjd_service_ready` line that the scheduler acts on after it has learned that `onRun` has exited makes an
    instance **READY** or keeps it **READY**. When it learns of the exit and of a probe result, an
    `openjd_service_ready` line, the end of `readinessTimeoutSeconds` or the instance becoming **UNHEALTHY** before it
    has acted on either, it acts on the exit. The scheduler learns of the exit some time after it happens. Where it, or
    its agent, can ask the **Service host**'s operating system whether `onRun`'s process has exited, it may ask before
    it acts on a probe result, an `openjd_service_ready` line, the end of `readinessTimeoutSeconds` or the instance
    becoming **UNHEALTHY**; if the process has exited, the scheduler has learned of the exit, and acts on it, and not on
    the event or on any `openjd_service_ready` line it has not yet acted on. So for each event before which the
    scheduler asks, an exit that followed the event may be taken as coming before it, but an exit that preceded the
    event is never taken as coming after it. Whether that exit is a failure is decided by [Service failure and
    restart](#service-failure-and-restart).

### Service failure and restart

Two kinds of failure lead to the restart decision, and each is a failure only while the **Service**'s scope still has
work (a Task that is running or could still run; see lifecycle constraint 6). An **instance failure** occurs when
`onRun` exits, with any exit status, other than because the scheduler canceled it; when `onRun` emits an `openjd_fail`
message (the scheduler cancels it, step 2, and the message is the failure's reason); when `readinessTimeoutSeconds`
elapses before the instance is **READY**; when the `timeout` of `onRun`, if it has one, expires (lifecycle constraint 10
says when one that comes due near `onRun`'s exit does not apply); when the instance becomes **UNHEALTHY**, having failed
`failureThreshold` consecutive health-check probes after **READY**; when the scheduler loses the **Service host** (step
6 below); or, with ENV_DAEMON, when the daemon of an **Environment** the **Service Session** entered fails for good
after `onRun` is launched in that **Service Session** ([Daemons](#daemons)), unless the current instance has already
failed in that **Service Session** and no relaunch has launched `onRun` in it since: the daemon's failure is then no
further failure of the **Service**, and a relaunch decided for that failed instance, if one follows, begins a new
**Service Session** ([Template Schemas §4.6](2023-09-Template-Schemas#46-environment-daemons-extension-env_daemon) item
11). In a new **Service Session**, a daemon that fails for good before `onRun` is launched there is a start failure, as
an **Environment**'s failed `onEnter` is. A **start failure** occurs when a **Service Session** fails before `onRun` is
launched: a requested port cannot be allocated on the chosen host, an **Environment**'s `onEnter` fails (with
ENV_DAEMON, also the `onExit` or `onEnter` of a daemon's re-entry, [Template Schemas
§4.6](2023-09-Template-Schemas#46-environment-daemons-extension-env_daemon) item 4), the daemon of an **Environment**
the **Service Session** entered fails for good (ENV_DAEMON), or the **Service**'s `onEnter` exits non-zero, times out,
or emits `openjd_fail`. A daemon that fails for good in a **Service Session** that has already had a start failure is no
further failure: that start failure is the only one. Nothing observed after the scope has completed is a failure of the
**Service**, whatever its kind, and the restart policy is not consulted: an exit, a timeout, a failed probe, an
`openjd_fail` line, or the loss of the host, whether or not the scheduler's cancelation had yet reached the process.
Nor, once the scheduler has decided to end a **Service Session**, whether to relaunch the **Service** in a new one after
a failure (step 3, or relocation under step 5), to stop it under step 7 or 8, or to suspend it (lifecycle constraint 9),
is anything observed in that **Service Session** a failure of the **Service**. Health-check probing stops when the scope
completes and when such an end is decided. These exemptions, and the end of probing, cover only that **Service
Session**: the new **Service Session** and its instance are judged by the ordinary rules, and a failure of them is a
failure of the **Service**. An instance fails at most once: once the scheduler has acted on an instance failure, nothing
later observed of that instance (an exit, a timeout, a probe result, an `openjd_service_ready` line, or an `openjd_fail`
line) is a failure, consumes a restart, or makes the **Service** **READY**.

On either failure the **Service** becomes **UNREADY** (an **UNHEALTHY** instance, once its `onRun` has exited) and the
scheduler takes steps 1–4; steps 5–8 govern the outcomes those steps can produce.

1. If the **Service**'s `completedTasks` is `RERUN`, the scheduler cancels every running Task in the scope, other than
   one of a Step that has failed or that is in the scope of a **FAILED** **Service** (step 7); each is returned to the
   queue to run again once the **Service** is **READY**, and this is not counted as a Task failure. If it is `KEEP`,
   running Tasks continue. A *completedTasks* that is omitted, which is permitted only when *maxRestarts* is 0, leaves
   running Tasks to step 4. A Task that needs the **Service** while it is not **READY**, or that holds the endpoint of
   an earlier Service Session, fails on its own and is retried under the ordinary Task retry rules, re-resolving
   `Service.*` when it runs again, and in a new **Session** where step 8 ends its old one; a Task that no longer needs
   the **Service** completes normally.
2. If `onRun` is still running (the readiness-timeout, `timeout`, **UNHEALTHY**, and `openjd_fail` cases, and with
   ENV_DAEMON a daemon that failed for good) the scheduler cancels it and waits for it to be over, which it is when its
   output drain ends after its process exits (lifecycle constraint 10), without waiting for its descendants; constraint
   5 above forbids a second `onRun` in the **Session** before then.
3. If the **Service**'s restart policy has restarts remaining, the scheduler relaunches the **Service**. If the policy's
   `completedTasks` is `RERUN`, every Task in the scope that had completed successfully is first returned to the queue,
   except the Tasks of a Step that has failed or that is in the scope of a **FAILED** **Service** (step 7); with `KEEP`,
   completed Tasks keep their results. After a start failure, host loss, or, with ENV_DAEMON, a daemon of an
   **Environment** the **Service Session** entered that failed for good, the relaunch must begin a new **Service
   Session**, as must any relaunch decided for a failed instance when such a daemon fails before the relaunch launches
   `onRun`. After any other instance failure on a host that is still available, it may relaunch `onRun` within the
   existing **Service Session** (same working directory, same ports, `onEnter` not re-run), preserving the state
   `onEnter` established; it should begin a new **Service Session**, which allocates new ports, when the failure may be
   a port conflict (`onRun` exited and no instance of the **Service Session** has been **READY**); or it may relocate
   (step 5). Before it relaunches `onRun` within the existing **Service Session**, it should terminate every descendant
   of an earlier `onRun` of the **Service Session** (constraint 10) that it can find and that is still running, since a
   descendant may still hold its ports or use its working directory; where it has no means to find them (for example, it
   does not track `onRun`'s process tree), it should begin a new **Service Session** instead.
4. If no restarts remain, the **Service** becomes **FAILED** and its scope fails. Every Task in the scope that has not
   completed successfully fails, and is not retried under the Task retry rules, since a retry would need the
   **Service**: a running Task is canceled, and a Task not yet run is not scheduled. Tasks that completed successfully
   keep that result. Every Step in the scope that has not completed then fails, and with it the Job when the scope is
   every Step. The failure recorded on each Task and Step that fails this way should name the **Service** and the reason
   for its last failure, such as its `openjd_fail` message or its exit status, since a Task that never ran has no log of
   its own. The **Service Session** is then ended per constraint 6.
5. **Relocation.** Relaunching in a new **Service Session** on a different host is relocation. It counts as one
   relaunch, is governed by the same restart policy, and changes every `Service.<name>.*` value. When relocating away
   from a host that is still available, constraint 7 above applies to the old **Session** in full.
6. **Host loss.** A scheduler loses a **Service host** when it determines, by its own means, that the host is gone or
   unreachable. This is an instance failure, unless it comes after the scope has completed, once an end of the **Service
   Session** has been decided, or after the current instance, launched in that **Service Session**, has failed (as
   above); in the last case the relaunch that step 3 planned in that **Service Session** begins a new one instead,
   without consuming another restart. Losing the host of a new **Service Session** before its `onRun` is launched is an
   instance failure, unless it comes after the scope has completed or once an end of that **Service Session** has been
   decided. In every case the scheduler must not wait for `onExit`, **Environment** exits, or working-directory cleanup
   there; it releases the host's allocations, and after an instance failure proceeds to steps 1–4. If the host later
   reappears the scheduler should terminate any surviving `onRun` process or descendant of one (constraint 10), and with
   ENV_DAEMON what survives of each daemon of an **Environment** the **Service Session** entered, its `onDaemonRun`
   process included, as [Template Schemas §4.6](2023-09-Template-Schemas#46-environment-daemons-extension-env_daemon)
   items 4 and 10 say for what a daemon leaves behind, and remove the working directory, but the **Service**'s state is
   unaffected.
7. **`RERUN` and Step dependencies.** `RERUN` returns the completed Tasks of every Step in the **Service**'s scope to
   the queue (step 3), so each of those Steps returns to a pending state; a Step that depends on a returned Step,
   directly or transitively through *dependsOn* or *step* entries, returns to pending as well, with its completed Tasks
   returned to the queue too (a Step that depends on it only through a **Service** it lists is in that **Service**'s
   scope, and is handled with that **Service**, as below). Its running Tasks are returned to the queue as well, whether
   the scheduler cancels them at once or lets them finish and then returns them, and none of this counts as a Task
   failure. Step dependencies are then resolved again from scratch. `RERUN` says that the results of the scope's Tasks
   depend on the lost instance, and a dependent Step's Tasks consumed those results, so their results are not valid
   either. A Step that has failed, on its own or under step 4, is not returned to pending and stays failed, whether it
   is in the **Service**'s scope or depends on a Step that is, and neither is a Step in the scope of a **FAILED**
   **Service**, which constraint 3 would never schedule again. A **Service** that had been stopped because its scope
   completed, or whose scope completed and whose **Service Session** has not yet ended (lifecycle constraint 6), and
   whose scope includes a returned Step, is started again, in a new **Service Session**, when that Step next becomes
   schedulable; for one whose **Service Session** has not ended, the scheduler decides, when the Step is returned, that
   the **Service** will begin a new **Service Session**, and ends the old one as it would for a stop under this step
   (lifecycle constraints 3 and 6, and step 8); a **FAILED** **Service** is neither of these.

   A **Service** that lists a returned Step in its `dependencies` consumed that Step's results too, for the same reason.
   The scheduler handles it as step 8 handles a dependent of a **Service** that begins a new **Service Session**, except
   that the cause is the returned Step it lists, and it is started again, in a new **Service Session**, only once that
   Step has completed again (lifecycle constraint 2). It is stopped after every **Service** that depends on it
   (constraint 4), which step 8 handles as its dependents. Every open **Session** that entered an **Environment** that
   lists it, or a Step **Environment** of a Step that lists it, runs no further Tasks and ends as step 8's second
   paragraph says, and the **Service** is stopped only once each such **Session** has exited those **Environments**,
   when its current instance has not failed, as lifecycle constraint 6 requires. Its `completedTasks`, and that of each
   **Service** that depends on it, applies to that **Service**'s own scope as step 8's first paragraph says. Where this
   **Service**, or a **Service** that depends on it, has no **Service Session** (its scope completed without its
   becoming **FAILED**, or it is suspended), its `completedTasks` is applied to its scope's completed Tasks in the same
   way, with the same exception, and it is started again when a Step of its scope next becomes schedulable. A **FAILED**
   **Service** stays **FAILED**, and nothing of its scope is returned for it. The Steps that the `RERUN` of this
   **Service**, or of a **Service** that depends on it, returns are handled by this step in turn.
8. **Dependents of a relaunched Service.** When the scheduler has decided that a **Service** will begin a new **Service
   Session** (after a start failure, host loss, suspected port conflict, a daemon that failed for good (ENV_DAEMON),
   suspension, relocation, or a stop under step 7), every **Service** that depends on it, directly or transitively, by
   listing it or by entering an **Environment** that lists it, holds endpoint values that are no longer valid. The
   scheduler must stop each such dependent in the order of constraint 4 among themselves (dependents before the
   **Services** they depend on), and, when the **Service** is being stopped rather than relaunched after a failure,
   before the **Service** itself, and start each again in a new **Service Session** once every **Service** it depends on
   is **READY**. Stopping a dependent this way does not consume its restarts. A start failure of that restart is the
   dependent's own, decided by its restart policy as any start failure is (steps 3 and 4), so a dependent with no
   restarts left becomes **FAILED** (and the same holds for a restart under step 7). Before the scheduler stops a
   dependent whose current instance has not failed, it ends each open **Session** that holds the dependent's endpoint,
   as the second paragraph of this step says for the **Service** itself (lifecycle constraint 6). A dependent that has
   no **Service Session** when the scheduler decides that the **Service** will begin one (it is suspended, or was
   stopped because its scope completed), or whose scope has completed and includes no Step that a `RERUN` returns (step
   7 handles one that does), holds no endpoint that a Task will read: it is not stopped under this step, a **Service
   Session** it still has ends as lifecycle constraint 6 says for a completed scope, and its `completedTasks` is not
   applied under this step, since no instance of it is replaced here (step 7 applies it when the cause is a returned
   Step that it, or a Service it depends on, lists), and it is started again under constraint 9 or step 7 when a Step of
   its scope next becomes schedulable. The dependent's `completedTasks` applies to its own scope as for any instance
   that is stopped and started again: under `RERUN` its completed Tasks are returned to the queue and its running Tasks
   are canceled and returned to the queue, except those of a Step that has failed or that is in the scope of a
   **FAILED** **Service** (step 7), and under `KEEP` they keep their results or are left to finish or fail on their own.
   A dependent whose restart policy gives no `completedTasks` (permitted when its `maxRestarts` is 0) is handled here as
   a `RERUN` **Service**; one that wants its completed Tasks kept gives `completedTasks: KEEP` whatever its
   `maxRestarts`. A Task can be in the scopes of several **Services** handled this way ([Template Schemas
   §9.1](2023-09-Template-Schemas#91-service-scope) rule 2). It is returned to the queue when any rule that applies to
   it returns it (steps 1 and 3 for a `RERUN` **Service** that failed, step 7's first paragraph, or the `RERUN` of a
   **Service** handled under step 7 or this step), a running Task being canceled first unless that rule lets it finish
   and then returns it (step 7's first paragraph), and is otherwise kept or left to finish. Returning or canceling a
   Task this way is not a Task failure; a Task left running under `KEEP` that fails is retried under the ordinary Task
   retry rules, as in step 1. The Steps that a dependent's `RERUN` returns are handled by step 7 as any `RERUN`'s are. A
   relaunch within the same **Service Session** keeps the same ports and requires nothing of dependents.

   A **Session** that runs Tasks holds endpoint values in the same way, in the `variables` and actions of the
   **Environments** it entered. So when the scheduler has decided that a **Service** will begin a new **Service
   Session**, every open **Session** that entered an **Environment** that lists the **Service**, or a Step
   **Environment** of a Step that lists it (which reads its endpoint through its Step's `dependencies`), runs no further
   Tasks. The scheduler ends it, exiting its **Environments** as at the end of any **Session**, and forms new
   **Sessions** for the remaining Tasks once the **Service** is **READY**. A Task that such a **Session** is running is
   canceled and returned to the queue, or left to finish or fail on its own, as step 1 and the paragraph above decide,
   and the **Session** ends after it. A relaunch within the same **Service Session** keeps the same ports and requires
   nothing of these **Sessions**.

A **Service** that the scheduler cannot place, because no host it can use meets its requirements or none comes free,
would otherwise stay **UNREADY**, with the Tasks of its scope held (lifecycle constraint 3), without limit. A scheduler
should apply its own placement timeout to such a **Service**, and when it gives up, the **Service** becomes **FAILED**
and its scope fails as step 4 says, with the failure naming the **Service** and that it could not be placed. This is
neither kind of failure above, and the restart policy is not consulted.

A Task failure never fails a **Service**. Because a lost host takes the **Service**'s state with it, authors of stateful
**Services** should require non-preemptible capacity with the `attr.worker.preemptible` host requirement, and should
choose `completedTasks: RERUN` unless the state can be regenerated. Authors should prefer a `COMMAND` or `STDOUT` health
check when a plain TCP connect does not show that the service can do useful work.

### Services from Environment Templates

A scheduler may supply **Services** to every Job submitted through it by attaching Environment Templates that define a
`services:` list, in the same way it supplies **Environments** today. Such an **external Service** has its scope
computed over the combined Job by the same rules as one the Job Template declares, and is otherwise indistinguishable
from it: each Job that uses it gets its own instance, the Tasks in its scope are gated on its being **READY**, and its
restart policy governs them. An Environment Template may define both `services:` and an `environment:`; the
**Environment** lists the **Services** whose endpoints it reads, which puts every Step whose **Sessions** enter it in
their scope, and may for example set environment variables that point Tasks at them. Those **Services** typically
decline the **Environment** for their own **Sessions** with a disabled `environment:` entry, since they cannot wait
for themselves. Beyond that, a **Service** from an Environment Template chooses its **Environments** with `environment:`
entries exactly as a Step does (see [Environment Parameters](#environment-parameters)), among those of its own document
and of the Environment Templates attached before it. An enabled entry that does not name its own document's
**Environment** gives `required: false`, since its author cannot know whether the queue attaches it ([Template Schemas
§1.2](2023-09-Template-Schemas#12-environment-template) item 6 constraint 5).
An Environment Template's **Services** and `environment` list only their own document's **Services**. To use an
earlier attachment's **Service**, a **Service** enters that attachment's client **Environment**, requesting it with
`required: false` when it is `ON_REQUEST`, and that **Environment** reads the endpoint for it.
A Job Template that reads the endpoint itself declares the **Service** and the ports it uses in `externalServices` (see
[Section 9.8](2023-09-Template-Schemas#98-servicerequirement)) and lists it in `dependencies` as it would an inline
**Service**; at submission the scheduler matches each requirement to exactly one attached **Service** of that name
declaring those ports with the same protocols, and rejects the submission otherwise. An attached **Service** whose scope
is empty, including one that nothing in the combined Job lists, is never started, and this is not an error.

### Services placed with their consumers

With the COLOCATED_SERVICE extension, also introduced in [RFC
0014](https://github.com/OpenJobDescription/openjd-specifications/blob/mainline/rfcs/0014-service-daemons.md), a
**Service** with `placement: WITH_CONSUMERS` runs on each Worker Host that runs Tasks in its scope, instead of on one
host for the whole Job. Use it for a daemon that needs software of its own, such as its own container image, or that the
**Sessions** of a Job on one host should share, and that should run on the hosts that run the Tasks that use it: for
example a detector in its own container image beside a render in another. The number of its instances follows the number
of hosts that run its scope's Tasks, and its consumers reach it over a network path on their own host, its loopback
interface only where neither side runs in a network namespace of its own (item 3). Its **Service Session** reserves its
own amounts, apart from its consumers' (item 1), and is given no directory that it shares with them. A daemon that can
use the Tasks' own **Environments**, and that each **Session** can have to itself, is simpler as an **Environment**'s
daemon (see [Daemons](#daemons)).

The instances of such a **Service** on one Worker Host are its **host instance** on that host, with its own **Service
Sessions**, its own state (**UNREADY**, **READY**, **UNHEALTHY**, or **FAILED**), and its own count of restarts. The
rules of [Service lifecycle](#service-lifecycle) and [Service failure and restart](#service-failure-and-restart) apply
to each host instance as if it were the **Service**, with the Tasks of the scope that run on that host in place of the
scope's Tasks. Whether the scope still has work, and when it completes, are judged over the whole scope, on every
host, as for any **Service**: a host instance whose host will get no more Tasks of the scope still fails, and under
`RERUN` returns the Tasks that completed there, while the scope has work elsewhere. The differences are:

1. **Placement.** The scheduler starts a host instance on a Worker Host before it runs there any Task of a Step in the
   **Service**'s scope, and runs its **Service Session** on that host only. It places such a Task only on a Worker Host
   that satisfies the **Service**'s combined host requirements as well as the Task's own **Session**'s, and it reserves
   the **Service Session**'s amounts on that host apart from those of the **Sessions** that run Tasks, including the
   amounts that the **Environments** of each side add. A **Service** and a Step that are to share one GPU declare its
   amount on one side only. A Docker **Environment** that derives the amount from its `Gpus` parameter adds it on each
   side that sets `Gpus`, so the template sets it on one side only, and the other side reaches the GPU some other way. A
   `WITH_CONSUMERS` **Service**'s ports have no fixed number ([Template Schemas
   §9.10](2023-09-Template-Schemas#910-serviceplacement-extension-colocated_service) constraint 3).
2. **Readiness.** A Task of a Step in the scope runs on a host only once the host instance there is **READY**, and an
   **Environment** that lists the **Service**, or a Step **Environment** of a Step that lists it, is entered on a host
   only then. A **Session** on another host does not wait for it.
3. **Endpoint.** In a **Session** on a host, `Service.<name>.<port>.*` are the values of the host instance on that host.
   `connectAddress` and `port` need reach the service process only from the **Sessions** on that host, the **Service
   Sessions** of its `WITH_CONSUMERS` dependents included, but from inside
   the wrapping **Environments** they run in, such as a container. A loopback `connectAddress` does that only when
   neither the **Service** nor its consumers run in a network namespace of their own; otherwise, or where the scheduler
   cannot tell, it gives an address of the host that both reach, and should keep the port from being reachable from
   other hosts where it can.
4. **Ending early.** A host instance's **Service Session** ends when the scope completes. The scheduler may end it
   earlier, when it will run no further Task of the scope on that host and none is running there, on the conditions that
   lifecycle constraint 9 sets for a suspension: the **Service**'s `completedTasks` is `KEEP`, and no **Service** that
   depends on it has a **Service Session** on that host. As before a suspension (lifecycle constraints 6 and 9), the
   scheduler first ends every **Session** on that host that is inside an **Environment** that lists the **Service**, or
   inside a Step **Environment** of a Step that lists it, so the `onExit` of such an **Environment** still finds the
   host instance running at the endpoint it read, and no Task of the **Session** keeps that endpoint after the host
   instance ends. A **Service** that gives no `completedTasks`, with or without a `restartPolicy`, is not `KEEP`, so, as
   for a suspension ([Template Schemas §9.5](2023-09-Template-Schemas#95-servicerestartpolicy) item 2), a host instance
   ends early only with `completedTasks: KEEP`, which an author whose results allow it should give. This is a suspension
   of the host instance (lifecycle constraint 9), and uses none of its restarts. A later Task of the scope on that host
   starts the host instance again in a new **Service Session**. A `RERUN` host instance is not ended early: it stays
   until the scope completes, it fails, it is stopped under step 7 or 8 of [Service failure and
   restart](#service-failure-and-restart), or the host is lost.
5. **Relaunch.** A relaunch is always on the same host. Relocation does not exist. Under `RERUN`, a failure of a host
   instance cancels and returns to the queue only the Tasks that are running on that host, and returns only the Tasks
   that completed on that host, with the exceptions of steps 1 and 3 of [Service failure and
   restart](#service-failure-and-restart). Step 7
   then handles the Steps those Tasks belong to. Tasks of the scope that completed on other hosts keep their results,
   except that a Step that depends on a returned Step returns to pending with its completed Tasks on every host, as
   step 7 says, since they consumed the returned Step's results.
6. **Failed.** When a host instance fails with no restarts left (step 4), the **Service** is **FAILED**, and its scope
   fails on every host, as step 4 of [Service failure and restart](#service-failure-and-restart) says. The scheduler
   does not exclude the host and carry on elsewhere, since it cannot tell a faulty host from a faulty template.
7. **Host loss.** When the scheduler loses a host, the host instance there ends with it, and the Tasks that were running
   on that host are handled as for any lost host. Then:

   1. A loss returns Tasks under this item only when step 6 of [Service failure and
      restart](#service-failure-and-restart) makes it an instance failure of a **Service Session** of the host instance
      that is open on that host. Any other loss, including one while no such **Service Session** is open there, returns
      none of the Tasks that completed on that host under this item, and a relaunch or restart planned there (steps 3, 7
      or 8) is dropped; Tasks that step 3 returned for an earlier failure of the current instance, or that step 7 or 8
      returns for a decided end, are returned as those steps say.
   2. After a loss that is such an instance failure, under `RERUN`, the Tasks that completed on that host are also
      returned to the queue, with the exceptions of step 3 of [Service failure and
      restart](#service-failure-and-restart), and no others, apart from the Steps that depend on them, which step 7
      returns on every host as item 5 says. A **Service** that gives no `completedTasks` (permitted when `maxRestarts`
      is 0), with or without a `restartPolicy`, is read here as `RERUN`, as step 8 reads it for a dependent, so only
      `completedTasks: KEEP` keeps the Tasks that completed on a lost host.
   3. No loss uses any of the host instance's restarts or makes the **Service** **FAILED**. A host's count of restarts
      is kept for the life of the Job.
   4. If the host reappears, the scheduler should terminate what survives there of a **Service Session** of the host
      instance, as step 6 says, before it starts the host instance there again, and the next Task of the scope there
      starts the host instance in a new **Service Session**, which uses no restart.

   Under `RERUN`, repeated host losses can return a Task without limit, so authors of `RERUN` **Services**, and of those
   that give no `completedTasks`, on preemptible capacity should require `attr.worker.preemptible` to be `false` for the
   scope's Steps, or give `completedTasks: KEEP` where their results allow it.
8. **Dependents.** A **Service** with `placement: WITH_CONSUMERS` may depend on a **Service** of either placement, and
   its host instance on a host uses the host instance there of a `WITH_CONSUMERS` **Service** it depends on. A
   **Service** with the default placement, `ANY_HOST`, may not depend on a `WITH_CONSUMERS` **Service**, since its own
   host need run no instance of it ([Template Schemas
   §9.10](2023-09-Template-Schemas#910-serviceplacement-extension-colocated_service)). When the scheduler has decided
   that a host instance will begin a new **Service Session**, step 8 of [Service failure and
   restart](#service-failure-and-restart) applies to the host instances of its dependents on that host and to the
   **Sessions** on that host.

An Environment Template that supplies a `WITH_CONSUMERS` **Service** with a client **Environment** should make the
client `activation: ON_REQUEST`. A `BY_DEFAULT` client **Environment** is entered by the **Sessions** of every
`ANY_HOST` **Service** with a non-empty scope, of a Job Template or of a later attachment, that does not decline it,
which makes that **Service** depend on the `WITH_CONSUMERS` one, and the Job is rejected ([Template Schemas
§9.10](2023-09-Template-Schemas#910-serviceplacement-extension-colocated_service) constraints 1 and 2). The cost of
`ON_REQUEST` is that each Step that wants the client configuration must request it.

Each host instance costs a **Service Session** on its host, so a `WITH_CONSUMERS` **Service** whose scope runs on a
hundred hosts runs a hundred instances. A host's instance serves every **Session** of the Job on that host, so several
**Sessions** of one Job on a host share one loaded model or cache. It serves no other Job.

## Session Environment Variables

The following environment variables are automatically set for all **Actions** running within a **Session**:

| **Environment Variable** | **Value** | **Corresponding Template Variable** |
|---|---|---|
| `OPENJD_SESSION_WORKING_DIR` | The absolute path to the **Session**'s **Working Directory**. | `Session.WorkingDirectory` |

These environment variables are provided for nested subprocesses that cannot access Open Job Description template
variables directly. Unlike template variables, environment variables are automatically inherited by child processes.

As a rule of thumb, OpenJD favors template variables over environment variables. When jobs use template substitution, tools can look at the template and accurately determine data flow to understand and modify the template. When jobs use environment variables, there is no reliable way to do this. We use the Tooling parseable design tenet to guide choices like this.

The `OPENJD_SESSION_WORKING_DIR` environment variable is an example of this consideration in practice. Unlike other template variables, the session working directory is already accessible without using a variable; session actions start their CWD set to the session working directory. This is the same value as the {{Session.WorkingDirectory}} template variable, so exposing it as an environment variable does not reduce the tooling parseability of Job Templates. Any future environment variable additions should be intentionally considered with the design tenets in mind rather than assumed to follow this precedent.


## Host Requirements

Open Job Description provides a mechanism for a Step to impose requirements that must be satisfied for Tasks from the
Step to be scheduled. Each requirement corresponds to an attribute of a Worker Host or render manager that must be
satisfied to allow the Step to be scheduled to the Worker Host. Some examples of concrete attributes include
processor architecture (x86_64, arm64, etc.), the number of CPU cores, the amount of system memory, or available
floating licenses for an application. We also allow for user-defined requirements whose meaning is specified by the
user; a `“SoftwareConfig”` requirement whose values could be `“Option1”` or `“Option2”`, for example.

There are two types of requirements: amount and attribute.

Amount requirements are the mechanism for defining a quantity of something that the Worker Host or render manager needs
for a Step to run. They represent quantifiable things that must be reserved — vCPUs, memory, licenses, etc. They are
always a non-negative floating point value, and a Step can require a certain amount of that capability, “at least 4 CPU
cores” for example. Further, a quantity of each amount required are allocated to a **Session** while that **Session**
is running on a Worker Host. A Step requiring “at least 4 CPU cores” might result in a **Session** with 4 CPU cores
allocated to it being created on a Worker Host. Those cores are reserved for that **Session** while it is running on
the Worker Host. For scheduling purposes, this effectively reduces the number of available cores on the Worker Host by
4 for the duration of the **Session**. Logically fitting multiple **Sessions** into a single Worker Host is the key
mechanism by which system resources can be optimized by a render management system.

Attribute requirements are the mechanism for specifying an attribute a Worker Host must have for a Step to be scheduled
to it. They are always defined on a Worker Host as a set of strings. A Step can assert that it requires a Worker Host to
have specific value(s) of the attribute for it to be scheduled to the Worker Host. For example, a Step may require its
Tasks run on a host that is in the `"linux"` or `"macos"` family of operating systems, or that a host has the shared
filesystems `"movie-A"`, `"shared-assets"`, and `"software"` all mounted.

With the ENV_PARAMS extension, an **Environment** can have host requirements too. A Docker **Environment**, for
example, can require a Linux host. A **Session** that enters the **Environment** is placed only on a Worker Host that
meets both the Step's requirements and the **Environment**'s, and the amounts are reserved for the **Session** as a
Step's are. Requirements from the Step and its **Environments** all apply together, so a Step that needs one GPU and
an **Environment** that needs one GPU reserve one GPU, not two. An **Environment**'s requirements can read its
parameters and are worked out for each Step, so a Docker **Environment** can require a GPU only for the Steps that ask
it to use one. A Step whose **Sessions** do not enter the **Environment** is not affected by its requirements. If the
requirements contradict each other, such as a minimum amount above a maximum, the Job is rejected when it is created.
[Template Schemas §3.3.3](2023-09-Template-Schemas#333-combined-host-requirements) gives the rules for combining them.

## Stdout/Stderr Messages

Open Job Description defines some special messages that can be emitted on stdout or stderr as a single line by an
**Action** when it is running within a **Session**. The application that is running the **Action** may intercept these
messages to convey information about the **Action** to the render management system. These special lines contain one of:

* `openjd_progress: <number>` where `<number>` is a percentile between 0 and 100 that indicates what the progress of
  the **Action** is.
* `openjd_status: <message>` where `<message>` is any string. This provides a human-readable status message indicating
  what the **Action** is doing. For example, a status message of `“loading assets”` or `"rendering"` or
  `"dohickying the whatsits."`
* `openjd_fail: <message>` where `<message>` is any string. This provides a human-readable message that indicates why
  an **Action** has failed. With the SERVICE extension, in a **Service Session** it has the effects the paragraph after
  this list gives. With the ENV_DAEMON extension, from an **Environment**'s `onDaemonRun` it is a failure of the daemon,
  unless the runtime has acted on the start of the **Session**'s exit of the **Environment** before it reads the line
  (see [Daemons](#daemons)); [Template Schemas
  §4.6](2023-09-Template-Schemas#46-environment-daemons-extension-env_daemon) item 4 says which line read at or after
  the daemon's exit counts.
* `openjd_env: <var>=<value>` where `<var>` is the string name of an environment variable, and `<value>` is a string.
  This can only be emitted by the **Action** for entering an **Environment**. It defines the value of an environment
  variable for all subsequent **Action**s in the **Session** until the defining **Environment** is exited, except the
  actions of the daemon of an **Environment** entered before it, which keep their own environment ([Daemons](#daemons)).
  With the SERVICE extension, it may also be emitted by a **Service**'s `onEnter` **Action**, in which case it defines
  the variable for that **Service**'s own subsequent **Action**s only.
* `openjd_redacted_env: <var>=<value>` has identical behavior to openjd_env except `<value>` shall be redacted by the
  application running the action in the emitted stdout line and in any future lines. Requires the REDACTED_ENV_VARS
  extension, however supporting applications must honor the redaction even when the extension is not specified.
* `openjd_unset_env: <var>` where `<var>` is the string name of an environment variable. This can only be emitted by the
  **Action** for entering an **Environment** (or, with the SERVICE extension, a **Service**'s `onEnter`). This unsets the
  given environment variable for all subsequent **Action**s in the **Session** until the **Environment** that emitted it
  is exited, except the actions of the daemon of an **Environment** entered before it. From a **Service**'s `onEnter`,
  it unsets the variable for the **Service**'s own subsequent **Action**s.
* `openjd_service_ready: <message>` where `<message>` is any string. Requires the SERVICE or ENV_DAEMON extension. This
  is interpreted only when emitted by a **Service**'s `onRun` **Action** or, with ENV_DAEMON, an **Environment**'s
  `onDaemonRun`, whose health check type is `STDOUT`. Before the instance is **READY** it indicates that the service is
  accepting traffic on all of its declared ports, and makes the instance **READY**. After **READY** it is a heartbeat
  when the health check gives `healthIntervalSeconds`, as [Template Schemas
  §9.4](2023-09-Template-Schemas#94-servicehealthcheck) says, and otherwise has no additional effect. Emitting it from
  any other **Action** is ignored. When `onRun` is wrapped by `onWrapServiceRun`, or `onDaemonRun` by
  `onWrapDaemonRun`, the line is recognized on the wrap script's stdout, as for every `openjd_*` message under
  WRAP_ACTIONS.

In a **Service Session**, `openjd_status`, `openjd_progress`, and `openjd_fail` are honored from the **Service**'s
`onEnter`, `onRun`, and `onExit`, and not from `onHealthCheck`. [Template Schemas
§9.7](2023-09-Template-Schemas#97-serviceactions) states what `openjd_fail` does there: from `onRun` it is itself an
instance failure ([Service failure and restart](#service-failure-and-restart)), and from `onEnter` or `onExit` it marks
that **Action** failed when it exits, whatever its exit status.
The environment variables defined for every **Session** in [Session Environment
Variables](#session-environment-variables), currently `OPENJD_SESSION_WORKING_DIR`, are set in every **Action** of a
**Service Session** with their usual meanings. A daemon's `onDaemonRun` in a **Service Session** follows the next
paragraph.

From an **Environment**'s `onDaemonRun`, only `openjd_fail` and, for a `STDOUT` health check, `openjd_service_ready` are
honored. `openjd_progress` and `openjd_status` are ignored there, since they would describe the Task that is running,
and so are `openjd_env` and `openjd_unset_env`, which only `onEnter` may emit. An `openjd_redacted_env` line there sets
nothing, but its value is still redacted from the log. No message is honored from `onDaemonHealthCheck`. [Template
Schemas §4.6](2023-09-Template-Schemas#46-environment-daemons-extension-env_daemon) item 4 says which output not yet
acted on when the runtime learns of the daemon's exit counts as its own, and what is done with output read after that.

When the WRAP_ACTIONS extension is in use, schedulers must scan the stdout of the wrap script (`onWrapEnvEnter`,
`onWrapTaskRun`, `onWrapEnvExit`, with the `SERVICE` extension the `onWrapService*` hooks, and with the `ENV_DAEMON`
extension `onWrapDaemonRun`) for these macros,
not the stdout of the wrapped process. Wrap scripts must forward the wrapped process's stdout and stderr verbatim —
without buffering, filtering, or transformation — which causes macros emitted by the wrapped process to be
recognized identically to macros emitted by the wrap script itself. A wrap script may also emit these macros
directly. The `WrappedAction.Environment` template variable includes every `openjd_env`-defined variable emitted by
any earlier **Action** in the same **Session**, regardless of whether that **Action** ran normally or via a wrap
hook, except in the `onWrapDaemon*` hooks (ENV_DAEMON), where it holds only the variables of the **Environments**
entered up to and including the daemon's ([Template Schemas
§4.3.1](2023-09-Template-Schemas#431-wrap-hook-template-variables)).

## Path Mapping

An artists' workstation's filesystem may not match that of the Worker Host that will be running a Task. Shared
filesystems may be mounted in different locations, or the workstation and Worker Host may be different operating systems.
Open Job Description provides mechanisms for running Tasks to discover and correct for these differences in environment.

An application running an Open Job Description **Session** may communicate **Path Mapping Rules** to running subprocesses
via a JSON file in the **Session**'s **Working Directory**. This allows the render management system, which knows how and
from what environment a Job was submitted, as well as the configuration of the Worker Host, to accurately control path
mapping within the **Session**, by providing a set of programmatically generated **Path Mapping Rules**.

The format for the path mapping rules is:

```yaml
{
   "version": "pathmapping-1.0",
   # The path_mapping_rules list will be empty if there are no path mapping rules defined
   "path_mapping_rules": [
      {
         # The path format that the submitting operating system uses
         "source_path_format": "POSIX" | "WINDOWS",
         # The filepath prefix to map (e.g. "/home/user" or "c:\Users\user").
         # It must be an absolute path in source_path_format (see below).
         "source_path": <string>,
         # The location on the worker host where the path can be found
         # (e.g. "/mnt/shared/user" or "z:\")
         "destination_path": <string>
      },
      ...
   ]
}
```

The location of this file, and whether there are path mapping rules defined, are available as value references for
use in [Format Strings](How-Jobs-Are-Constructed#format-strings) within a Job Template. The value references available are:

**`@extension EXPR` — URI source paths**: When the EXPR extension is enabled,
`source_path_format` also accepts `"URI"` for mapping URI prefixes (e.g. `s3://bucket/assets`)
to local filesystem paths. A URI `source_path` must start with `<scheme>://`, where the scheme has at
least two characters. URI matching uses string prefix comparison on path boundaries, preserving the exact URI
content without normalization: the scheme and authority compare case-insensitively, and the path
compares exactly, with empty segments kept.

1. `Session.HasPathMappingRules` -- Has the string value `true` or `false`.
    * `true` — means that the path mapping JSON contains path mapping rules.
    * `false` — means that the path mapping JSON contains no path mapping rules.
2. `Session.PathMappingRulesFile` -- Has a string value providing the absolute file path to the path mapping rules JSON file.
   The JSON object in this file is allowed to be the empty object if there are no path mapping rules defined.

### Applying Path Mapping Rules within a Job Template

The **PATH** type Job and Task parameters provide an integration point in the Job Template for the path mapping system.
If a collection of path mapping rules are provided to a **Session**, then those rules are applied to all **PATH** type
parameters when they are resolved in Format Strings. A rule applies to a path when the path is the rule's source path or a path under it, comparing whole path
components. The rest of the path, after the source path, is appended to the destination path.

1. Each `source_path` must be an absolute path in its `source_path_format`: for `POSIX`, a path that starts
   with `/`; for `WINDOWS`, a path that starts with a drive and separator (`C:\`) or a UNC share
   (`\\server\share`). A relative source path would only ever match relative paths, whose meaning depends on a
   working directory that the rule cannot know, so a set of rules that contains one must be rejected.
2. `POSIX` and `WINDOWS` paths are compared component by component. For `POSIX`, components are
   separated by `/`. For `WINDOWS`,
   components are separated by `\` or `/`, a drive or UNC share must match as a whole, and components
   compare case-insensitively the way Windows compares file names. Empty components (from repeated or
   trailing separators) and `.` components are ignored; `..` components are not collapsed.
3. When more than one rule applies to a path, the rule whose source path has the most names is used. Each
   component after the start of the path counts as one name. The start counts as no names for the `POSIX`
   root `/`, one for a drive (`C:`) or a URI's scheme and authority, and two for a UNC share (its server and
   share), so `/srv/share` and `\\srv\share` both have two. If a `POSIX` rule and a `WINDOWS` rule with the
   same number of names both apply (only a path such as `//srv/share/x` can match both), the `WINDOWS` rule is
   used. Rules whose source paths have the same components name the same location (for example `/mnt/p` and
   `/mnt/p/`), and the rule that appears last in the list is used.
