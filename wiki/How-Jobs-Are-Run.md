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

If exactly one Environment in the session stack defines the wrap hooks (`onWrapEnvEnter`, `onWrapTaskRun`,
`onWrapEnvExit`, part of the WRAP_ACTIONS extension introduced in
[RFC 0008](https://github.com/OpenJobDescription/openjd-specifications/blob/mainline/rfcs/0008-environment-wrap-actions.md)),
the lifecycle actions of inner Environments and tasks
are intercepted: an inner Environment's `onEnter` is replaced by the wrapping Environment's
`onWrapEnvEnter`, a task's `onRun` is replaced by the wrapping Environment's `onWrapTaskRun`, and an inner
Environment's `onExit` is replaced by the wrapping Environment's `onWrapEnvExit`. The wrapping Environment's
own `onEnter` and `onExit` are never wrapped; they always run normally. A wrap hook runs only in place
of an action the inner Environment defines: if an inner Environment defines no `onExit` (or defines no
script at all), there is nothing to replace and the corresponding wrap hook does not run for it. If more
than one Environment
in the session stack defines any wrap hook, the session is invalid and the scheduler must reject it
before entering any Environment. If an Environment defines any wrap hook, it must define all three.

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
**Session** entered or attempted to enter, and then be terminated itself.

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

With the CONTROL_FLOW extension, these values and decisions, and the per-Step checks made when the Job is created, are
made for each Step only once the Step is enabled, which can be after the Job is created, and for a Step in a loop's
body, in each iteration (see [Step States and Step Input Binding](#step-states-and-step-input-binding)). They still
depend only on the Job Parameters and the templates, so they come out the same whenever they are worked out. An error in
them fails only that Step (and for a Step in a loop's body, so the loop) when it is found after the Job is created. The
checks made once for the Job, which the paragraph that begins "An **Environment**'s own `enableIf`" describes, are still
made when the Job is created, for each **Environment** that no Step checks then, including a Step's own **Environment**
whose Step's other fields are worked out later or, for a skipped Step, never.
[Template Schemas §4](2023-09-Template-Schemas#4-environment) `CONTROL_FLOW` rule 3 says which of them a skipped Step is
still held to, which are reported whatever any Step's `enableIf`, which checking the Job Template reports only for a
Step known to be enabled, and how a value that Job creation may not evaluate is checked. Whether each of a Step's own
Step Environments is entered is decided later still, with its other fields.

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

With the CONTROL_FLOW extension, a Step's Environment parameter values are known once the Step is enabled, before any of
its Tasks is scheduled.

Path mapping rules are applied on the Worker Host to PATH and LIST[PATH] parameter values, as they are to PATH Job
Parameters. A Step's own script cannot read `Env.Param.*`. A Step that needs a value in both places can bind it with
`let` and use the binding in its `environment:` entry and its script.

## Session Environment Variables

The following environment variables are automatically set for all **Actions** running within a **Session**:

| **Environment Variable** | **Value** | **Corresponding Template Variable** |
|---|---|---|
| `OPENJD_SESSION_WORKING_DIR` | The absolute path to the **Session**'s **Working Directory**. | `Session.WorkingDirectory` |

These environment variables are provided for nested subprocesses that cannot access Open Job Description template
variables directly. Unlike template variables, environment variables are automatically inherited by child processes.

As a rule of thumb, OpenJD favors template variables over environment variables. When jobs use template substitution, tools can look at the template and accurately determine data flow to understand and modify the template. When jobs use environment variables, there is no reliable way to do this. We use the Tooling parseable design tenet to guide choices like this.

The `OPENJD_SESSION_WORKING_DIR` environment variable is an example of this consideration in practice. Unlike other template variables, the session working directory is already accessible without using a variable; session actions start their CWD set to the session working directory. This is the same value as the {{Session.WorkingDirectory}} template variable, so exposing it as an environment variable does not reduce the tooling parseability of Job Templates. Any future environment variable additions should be intentionally considered with the design tenets in mind rather than assumed to follow this precedent.

## Step States and Step Input Binding

Without the CONTROL_FLOW extension (introduced in [RFC 0011](https://github.com/OpenJobDescription/openjd-specifications/blob/mainline/rfcs/0011-control-flow.md) and [RFC 0012](https://github.com/OpenJobDescription/openjd-specifications/blob/mainline/rfcs/0012-step-output-variables.md), draft), every Step's Tasks are known when the Job is
created, and a Step's Tasks are scheduled once the Steps it depends on have completed successfully.

With CONTROL_FLOW, which a Job Template can list only together with ENV_PARAMS and EXPR, a Step may compute its
parameter space, its host requirements, its `let` bindings, its Step Environments, or whether it runs at all from the
output variables of the Steps it depends on. Whether it runs is its `enableIf`, a condition written as an expression
without `{{ }}`, such as `enableIf: "Steps.QualityCheck.Output.MeanNoise > Param.NoiseThreshold"`, the same field that
the `ENV_PARAMS` extension gives Environments and their dependency entries. The values a Step reads from other Steps
don't exist until the producing Steps have run, or (for `TaskParam`) their Tasks are known, so such a Step is **pending
inputs** (`PENDING_INPUTS`) from Job creation until it is bound (every group of its fields described below has been
evaluated), skipped, or failed. None of its Tasks can be scheduled while it is pending inputs.

The scheduler performs **step input binding** progressively. The Step's fields that are resolved before its Tasks run
are divided into groups, and each group can be evaluated as soon as the values it reads are available. A scheduler
should evaluate it then, and must have evaluated every group before it schedules any of the Step's Tasks:

1. `enableIf` is always decided first. Nothing else of the Step is evaluated until it is. If it is `false`, the Step is
   **skipped**: it has zero Tasks, and none of its other fields is evaluated. A Step without `enableIf` is enabled at
   once. Once the Step is enabled, the scheduler decides at once which of the Job's Environments and attached
   Environments its Sessions enter, with which parameter values, as [Environment Parameters](#environment-parameters)
   describes, including what an error in that choice fails. A skipped Step enters none. Whether each of its Step
   Environments is entered is decided later, with its other fields.
2. Then, independently and in whichever order their values arrive (when several can be evaluated at once, in the
   order of [Template Schemas §3](2023-09-Template-Schemas#3-steptemplate)):
   * its parameter space is evaluated and checked against the scheduler's limits on the number of Tasks per Step and
     in the whole Job, and the Step's **Tasks are known**: they can be listed and counted;
   * its host requirements are evaluated, and its **host requirements are known**;
   * with a future task-task dependencies extension (`TASK_DEPENDENCIES`), the dependencies between its Tasks are
     evaluated and checked, once its Tasks, and the Tasks of the Steps those dependencies name, are known and the
     values they read are available;
   * the rest of its fields, such as its Step Environments (including whether each is entered, and the action
     timeouts of each one that is) and its own action timeouts, are evaluated.

   A `let` binding of the Step is evaluated with the first group that uses it, and every one is evaluated before
   the Step is bound.

A Step whose Tasks are known is still pending inputs until every group has been evaluated, but a scheduler or tool can
already show its Tasks to the people monitoring the Job and plan capacity for them, and a Step whose host requirements
are known tells the scheduler which Worker Hosts it may need. A scheduler or tool that shows a pending Step should
report, for whether it runs, its Tasks, and its host requirements, whether each is known, and for each that is not, what
it is waiting for: the values of other Steps that are not available yet, or the Step's undecided `enableIf`. At Job
creation the scheduler works through the Steps in dependency order, so a Step skipped there, or whose Tasks become known
there, supplies its values to the Steps after it in the same pass. In a Step outside a loop's body whose `enableIf` is
decided `true` (or absent) at Job creation, the groups whose values are available then are evaluated then, and an error
in one makes Job creation fail.

The Step then becomes one of:

* **Ready** — Every group has been evaluated, and the Step is bound. Its Tasks are scheduled as they are today, once
  its dependencies are satisfied. A Step whose computed parameter space is empty has zero Tasks and completes
  successfully once its dependencies are satisfied.
* **Skipped** — Its `enableIf` was `false`. It runs nothing, and its output variables are `null` to the Steps that
  read them. A Step outside a loop's body whose `enableIf` reads only values available at Job creation, such as Job
  Parameters, is decided at Job creation instead.
* **Failed** — An evaluation or check of step input binding failed; the step input binding row of [Template Schemas
  §7.4](2023-09-Template-Schemas#74-template-processing-stages) lists them, and with a future `TASK_DEPENDENCIES`
  extension, its dependencies between Tasks can fail too. It fails as soon as the group with the error is evaluated,
  without waiting for the values its other groups read, and none of its Tasks runs. None of its other groups is
  evaluated after it fails, so its Tasks are known only if its parameter space was evaluated without error before the
  failure. Such a Step has no failed Tasks to retry, so it stays failed. A Step that failed because one of its Tasks
  failed can still succeed if a retry or requeue of its failed Tasks succeeds.

No Task of a Step is scheduled until every group has been evaluated, so evaluating groups early changes when a Step's
Tasks and host requirements can be seen, not when its Tasks run.

A skipped Step, and a Step that completed with zero Tasks, satisfies the dependencies of the Steps that depend on it
once its own dependencies are satisfied, so skipping a Step never lets later work start before the work ordered ahead
of it. A failed Step does not satisfy dependencies, and a pending Step whose producer fails never runs, as with any
dependency on a failed Step today.

A Step may instead declare that its Tasks' failures are acceptable, with `onFailure: CONTINUE`. A Task's failure is
**final** once the Task has failed and the scheduler has no retry or requeue of it pending or running; which failures a
scheduler retries, and how often, is its choice. Under `CONTINUE`, a final failure of a Task is **caught**, whatever
made the Task fail, and doesn't fail the Step: the failed Task's **Session** ends as for any failed Task, the Step's
other Tasks run in other **Sessions**, and once each of its Tasks has succeeded or failed finally the Step succeeds, so
it satisfies the dependencies of the Steps that depend on it, and the scheduler should show it as succeeded with failed
Tasks. Its output variables are `null` to the Steps that read them if any Task failed finally, as a skipped Step's are,
and `Steps.<StepName>.TaskFailed` tells those Steps which Tasks failed. An evaluation or check of step input binding
that fails is not caught, and neither is canceling: a Task canceled before the Step ends, with the Step or the Job, by
the scheduler because the Job has failed, or by a user individually, keeps the Step from succeeding while it stays
canceled. A failure that is not a Task's, such as an Environment's `onExit` that fails after its Session's Tasks have
succeeded, is outside `onFailure`: it has whatever effect it has without it, even if the scheduler records it against a
Task. [Template Schemas §3.9](2023-09-Template-Schemas#39-continuing-after-task-failures-extension-control_flow) gives
the rules.

With CONTROL_FLOW, a Job succeeds when every one of its Steps, loops included, has succeeded or been skipped and every
Job output whose inputs are concrete has been evaluated, and no evaluation of a Job output has failed. So a Job whose
only failures were caught succeeds. A scheduler should show that such a Job has failed Tasks. A retry of a caught Task
of a Step that has already succeeded doesn't keep the Job from succeeding; what a retry that succeeds later does to Job
outputs is in [Template Schemas §2.17](2023-09-Template-Schemas#217-joboutputdefinition-extension-control_flow) item 5.

A re-run of a Task that has already succeeded, whether or not its Step declares outputs, leaves the Task succeeded for
every purpose while the re-run is pending or running, and after it fails (including cancellation or timeout) or is
rejected: for dependencies, for the completeness of its Step's output lists, for Step and Job success, and for loop
iteration completion. A scheduler may show the re-run attempt's own status separately. A retry of a failed attempt
starts with no values, because a failed attempt commits nothing.

An output of a Step is **consumed** once a Step that references it has evaluated a group whose inputs include it, or has
started a Task (for loops, see [Template Schemas §3.8.5](2023-09-Template-Schemas#385-running-a-loop)). Job outputs do
not count as consumers. A scheduler that allows re-running a Task that already succeeded must apply these rules to each
of the re-run Task's own output values:

1. If the output has not been consumed, a successful re-run's value replaces the earlier one.
2. If the output has been consumed and the re-run succeeds with the same value, nothing changes.
3. If the output has been consumed and the re-run succeeds with a different value, the re-run attempt is reported as
   failed, with a message that names the output and a consumer that has consumed it. The Task keeps its earlier
   succeeded state and all of its committed values, so the Step and its consumers are unaffected.
4. If the re-run fails (including cancellation or timeout) or is rejected, it commits nothing, and the Task keeps its
   earlier succeeded state and all of its committed values, as in rule 3.

The check is all or nothing: if any output falls under rule 3, nothing from the re-run is committed, and in a chunked
Step it covers every Task of the re-run chunk. Values are the same if their converted, typed values are equal, a `PATH`
value in its stored form in the submission path context ([Template Schemas
§3.7.1](2023-09-Template-Schemas#371-reporting-output-values)). So a metric that no Step reads never blocks a re-run.
In a Step whose `onFailure` is `CONTINUE` and one of whose Tasks failed finally, the output variables are `null`, yet a
Step that read them has consumed every succeeded Task's outputs, because consumption depends only on what a Step
references.
Because a scheduler should, not must, evaluate a group as soon as its values are available, an eager and a lazy
scheduler may disagree on whether an output has been consumed. What a re-run that commits new values does to the Job
outputs that read the Step is in [Template Schemas
§2.17](2023-09-Template-Schemas#217-joboutputdefinition-extension-control_flow) item 5 (see also [RFC 0012 §Retries and
re-runs](https://github.com/OpenJobDescription/openjd-specifications/blob/mainline/rfcs/0012-step-output-variables.md#retries-and-re-runs)).

A Task whose failure was caught may still be retried or requeued. Its failure is **consumed** once a Step that
references the failed Task's Step's `TaskFailed`, `Output`, or `RawOutput` has evaluated a group whose inputs include
one of those values, or has started a Task (for loops, see [Template Schemas
§3.8.5](2023-09-Template-Schemas#385-running-a-loop)). Job outputs do not count, and a Step that only depends on its
Step, reading none of those values, consumes nothing. As for re-runs, an eager and a lazy scheduler may disagree on
whether a failure has been consumed. If the failure has not been consumed, a retry that succeeds commits its values: the
Task succeeds, its `TaskFailed` value, or its element of the list, becomes `false`, and its Step's output variables take
the values of all of the Step's Tasks if no other Task is still failed. If it has been consumed, a retry that succeeds
is reported as failed, with a message that names a Step that consumed it, and the Task stays failed. A retry that fails,
including one that a user cancels individually, changes nothing. Once the Step has succeeded, a retry canceled for any
reason counts as failed in the same way, so the Step stays succeeded; before the Step ends, a retry canceled with the
Step or the Job, or because the Job has failed, keeps it from succeeding while it stays canceled. In a chunked Step, a
retried chunk may hold both Tasks whose failure was caught and Tasks that had succeeded: if any of its succeeded Tasks
falls under rule 3 above, or any of its caught Tasks' failure has been consumed, nothing from the chunk is committed,
and every Task of it keeps its earlier state and values. A Step that has already succeeded stays succeeded while the
retry is pending or running and after it fails; one that has not ended stays running until the retry ends. What a retry
that succeeds after its Step has succeeded does to Job outputs is in [Template Schemas
§2.17](2023-09-Template-Schemas#217-joboutputdefinition-extension-control_flow) item 5.

A scheduler may create a pending Step's Tasks only when it is bound, when its Tasks are known, or create the Step at
submission and fill in its Tasks later. The three are equivalent to a Job's author.

Each Task of a Step that declares `outputVariables` reports its values with `openjd_output_var:` messages (see
[Stdout/Stderr Messages](#stdoutstderr-messages)). The runtime validates each one as it is printed, the values are
committed when the Task succeeds, and the scheduler keeps them for the life of the Job and may display them, for
example as metrics beside the Task's parameters. See the
[Template Schemas](2023-09-Template-Schemas#371-reporting-output-values) for the rules.

A Job Template may also declare Job outputs (`jobOutputDefinitions`), the counterpart of Job Parameters: values
computed from the Job Parameters and the Steps' output variables that the scheduler reports to the Job's submitter
and other callers. The scheduler evaluates each one as soon as the Step values it reads are known, so that each can be
shown early. [Template Schemas §2.17](2023-09-Template-Schemas#217-joboutputdefinition-extension-control_flow) gives
the rules, including when a Job output that fails to evaluate fails the Job.


## Step Loops

With the CONTROL_FLOW extension (introduced for loops in [RFC 0013](https://github.com/OpenJobDescription/openjd-specifications/blob/mainline/rfcs/0013-step-loops.md), draft), an element of a
Job Template's `steps` may be a **loop**: a group of Steps, its **body**, that runs again and again until a condition
says to stop. A loop is a Step of the Job for scheduling: it has dependencies, may have an `enableIf`, and has the
states of a Step, and the Steps that depend on it wait for the whole loop. It has no Tasks of its own. The loop's
condition is either `while`, checked before each iteration, or `until`, checked after each one, and like `enableIf`
it is written as an expression without `{{ }}`, such as `until: "Steps.Check.Output.Score >= Param.Target"`.

Once a loop's `enableIf` is decided `true`, the scheduler evaluates its `maxIterations`, its `parameterSpace` if it has
one, its loop variables' `initial` values, and, for a loop with `while`, the first `while`, as soon as the values they
read are available. When the loop's dependencies are satisfied, it runs its **iterations** one after another, numbered
from 0:

1. At the start of an iteration, the loop variables take their values for the iteration, which every Step of the body
   reads as `Loop.<Name>` for the whole iteration, along with `Loop.Iteration`. A new instance of every Step of the body
   is created, with its own Tasks, states, and output values. Which of each instance's groups are evaluated when the
   iteration starts is in the Loop iteration start row of [Template Schemas
   §7.4](2023-09-Template-Schemas#74-template-processing-stages). Each instance is then bound and run as any Step is, in
   the order of the body's dependencies, and may read the outputs of the body Steps it depends on in the same iteration
   and of the Steps the loop depends on. It never reads an earlier iteration.
2. The iteration ends when every instance has completed successfully or been skipped. The scheduler then evaluates the
   loop's outputs for the iteration and every loop variable's `next`, and checks `until` or `while`, which may end the
   loop.
3. If the loop has not ended, the next iteration starts, unless the loop has run `maxIterations` iterations, in which
   case it fails. Iterations never overlap.

The order of these evaluations, and what an error in one fails, is in [Template Schemas
§3.8.5](2023-09-Template-Schemas#385-running-a-loop). A loop with `while` whose first `while` is `false` runs zero
iterations, as a Step can have zero Tasks. When a loop ends, it succeeds once the checks that §3.8.5 makes at its end
pass, and its outputs, with the values their `collect` mode gives ([Template Schemas
§3.8.3](2023-09-Template-Schemas#383-loopoutputvariabledefinition)), are available to the Steps that depend on it. A
failed Step instance in the iteration in progress, or an error in any of the loop's expressions, fails the loop, and the
Steps that depend on it do not run while it is failed. A failed attempt of a Task, final or not, of a Step of the body
whose `onFailure` is `CONTINUE` doesn't fail its instance, so it doesn't fail the loop. Only a failure of the Tasks of a
Step instance of the iteration in progress can be recovered, by a retry or requeue of those Tasks; which failures are
final, and when each check of a loop is made, is also in §3.8.5.

A loop may have a `parameterSpace`, as a Step does. It then runs one **strand** per combination of its parameters,
as a Step runs one Task per combination. Each strand runs the iterations described above on its own, with its own
`Loop.Iteration`, loop variables, and condition, and reads its parameter values as `Loop.Param.<Name>`; no strand
waits for another, so one strand may end after one iteration while another goes on. The loop succeeds when every
strand has ended, and its outputs are then lists over the strands, in parameter-space order. A failure in any strand
fails the loop, and the other strands go on after a failure that can be recovered, unless the scheduler holds them until
it recovers. See [Template Schemas §3.8.5](2023-09-Template-Schemas#385-running-a-loop).

[Template Schemas §3.8.5](2023-09-Template-Schemas#385-running-a-loop) says when a Step output, or a caught Task
failure, that a loop's expressions read counts as consumed for the re-run rules of [Step States and Step Input
Binding](#step-states-and-step-input-binding), what a re-run during or after a loop changes, how Sessions run the Step
instances of a loop, how a loop and its iterations are shown, and a loop's limits. See the [Template
Schemas](2023-09-Template-Schemas#38-steploop-extension-control_flow) for the rest of a loop's definition.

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

With the CONTROL_FLOW extension, a Step's **Environments**' requirements are combined once the Step is enabled, and its
own host requirements once they are evaluated, either of which can be after the Job is created, and a contradiction
found after the Job is created fails only that Step, and for a Step in a loop's body the loop (see [Step States and Step
Input Binding](#step-states-and-step-input-binding)).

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
  an **Action** has failed.
* `openjd_env: <var>=<value>` where `<var>` is the string name of an environment variable, and `<value>` is a string. This
  can only be emitted by the **Action** for entering an **Environment**. It defines the value of an environment variable for
  all subsequent **Action**s in the **Session** until the defining **Environment** is exited.
* `openjd_redacted_env: <var>=<value>` has identical behavior to openjd_env except `<value>` shall be redacted by the
  application running the action in the emitted stdout line and in any future lines. Requires the REDACTED_ENV_VARS
  extension, however supporting applications must honor the redaction even when the extension is not specified.
* `openjd_unset_env: <var>` where `<var>` is the string name of an environment variable. This can only be emitted by the
  **Action** for entering an **Environment**. This unsets the given environment variable for all subsequent **Action**s
  in the **Session** until the **Environment** that emitted it is exited.
* `openjd_output_var: <name>=<json>` or `openjd_output_var: <name>=@<path>` where `<name>` is the name of an output
  variable that the Step declares, `<json>` is a JSON value on one line, and `<path>` names a file inside the
  **Session**'s **Working Directory** that holds one JSON value. This reports a value of an output variable of the
  **Task** whose `onRun` **Action** printed it, and can only be emitted by that **Action**. In a Step with a
  `CHUNK[INT]` Task parameter, the name is followed by `[<value>]`, the chunk parameter's value for the **Task** of
  the chunk that the value is for, as in `openjd_output_var: <name>[<value>]=<json>`. The runtime reads a `@` file
  as soon as it reads the line. An invalid message, or one emitted by any other **Action** of the Job Template, cancels
  the **Action** at once and fails it, and stays in the log with the error. Under WRAP_ACTIONS, a line from a wrap hook
  counts as output of the **Action** it runs in place of. Requires the CONTROL_FLOW extension; without it, and for
  **Actions** of an Environment Template, the line is ordinary output. See [Reporting output
  values](2023-09-Template-Schemas#371-reporting-output-values).

When the WRAP_ACTIONS extension is in use, schedulers must scan the stdout of the wrap script (`onWrapEnvEnter`,
`onWrapTaskRun`, or `onWrapEnvExit`) for these macros, not the stdout of the wrapped process. Wrap scripts must
forward the wrapped process's stdout and stderr verbatim — without buffering, filtering, or transformation —
which causes macros emitted by the wrapped process to be recognized identically to macros emitted by the wrap
script itself. A wrap script may also emit these macros directly. The `WrappedAction.Environment` template
variable includes every `openjd_env`-defined variable emitted by any earlier **Action** in the same
**Session**, regardless of whether that **Action** ran normally or via a wrap hook.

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

With the CONTROL_FLOW extension, a **PATH** value that a Task reports as an output variable is mapped in the other
direction before it is stored, giving the value in the submission path context, the form in which **PATH** Job
Parameters are given. It is then mapped forward, as a **PATH** parameter is, in each **Session** that reads it. Which
reported values are invalid, which are stored unchanged, and what the stored value must satisfy, is in [Template
Schemas §3.7.1](2023-09-Template-Schemas#371-reporting-output-values).
