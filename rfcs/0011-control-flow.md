* Feature Name: control_flow
* Author(s): Mark Wiebe <[mwiebe](https://github.com/mwiebe)>
* RFC Tracking Issue: (pending). The numbers `0011`, `0012`, and `0013` are placeholders assigned before tracking
  issues exist, and may change when they are created.
* Start Date: 2026-10-15
* Specification Version: 2023-09 extension CONTROL_FLOW
* Accepted On: (pending)
* Part of: the `CONTROL_FLOW` extension, which this RFC defines together with
  [RFC 0012, Step Output Variables](0012-step-output-variables.md) and [RFC 0013, Step Loops](0013-step-loops.md).
  A template that lists `CONTROL_FLOW` gets all three.
* Depends On:
  * RFC 0002, Model Extensions (https://github.com/OpenJobDescription/openjd-specifications/issues/57)
  * RFC 0005, Expression Language (EXPR) (https://github.com/OpenJobDescription/openjd-specifications/issues/112)
  * RFC 0006, Expression Function Library
  * RFC 0007, Extended Parameter Types
  * RFC 0010, Environment Parameters (`ENV_PARAMS`)
    (https://github.com/OpenJobDescription/openjd-specifications/issues/209), as a whole. A Job Template that lists
    `CONTROL_FLOW` must also list `ENV_PARAMS` (see [Design Choice 13](#13-control_flow-requires-env_params)). This RFC
    puts RFC 0010's *enableIf* field, an expression field, on Steps and loops (see [Design Choice
    12](#12-enableif-is-rfc-0010s-field-on-more-entities)), and changes when RFC 0010's per-Step Environment work is
    done, so that it follows the Step's own *enableIf* (see [`<Environment>`](#environment)). The wiki text of this RFC
    refers to RFC 0010's wiki edits. RFC 0010's wiki text says that every Environment decision is made when the Job is
    created. In a Job Template that lists `CONTROL_FLOW`, that holds only as `<Environment>` items 3 to 8 qualify it,
    and the wiki's `CONTROL_FLOW` text says so in the section of each such statement rather than rewording RFC 0010's.
    That includes RFC 0010's statements that a parameter a Step does not supply, an Environment `enableIf` that reads a
    value that cannot be worked out, a Step declining an `ALWAYS` Environment, an `ALWAYS` Environment's `enableIf`
    being `false` for some Step, and contradictory combined host requirements reject the Job when it is created. With
    `CONTROL_FLOW`, those errors, except the errors in an Environment's definition that `<Environment>` item 3 reports
    whatever any Step's *enableIf*, apply only to a Step that is enabled, are reported when its Environment selection is
    made or, for a conflict between its own host requirements and its Environments', when its host selection group is
    evaluated, and fail only that Step if found after Job creation. Checking the Job Template reports them only for a
    Step known to be enabled.
* Related:
  * Discussion #111, variable data flow along step dependencies, the seed idea for this RFC
    (https://github.com/OpenJobDescription/openjd-specifications/discussions/111)
  * Discussion #81, `enableIf` to include or exclude parts of a template
    (https://github.com/OpenJobDescription/openjd-specifications/discussions/81)
  * Discussion #82, task-task dependencies (https://github.com/OpenJobDescription/openjd-specifications/discussions/82),
    proposed here as a separate `TASK_DEPENDENCIES` extension
  * Discussion #22, immutability vs. dynamic adjustments
    (https://github.com/OpenJobDescription/openjd-specifications/discussions/22)
  * Investigation notes behind this draft: [`docs/control-flow-investigation/`](../docs/control-flow-investigation/)

> **Draft status.** This is the first draft. Blocks marked **TODO** are parts of the design space that this draft
> deliberately defers (see [Future Work](#future-work)); each states what is missing and why it can wait. The
> [Open Questions](#open-questions) section lists the decisions to confirm on discussion #111 before this RFC
> leaves draft.

## Summary

Open Job Description Jobs have a structure that is fixed when the Job is created: every Step's Tasks are enumerated
from Job Parameters at submission. Many real pipelines need part of that structure to come from data produced while
the Job runs: how many frames a video has, which objects are under an S3 prefix, which configuration won a parameter
sweep, or whether a quality check found a problem. Today that data reaches a Job only through a pre-submission script,
which job bundle submitters cannot run, or through files and conventions that no scheduler or tool can see.

This RFC, with RFCs 0012 and 0013, proposes a `CONTROL_FLOW` extension that lets a Step declare typed **output
variables**, lets a Task report them with an **`openjd_output_var:` stdout directive** (with an `@<file>` form for large
values), and lets the Steps that depend on it use those values in EXPR expressions through a new
`Steps.<Name>.Output.<Var>` symbol class. With those values a dependent Step can compute its parameter space (**dynamic
fan-out**), decide whether it runs at all (**conditional execution** with `enableIf`), and reduce the values of every
Task of a multi-Task Step (**fan-in**) with the existing EXPR function library. A Step can also declare that a final
failure of one of its Tasks is acceptable (`onFailure: CONTINUE`), so that the Steps that depend on it still run and can
read which of its Tasks failed. The Job's Steps and their dependencies stay fixed and are validated before submission;
only what a Step's materialization expressions compute (whether it runs, its Tasks and their parameter values, its host
requirements, and its other TEMPLATE-scope fields) is late-bound, at a new per-Step evaluation stage called **step input
binding**. A **loop** repeats a group of Steps until a condition holds, within a declared bound, carrying typed state
from one iteration to the next, with evaluation stages of its own at the start and end of each iteration. Output
variables are also how a Task reports **metrics**, such as an error score or a frame rate, for a scheduler to show
beside the Task's parameters: a metric is an output variable that no Step reads. A Job can also declare **job outputs**,
typed values computed from its parameters and its Steps' outputs, which complement job parameters by reporting results
back to the submitter as soon as each one is known. `PATH` values that flow out of a Task are stored in the submission
path context, so a path a Task reports on a Linux worker reaches a Windows submitter in a form it can use.

Like EXPR, the extension is specified in more than one RFC. All of them define parts of the one extension name
`CONTROL_FLOW`, so a template that lists it gets everything below:

| RFC | Defines |
|---|---|
| RFC 0011, Control Flow (this RFC) | The extension as a whole and the consumer side: the `Steps.*` scope, step input binding and the `PENDING_INPUTS` state, `enableIf` and the `SKIPPED` state, `onFailure` and `Steps.*.TaskFailed`, fan-out from computed parameter spaces, reductions, job outputs, and composition with `TASK_DEPENDENCIES`. |
| [RFC 0012, Step Output Variables](0012-step-output-variables.md) | The producer side: `outputVariables`, the `openjd_output_var:` directive and its `@<file>` form, collect modes, chunked Steps, type conversion, `PATH` reverse mapping, limits on output values, committing values, and retries and re-runs. |
| [RFC 0013, Step Loops](0013-step-loops.md) | Loops over a group of Steps: the `<StepLoop>` entry, loop variables and the `Loop.*` scope, `while`, `until`, and `maxIterations`, iterations and the iteration boundary, and loop outputs. |

## Overview

### What CONTROL_FLOW adds

The `CONTROL_FLOW` extension adds the following, each specified in the section linked:

* **Declaring outputs.** An `outputVariables` list on `<StepTemplate>`, typed with the job parameter type vocabulary
  and constrained with the same properties, with an optional display `unit` and a `collect` mode (`ONCE`, `LAST`, or
  `APPEND`) for repeated reports: [RFC 0012 §`<OutputVariableDefinition>`](0012-step-output-variables.md#outputvariabledefinition).
* **Reporting outputs.** An `openjd_output_var: <Name>=<JSON>` stdout directive, or `openjd_output_var: <Name>=@<Path>`
  to take the value from a file, printed by a Task's `onRun` and validated strictly as soon as it is read:
  [RFC 0012 §Output emission](0012-step-output-variables.md#output-emission).
* **Reading outputs.** The `Steps.<StepName>.Output.<VarName>` and `Steps.<StepName>.TaskParam.<ParamName>` symbols,
  and `Steps.<StepName>.TaskFailed` for a Step with `onFailure: CONTINUE`, available in Steps that depend directly on
  the producer: [The `Steps.*` scope](#the-steps-scope).
* **Late-bound structure.** Parameter-space ranges, step `let` bindings, host requirements, Step Environment fields, and
  the TEMPLATE-scope fields of a Step's script that reference `Steps.*` are evaluated at a new stage, step input
  binding, while the Step waits in a new `PENDING_INPUTS` state. Each group of fields is evaluated as soon as the values
  it reads exist, so a waiting Step's Tasks and host requirements become known before it can run:
  [Step input binding](#step-input-binding).
* **Conditional execution.** An `enableIf` on Steps, decided at Job creation or at step input binding. It is the
  field RFC 0010 defines for Environments, an expression of type `bool` written without `{{ }}`, here on more
  entities. A disabled Step is `SKIPPED`: [`enableIf`](#conditional-execution-enableif). The *enableIf* of an
  Environment is RFC 0010's, and with `CONTROL_FLOW` a Step Environment's can read `Steps.*`:
  [`<Environment>`](#environment).
* **Continuing after Task failures.** An `onFailure` field on Steps. With `CONTINUE`, a Task's final failure, after the
  scheduler's retries, does not fail the Step: the Step runs its other Tasks and succeeds, its outputs are `null` if any
  Task failed finally, and `Steps.<StepName>.TaskFailed` says which Tasks failed: [Continuing after Task
  failures](#continuing-after-task-failures-onfailure).
* **Fan-in.** A multi-Task producer's outputs are ordered lists in parameter-space iteration order, reduced with
  RFC 0006 functions: [Reductions](#reductions).
* **Job outputs.** A `jobOutputDefinitions` list on the Job Template, each an expression over job parameters and
  `Steps.*`, evaluated as soon as its inputs are known: [Job outputs](#job-outputs).
* **Paths.** `PATH` and `LIST[PATH]` outputs, reverse-mapped to the submission path context
  ([RFC 0012 §Path values](0012-step-output-variables.md#path-values)), and `RawOutput` and `TaskRawParam` forms
  that read them unmapped ([The `Steps.*` scope](#the-steps-scope)).
* **Composition with task-task dependencies.** A rule that makes computed task DAGs work when a template also enables
  the separate `TASK_DEPENDENCIES` extension: [Composition with `TASK_DEPENDENCIES`](#composition-with-task_dependencies).
* **Loops.** A `<StepLoop>` entry in `steps` whose body, a group of ordinary Steps, runs once per iteration until a
  `while` or `until` condition says to stop, within a required `maxIterations`, with typed loop variables carried
  from one iteration to the next. Like `enableIf`, `while` and `until` are expressions of type `bool` written without
  `{{ }}`: [RFC 0013](0013-step-loops.md).
* **Validation.** An index of every rule this RFC adds, static and runtime: [Validation](#validation). RFCs 0012 and
  0013 have indexes of their own.

### Key concepts

**Fixed step graph, late-bound width.** The set of Steps, their names, their dependencies, and the types of their
outputs are in the template, so a validator can check every reference before submission. What may depend on a value
produced at run time is how many Tasks a Step has, the values those Tasks receive, its host requirements and its other
TEMPLATE-scope fields, whether a Step runs, and whether its Step Environments are entered. Steps never create new Steps.
A loop (RFC 0013) repeats a fixed group of Steps a late-bound number of times, within a declared bound, which is the
same kind of late binding as a Task count, and a loop with a parameter space does so once per combination.

**Output variables are control data.** An output is a small typed value that shapes the rest of the Job: a count, a
list of keys, a score, an adjacency list. Bulk data keeps flowing through files and `PATH` job parameters.

**Metrics are outputs too.** A scheduler stores and can show every Task's committed outputs, whether or not a Step
reads them, so a Step that reports measurements declares them as output variables like any other. There is one
reporting mechanism with one set of rules.

**New stages, two new states.** EXPR evaluates format strings at template validation, Job creation, and Task execution.
CONTROL_FLOW inserts a fourth stage per Step, step input binding, between Job creation and Task execution, at which the
Step's TEMPLATE-scope expressions that read `Steps.*` symbols not yet concrete are evaluated. Job outputs are evaluated
at a stage of their own, each as soon as the values it reads are concrete (see [Job outputs](#job-outputs)), and
RFC 0013 adds a loop's iteration start and iteration boundary (see
[RFC 0013 §Evaluation stages](0013-step-loops.md#evaluation-stages)). A Step waiting for step input binding is in the
`PENDING_INPUTS` state, and a Step whose `enableIf` is false ends in the `SKIPPED` state. A Step that has no `enableIf`
and reads no `Steps.*` symbol in those fields that is not concrete at Job creation never enters either state (see
[Backward compatibility](#backward-compatibility) for what else changes). Step input binding is progressive: once a
pending Step's `enableIf` is decided `true`, its Tasks become known as soon as the values its parameter space reads
exist, and its host requirements as soon as the values they read exist, so a scheduler can show and plan for them early.
None of its Tasks is dispatched until all of those fields are evaluated.

**Types first.** Every `Steps.*` symbol has a type known at template validation, derived from the producer's
declarations. EXPR's existing `unresolved[T]` placeholders type-check expressions that use them, so no second type
checker is needed.

### Evaluation stages

RFC 0005 defines three stages. CONTROL_FLOW adds step input binding, which runs, group by group, for each Step that
needs it, and job output evaluation, which runs for each job output once its inputs are concrete (see
[Template processing stages](#template-processing-stages)). RFC 0013 adds iteration start and the iteration boundary
for loops (see [RFC 0013 §Evaluation stages](0013-step-loops.md#evaluation-stages)). The diagram shows the stages of a
Step:

```
  Template            Job Creation         Step Input Binding          Task Execution
  Validation          (submit time)        (per Step, each group       (worker host)
                                           when its inputs are
                                           concrete)
  ──────────────      ──────────────       ──────────────────────      ──────────────
  Param.*:            Param.*:             Param.*:                    Param.*:
    unresolved[T]       CONCRETE             CONCRETE                    CONCRETE
  Steps.P.Output.*:   Steps.P.Output.*:    Steps.P.Output.*:           Steps.P.Output.*:
    unresolved[T]       unresolved[T]        CONCRETE                    CONCRETE
  Steps.P.TaskParam.* Steps.P.TaskParam.*  Steps.P.TaskParam.*         Steps.P.TaskParam.*
    unresolved[T]       CONCRETE if P's      CONCRETE once P's Tasks     CONCRETE
                        Tasks are known,     are known, which can be
                        else unresolved[T]   before P is bound
  Task.Param.*:       Task.Param.*:        Task.Param.*:               Task.Param.*:
    unresolved[T]       unresolved[T]        unresolved[T]               CONCRETE

  ► Type-check        ► Evaluate static    ► Decide enableIf, then     ► Evaluate all
    all exprs,          enableIf, then       evaluate each group as      remaining
    check Steps.*       each group whose     its inputs arrive: Tasks    expressions;
    references          inputs are           known, host requirements    collect onRun's
                        concrete; other      known; READY when every     output directives
                        Steps enter          group has evaluated;
                        PENDING_INPUTS       SKIPPED; or FAILED at
                                             the first error
```

### Step states

```
                 job creation
                       │
      ┌────────────────┼────────────────────┐
      ▼                ▼                    ▼
   SKIPPED      PENDING_INPUTS ──bound──► READY ──► RUNNING ──► SUCCEEDED
   (zero Tasks)        │                                      ╰► FAILED
      ▲                │  gains "Tasks known" and "host requirements known",
      │                │  in either order, as its groups' inputs arrive
      └─enableIf false─┤
                       ├──a group fails: error / cycle / cap ──► FAILED, at once
                       └──a dependency FAILED ──► (blocked; never runs, as today)
```

A `FAILED` Step can still become `SUCCEEDED` if a retry or requeue of its failed Tasks succeeds (see [Job
outputs](#job-outputs) item 4); the diagram omits that edge. A Step that failed because a materialization group failed
has no failed Tasks to retry and stays `FAILED`. A Step whose *onFailure* is `CONTINUE` is not made `FAILED` by its
Tasks' final failures. It stays `RUNNING` until each of its Tasks has succeeded or failed finally, and then ends
`SUCCEEDED`, possibly with failed Tasks. Canceling is not caught: a Task canceled before the Step ends, with the Step or
the Job, by the scheduler because the Job has failed, or by a user individually, keeps the Step from ending `SUCCEEDED`
while it stays canceled (see [Continuing after Task failures](#continuing-after-task-failures-onfailure) items 2 and 3).

`SKIPPED` and a zero-Task `SUCCEEDED` both satisfy `dependsOn`, and so does a `SUCCEEDED` Step with failed Tasks.
`FAILED` does not. A Step whose `enableIf` is absent or decided at Job creation goes directly to `SKIPPED` (if it is
`false`) or to one of the other two paths: to `READY` if every group evaluates then, and to `PENDING_INPUTS` otherwise.
A group that fails at Job creation fails Job creation. A `PENDING_INPUTS` Step stays in that state while it gains facts:
none of them makes its Tasks dispatchable before it is bound (see [Step input binding](#step-input-binding)).

A Step with no Tasks to run, because it is `SKIPPED` or its parameter space is empty, still respects its own
dependencies: the Steps that depend on it are released only once its own dependencies are satisfied. So skipping a
Step never lets work that was ordered after it run sooner than the Steps it was ordered after.

## Basic Examples

These examples use EXPR as specified in the [Expression Language](../wiki/2026-02-Expression-Language.md) and the
schema in [Specification](#specification). Application command lines (`ffmpeg`, `stylize`, `bake-node`, ...) are
illustrative.

An earlier revision of these examples was tested as far as is possible without an implementation of CONTROL_FLOW.
For each one, a proxy template replaced every `Steps.P.Output.X` and `Steps.P.TaskParam.Y` with a job parameter of
the type this RFC assigns, and dropped `outputVariables`, `enableIf`, and `dependsOnSubspace`, moving their
expressions into `let` bindings. The proxies passed `openjd check` in the openjd-rs CLI, and hand-written copies passed
`openjd run` with mock values, including empty upstream lists, the `fail(...)` paths, and a `null` output from a
skipped Step. That revision wrote outputs to a file. The examples now print `openjd_output_var:` directives instead,
and [RFC 0012 §Task metrics from a parameter sweep](0012-step-output-variables.md#task-metrics-from-a-parameter-sweep) is new; neither change has been
re-run through the proxies. Without `CONTROL_FLOW`, a directive is ordinary output, so it does not affect what the
proxies test. The proxies cannot test the CONTROL_FLOW semantics themselves (binding, skipping, collecting
directives).

| Example | Use case | Data flow | Fan-out | `enableIf` | Task DAG | Fan-in |
|---|---|---|---|---|---|---|
| [Video frame count](#video-frame-count) | U1 | ✔ | ✔ | | | |
| [S3 prefix fan-out with a manifest](#s3-prefix-fan-out-with-a-manifest) | U3 | ✔ | ✔ | | | ✔ |
| [Task metrics from a parameter sweep](0012-step-output-variables.md#task-metrics-from-a-parameter-sweep) (in RFC 0012) | U16 | (no consumer) | | | | |
| [Parameter sweep, then run the winner](#parameter-sweep-then-run-the-winner) (with job outputs) | U4 + U3 + U18 | ✔ | ✔ | | | ✔ |
| [Scene-graph DAG](#scene-graph-dag) | U2 | ✔ | ✔ | | ✔ (`TASK_DEPENDENCIES`) | |
| [Render, quality check, and optional steps](#render-quality-check-and-optional-steps) | U5 + dynamic | ✔ | ✔ (may be empty) | ✔ static and dynamic | | |
| [Fan-out that tolerates failed Tasks](#fan-out-that-tolerates-failed-tasks) | U19 | ✔ | ✔ (from `TaskFailed`) | | | ✔ |

### Video frame count

Discussion #111, Example 1. The submitter doesn't know the frame count; the first Step finds it, and the second Step
runs one Task per frame.

```yaml
specificationVersion: jobtemplate-2023-09
extensions: [EXPR, ENV_PARAMS, CONTROL_FLOW, FEATURE_BUNDLE_1]
name: "Stylize {{path(RawParam.InputVideo).name}}"
parameterDefinitions:
  - name: InputVideo
    type: PATH
    objectType: FILE
    dataFlow: IN
  - name: WorkDir
    type: PATH
    objectType: DIRECTORY
    dataFlow: OUT
  - name: OutputVideo
    type: PATH
    objectType: FILE
    dataFlow: OUT
steps:
  - name: VideoToFrames
    outputVariables:
      - name: FrameCount
        type: INT
        minValue: 1
        maxValue: 200000
      - name: FrameRate
        type: STRING
    bash:
      script: |
        set -euo pipefail
        frames={{repr_sh(Param.WorkDir / 'frames')}}
        mkdir -p "$frames"
        ffmpeg -nostdin -i {{repr_sh(Param.InputVideo)}} "$frames/in_%06d.png"
        count=$(find "$frames" -name 'in_*.png' | wc -l)
        rate=$(ffprobe -v error -select_streams v:0 -show_entries stream=r_frame_rate \
                 -of default=noprint_wrappers=1:nokey=1 {{repr_sh(Param.InputVideo)}})
        echo "openjd_output_var: FrameCount=$count"
        echo "openjd_output_var: FrameRate=\"$rate\""

  - name: StylizeFrame
    dependencies:
      - dependsOn: VideoToFrames
    parameterSpace:
      taskParameterDefinitions:
        - name: Frame
          type: INT
          range: "1-{{Steps.VideoToFrames.Output.FrameCount}}"
    bash:
      script: |
        stylize --in {{repr_sh((Param.WorkDir / 'frames' / 'in_%06d.png').with_number(Task.Param.Frame))}} \
                --out {{repr_sh((Param.WorkDir / 'frames' / 'out_%06d.png').with_number(Task.Param.Frame))}}

  - name: FramesToVideo
    dependencies:
      - dependsOn: VideoToFrames
      - dependsOn: StylizeFrame
    bash:
      script: |
        ffmpeg -nostdin -framerate {{repr_sh(Steps.VideoToFrames.Output.FrameRate)}} \
               -i {{repr_sh(Param.WorkDir / 'frames' / 'out_%06d.png')}} {{repr_sh(Param.OutputVideo)}}
```

* `StylizeFrame` is in `PENDING_INPUTS` until `VideoToFrames` succeeds. `minValue: 1` makes an empty video fail
  `VideoToFrames` itself. Without it, an empty video would produce the range string `"1-0"` downstream, which is
  not empty: under §3.4.1.1.1 it is `[1]`.
* `FramesToVideo` uses `FrameRate` only in its script, which is evaluated on the worker host, so it never enters
  `PENDING_INPUTS`. It still lists `VideoToFrames` directly, because only direct dependents may read a Step's
  outputs, even though `StylizeFrame` already orders it after.

The scheduler's view of the Job over time:

```
VideoToFrames   READY ─► RUNNING ─► SUCCEEDED (FrameCount=1440, FrameRate="24000/1001")
StylizeFrame    PENDING_INPUTS ─────────────► binding: range "1-1440" ─► READY (1440 Tasks) ─► ... ─► SUCCEEDED
FramesToVideo   READY (gated on both dependencies) ──────────────────────────────────────────────► RUNNING ─► ...
```

### S3 prefix fan-out with a manifest

One discovery Task lists the objects under an S3 prefix, one Task per object transcodes it, and a final Task writes
a manifest. Today this needs a pre-submission script, which job bundle submitters can't run.

```yaml
specificationVersion: jobtemplate-2023-09
extensions: [EXPR, ENV_PARAMS, CONTROL_FLOW, FEATURE_BUNDLE_1]
name: "Transcode s3://{{Param.Bucket}}/{{Param.Prefix}}"
parameterDefinitions:
  - name: Bucket
    type: STRING
  - name: Prefix
    type: STRING
  - name: OutputPrefix
    type: STRING
steps:
  - name: Discover
    outputVariables:
      - name: Keys
        type: LIST[STRING]
        maxLength: 5000        # Discover fails if the prefix holds more .mov objects
    python:
      script: |
        import boto3, json
        keys = []
        pages = boto3.client("s3").get_paginator("list_objects_v2").paginate(
            Bucket={{repr_py(Param.Bucket)}}, Prefix={{repr_py(Param.Prefix)}})
        for page in pages:
            keys += [o["Key"] for o in page.get("Contents", []) if o["Key"].endswith(".mov")]
        # 5000 keys can exceed one stdout line, so write the value to a file and name it.
        with open("keys.json", "w", encoding="utf-8") as f:
            json.dump(keys, f)
        print("openjd_output_var: Keys=@keys.json", flush=True)

  - name: Transcode
    dependencies:
      - dependsOn: Discover
    parameterSpace:
      taskParameterDefinitions:
        - name: Key
          type: STRING
          range: "{{Steps.Discover.Output.Keys}}"    # zero tasks if nothing matched
    outputVariables:
      - name: OutputBytes
        type: INT
        minValue: 0
    python:
      let:
        - out_key = Param.OutputPrefix + '/' + path(Task.Param.Key).stem + '.mp4'
      script: |
        import boto3, subprocess
        s3 = boto3.client("s3")
        s3.download_file({{repr_py(Param.Bucket)}}, {{repr_py(Task.Param.Key)}}, "in.mov")
        subprocess.run(["ffmpeg", "-nostdin", "-i", "in.mov", "out.mp4"], check=True)
        s3.upload_file("out.mp4", {{repr_py(Param.Bucket)}}, {{repr_py(out_key)}})
        size = s3.head_object(Bucket={{repr_py(Param.Bucket)}}, Key={{repr_py(out_key)}})["ContentLength"]
        print(f"openjd_output_var: OutputBytes={size}")

  - name: Manifest
    dependencies:
      - dependsOn: Transcode
    let:
      - keys = Steps.Transcode.TaskParam.Key
      - sizes = Steps.Transcode.Output.OutputBytes
    python:
      script: |
        import boto3, json
        manifest = {"inputs": {{repr_py(keys)}}, "outputBytes": {{repr_py(sizes)}},
                    "totalBytes": {{sum(sizes)}}}
        boto3.client("s3").put_object(Bucket={{repr_py(Param.Bucket)}},
                                      Key={{repr_py(Param.OutputPrefix + '/manifest.json')}},
                                      Body=json.dumps(manifest))
```

* `Manifest` gets the keys from `Steps.Transcode.TaskParam.Key`, which is aligned element-for-element with
  `Steps.Transcode.Output.OutputBytes`, so it needs no dependency on `Discover`.
* If the prefix holds no `.mov` objects, `Transcode` is a zero-Task success and `Manifest` writes an empty manifest
  with `totalBytes` 0.
* `Discover` writes `keys.json` in the Session's Working Directory, where an Action starts, and names it relative
  to that directory. The runtime reads the file as soon as it reads the directive, so the file must be complete and
  closed first. A short list could be printed inline instead: `print("openjd_output_var: Keys=" + json.dumps(keys))`.

### Parameter sweep, then run the winner

27 configurations × 10 benchmark episodes report two metrics each. The Job picks the most accurate configuration that
runs fast enough and then runs it on every video under an S3 prefix. Its job outputs report results back to the
caller as they become available.

```yaml
specificationVersion: jobtemplate-2023-09
extensions: [EXPR, ENV_PARAMS, CONTROL_FLOW, FEATURE_BUNDLE_1]
name: Hand-tracking sweep and full run
parameterDefinitions:
  - name: BenchmarkDir
    type: PATH
    objectType: DIRECTORY
    dataFlow: IN
  - name: EpisodeCount
    type: INT
    default: 10
    minValue: 1
  - name: MinFps
    type: FLOAT
    default: 20
  - name: DatasetBucket
    type: STRING
  - name: DatasetPrefix
    type: STRING
  - name: OutputDir
    type: PATH
    objectType: DIRECTORY
    dataFlow: OUT
jobOutputDefinitions:
  - name: VideoCount
    type: INT
    value: "{{len(Steps.Discover.Output.Videos)}}"            # available when Discover succeeds
  - name: BestSingleTaskErrorMm
    type: FLOAT
    unit: mm
    value: "{{min(Steps.Sweep.Output.mpjpe_mm)}}"             # available when the whole sweep succeeds
  - name: ResultDirs
    type: LIST[PATH]
    objectType: DIRECTORY
    value: "{{Steps.RunWinner.RawOutput.ResultDir}}"          # submission-context paths, one per video
steps:
  - name: Sweep
    parameterSpace:
      taskParameterDefinitions:
        - name: Window
          type: INT
          range: [8, 16, 32]
        - name: Overlap
          type: FLOAT
          range: [0.25, 0.5, 0.75]
        - name: DetConf
          type: FLOAT
          range: [0.3, 0.5, 0.7]
        - name: Episode
          type: INT
          range: "0-{{Param.EpisodeCount - 1}}"
      combination: "Window * Overlap * DetConf * Episode"   # Episode varies fastest
    outputVariables:
      - name: mpjpe_mm
        type: FLOAT
        minValue: 0
      - name: fps
        type: FLOAT
        minValue: 0
    python:
      script: |
        from handtrack import benchmark
        score = benchmark({{repr_py(Param.BenchmarkDir)}}, episode={{Task.Param.Episode}},
                          window={{Task.Param.Window}}, overlap={{Task.Param.Overlap}},
                          det_conf={{Task.Param.DetConf}})
        print(f"openjd_output_var: mpjpe_mm={score.mpjpe_mm}")
        print(f"openjd_output_var: fps={score.fps}")

  - name: Discover
    outputVariables:
      - name: Videos
        type: LIST[STRING]
        minLength: 1
        maxLength: 2000
    python:
      script: |
        import boto3, json
        pages = boto3.client("s3").get_paginator("list_objects_v2").paginate(
            Bucket={{repr_py(Param.DatasetBucket)}}, Prefix={{repr_py(Param.DatasetPrefix)}})
        keys = [o["Key"] for p in pages for o in p.get("Contents", []) if o["Key"].endswith(".mp4")]
        with open("videos.json", "w", encoding="utf-8") as f:
            json.dump(keys, f)
        print("openjd_output_var: Videos=@videos.json", flush=True)

  - name: RunWinner
    dependencies:
      - dependsOn: Sweep
      - dependsOn: Discover
    let:
      - n = Param.EpisodeCount
      - err = Steps.Sweep.Output.mpjpe_mm
      - rate = Steps.Sweep.Output.fps
      - configs = range(len(err) // n)
      - mean_err = [sum(err[c * n:(c + 1) * n]) / n for c in configs]
      - mean_fps = [sum(rate[c * n:(c + 1) * n]) / n for c in configs]
      - fast = [c for c in configs if mean_fps[c] >= Param.MinFps]
      - ok = fast if len(fast) > 0 else fail("No configuration reached MinFps")
      - best_err = min([mean_err[c] for c in ok])
      - first_task = [c for c in ok if mean_err[c] == best_err][0] * n
      - window = Steps.Sweep.TaskParam.Window[first_task]
      - overlap = Steps.Sweep.TaskParam.Overlap[first_task]
      - det_conf = Steps.Sweep.TaskParam.DetConf[first_task]
    parameterSpace:
      taskParameterDefinitions:
        - name: Video
          type: STRING
          range: "{{Steps.Discover.Output.Videos}}"
    outputVariables:
      - name: ResultDir
        type: PATH
        objectType: DIRECTORY
    python:
      script: |
        import json
        from handtrack import track_s3_video
        result_dir = track_s3_video({{repr_py(Param.DatasetBucket)}}, {{repr_py(Task.Param.Video)}},
                                    window={{window}}, overlap={{overlap}}, det_conf={{det_conf}},
                                    out_dir={{repr_py(Param.OutputDir)}})
        print("openjd_output_var: ResultDir=" + json.dumps(str(result_dir)))
```

* `Sweep` and `Discover` don't depend on each other and run in parallel.
* The per-configuration means rely on the defined iteration order: with `Episode` last in `combination`, the Tasks of
  configuration `c` occupy indices `c*n` to `c*n + n - 1` of every `Steps.Sweep.*` list. This index arithmetic is the
  clearest readability cost of the design; see [Open Questions](#open-questions) item 4.
* If no configuration is fast enough, `RunWinner` fails at binding with the `fail(...)` message and runs no Tasks.
* `ResultDir` is an absolute path on the worker, under `Param.OutputDir` with the worker's path mapping applied. The
  runtime maps it back to the submission path context before storing it, so `ResultDirs` names the directories as the
  submitter sees them: given the farm's path mapping rule for `P:\`, a Windows workstation that submitted with
  `OutputDir` set to `P:\results` gets `P:\results\...` paths even though the Tasks ran on Linux (see [RFC 0012 §Path values](0012-step-output-variables.md#path-values)).
* The job outputs appear one at a time: `VideoCount` when `Discover` succeeds, `BestSingleTaskErrorMm` (the lowest error of any
  one Task, not the winner's mean) when the sweep does, and `ResultDirs` when `RunWinner` does. If any of them failed to evaluate, the Job would fail at that point. Reporting the winning configuration itself as a
  job output would need `RunWinner` to report it as an output variable, because a job output can't read a Step's
  `let`.
* The `Sweep` Step alone is useful: a scheduler can show all 270 Tasks' `mpjpe_mm` and `fps` with no consumer (see
  [RFC 0012 §Task metrics from a parameter sweep](0012-step-output-variables.md#task-metrics-from-a-parameter-sweep)).

### Scene-graph DAG

Discussion #111, Example 2: an analysis Step computes both the number of Tasks and the edges between them. This
example also needs the separate `TASK_DEPENDENCIES` extension, whose `dependsOnSubspace` syntax is sketched from #82
and is not specified by this RFC.

```yaml
specificationVersion: jobtemplate-2023-09
extensions: [EXPR, ENV_PARAMS, CONTROL_FLOW, TASK_DEPENDENCIES, FEATURE_BUNDLE_1]
name: "Bake lighting for {{path(RawParam.Scene).stem}}"
parameterDefinitions:
  - name: Scene
    type: PATH
    objectType: FILE
    dataFlow: IN
  - name: BakeDir
    type: PATH
    objectType: DIRECTORY
    dataFlow: OUT
steps:
  - name: AnalyzeSceneGraph
    outputVariables:
      - name: Children
        type: LIST[LIST[INT]]
        maxLength: 10000
        description: Children[i] lists the nodes whose bakes node i consumes.
      - name: NodeNames
        type: LIST[STRING]
        maxLength: 10000
    python:
      script: |
        import json
        from scenetools import load_graph
        g = load_graph({{repr_py(Param.Scene)}})
        for name, value in [("Children", [n.child_indices for n in g.nodes]),
                            ("NodeNames", [n.name for n in g.nodes])]:
            with open(f"{name}.json", "w", encoding="utf-8") as f:
                json.dump(value, f)
            print(f"openjd_output_var: {name}=@{name}.json", flush=True)

  - name: BakeNode
    dependencies:
      - dependsOn: AnalyzeSceneGraph
      - dependsOn: BakeNode
        dependsOnSubspace:
          - name: Node
            range: "{{Steps.AnalyzeSceneGraph.Output.Children[Task.Param.Node]}}"
    let:
      - children = Steps.AnalyzeSceneGraph.Output.Children
      - names = Steps.AnalyzeSceneGraph.Output.NodeNames
      - node_count = len(children) if len(children) == len(names) else fail("Children and NodeNames differ in length")
    parameterSpace:
      taskParameterDefinitions:
        - name: Node
          type: INT
          range: "{{range(node_count)}}"
    bash:
      script: |
        bake-node --scene {{repr_sh(Param.Scene)}} --node {{repr_sh(names[Task.Param.Node])}} \
          {{repr_sh(flatten([['--input', string(Param.BakeDir / (names[c] + '.bake'))] for c in children[Task.Param.Node]]))}} \
          --out {{repr_sh(Param.BakeDir / (names[Task.Param.Node] + '.bake'))}}

  - name: AssembleLightmaps
    dependencies:
      - dependsOn: BakeNode
    bash:
      script: |
        assemble-lightmaps {{repr_sh(Param.BakeDir)}}
```

* The subspace range is evaluated once per `BakeNode` Task with `Task.Param.Node` bound to that Task. Leaf nodes have
  `[]` children and wait only on `AnalyzeSceneGraph`.
* When `AnalyzeSceneGraph` succeeds, the scheduler evaluates `node_count` and materializes that many Tasks, so
  `BakeNode`'s Tasks are known. It then evaluates every Task's subspace and checks the resulting graph for cycles
  and out-of-range indices. A cyclic scene graph fails `BakeNode` at once, before any bake runs, with the cycle in
  the message.
* `AnalyzeSceneGraph` is listed as a plain dependency. A `dependsOnSubspace` edge doesn't count as the direct
  dependency that reading `Steps.AnalyzeSceneGraph.*` requires, because it lets Tasks start before every upstream
  Task has finished.

### Render, quality check, and optional steps

A static `enableIf` from a `BOOL` parameter, a dynamic `enableIf` from an upstream metric, an output of a conditional
producer, and a fan-out that is usually empty.

```yaml
specificationVersion: jobtemplate-2023-09
extensions: [EXPR, ENV_PARAMS, CONTROL_FLOW, FEATURE_BUNDLE_1]
name: "Render {{path(RawParam.SceneFile).stem}}"
parameterDefinitions:
  - name: SceneFile
    type: PATH
    objectType: FILE
    dataFlow: IN
  - name: Frames
    type: RANGE_EXPR
    default: "1-240"
  - name: OutputPattern
    type: PATH
    objectType: FILE
    dataFlow: OUT
    default: "out/beauty_####.exr"
  - name: NoiseThreshold
    type: FLOAT
    default: 0.02
  - name: EncodeVideo
    type: BOOL
    default: true
  - name: OutputVideo
    type: PATH
    objectType: FILE
    dataFlow: OUT
    default: "out/beauty.mp4"
steps:
  - name: Render
    parameterSpace:
      taskParameterDefinitions:
        - name: Frame
          type: INT
          range: "{{Param.Frames}}"
    bash:
      script: |
        render --scene {{repr_sh(Param.SceneFile)}} --frame {{Task.Param.Frame}} \
               --out {{repr_sh(Param.OutputPattern.with_number(Task.Param.Frame))}}

  - name: QualityCheck
    dependencies:
      - dependsOn: Render
    outputVariables:
      - name: BadFrames
        type: LIST[INT]
      - name: MeanNoise
        type: FLOAT
        minValue: 0
    python:
      script: |
        import json
        from qc import check_frames
        report = check_frames({{repr_py(Param.OutputPattern)}}, {{repr_py(list(Param.Frames))}})
        print("openjd_output_var: BadFrames=" + json.dumps(report.bad_frames))
        print(f"openjd_output_var: MeanNoise={report.mean_noise}")

  - name: Rerender
    dependencies:
      - dependsOn: QualityCheck
    parameterSpace:
      taskParameterDefinitions:
        - name: Frame
          type: INT
          range: "{{Steps.QualityCheck.Output.BadFrames}}"   # usually empty: zero tasks
    bash:
      script: |
        render --scene {{repr_sh(Param.SceneFile)}} --frame {{Task.Param.Frame}} --safe-mode \
               --out {{repr_sh(Param.OutputPattern.with_number(Task.Param.Frame))}}

  - name: Denoise
    dependencies:
      - dependsOn: QualityCheck
      - dependsOn: Rerender
    enableIf: "Steps.QualityCheck.Output.MeanNoise > Param.NoiseThreshold"   # decided at binding
    parameterSpace:
      taskParameterDefinitions:
        - name: Frame
          type: INT
          range: "{{Param.Frames}}"
    bash:
      script: |
        denoise --in-place {{repr_sh(Param.OutputPattern.with_number(Task.Param.Frame))}}

  - name: EncodeVideo
    dependencies:
      - dependsOn: Rerender
      - dependsOn: Denoise          # satisfied whether Denoise ran or was skipped
    enableIf: "Param.EncodeVideo"   # decided at job creation
    outputVariables:
      - name: VideoBytes
        type: INT
    bash:
      script: |
        set -euo pipefail
        ffmpeg -nostdin -start_number {{min(Param.Frames)}} -i {{repr_sh(Param.OutputPattern)}} \
               {{repr_sh(Param.OutputVideo)}}
        echo "openjd_output_var: VideoBytes=$(stat -c %s {{repr_sh(Param.OutputVideo)}})"

  - name: Publish
    dependencies:
      - dependsOn: EncodeVideo
    let:
      - video_bytes = Steps.EncodeVideo.Output.VideoBytes    # int?, because EncodeVideo has enableIf
      - summary = 'video of ' + string(video_bytes) + ' bytes' if video_bytes != null else 'frames only'
    bash:
      script: |
        publish --pattern {{repr_sh(Param.OutputPattern)}} --note {{repr_sh(summary)}}
```

* With `EncodeVideo: false`, the `EncodeVideo` Step is `SKIPPED` at Job creation and `Publish` still runs with
  `video_bytes = null`, so its note reads `frames only`. Without the null check, `string(video_bytes)` gives the text
  `null`, and arithmetic such as `video_bytes + 1` passes validation but fails Job creation: `Publish` has no
  `enableIf`, and its `let` reads only `EncodeVideo`'s output, which is concrete once that Step is skipped, so its
  remaining group, which uses every `let` binding, is evaluated at Job creation (see
  [When groups are evaluated](#when-groups-are-evaluated)). (The `summary` text avoids `': '`, which would turn the
  `let` item into a YAML mapping.)
* `Denoise` binds when `QualityCheck` succeeds and is skipped if the noise is under the threshold. Its `Rerender`
  dependency still gates its Tasks. Its range reads only `Param.Frames`, but nothing of a Step is evaluated before
  its `enableIf` is decided, so its 240 Tasks are known only once `QualityCheck` has succeeded.
* `Rerender` with `BadFrames = []` is a zero-Task success, so the common clean render costs nothing.

### Fan-out that tolerates failed Tasks

A fan-out whose Tasks may fail for reasons the template can't prevent, such as a bad shard of input data or a host that
is lost, where the rest of the Job should go on with the Tasks that succeeded and handle the failed ones in a later
Step. This example was not among those run through the proxies above.

```yaml
specificationVersion: jobtemplate-2023-09
extensions: [EXPR, ENV_PARAMS, CONTROL_FLOW, FEATURE_BUNDLE_1]
name: "Train on {{RawParam.Dataset}}"
parameterDefinitions:
  - name: Dataset
    type: STRING
steps:
  - name: Split
    outputVariables:
      - name: Shards
        type: INT
        minValue: 1
        maxValue: 100
    bash:
      script: |
        echo "openjd_output_var: Shards=$(count-shards {{repr_sh(Param.Dataset)}})"

  - name: Train
    dependencies:
      - dependsOn: Split
    onFailure: CONTINUE              # a Task's final failure doesn't fail the Step
    parameterSpace:
      taskParameterDefinitions:
        - name: Shard
          type: INT
          range: "{{range(Steps.Split.Output.Shards)}}"
    outputVariables:
      - name: Loss
        type: FLOAT
    bash:
      script: |
        set -euo pipefail
        loss=$(train {{repr_sh(Param.Dataset)}} --shard {{Task.Param.Shard}})
        echo "openjd_output_var: Loss=$loss"

  - name: RecordFailures
    dependencies:
      - dependsOn: Train
    parameterSpace:
      taskParameterDefinitions:
        - name: Shard
          type: INT
          # One Task per failed shard; zero Tasks if none failed.
          range: "{{[Steps.Train.TaskParam.Shard[i] for i in range(len(Steps.Train.TaskFailed)) if Steps.Train.TaskFailed[i]]}}"
    bash:
      script: |
        record-failure {{repr_sh(Param.Dataset)}} --shard {{Task.Param.Shard}}

  - name: Merge
    dependencies:
      - dependsOn: Train
      - dependsOn: RecordFailures
    let:
      - failed = len([f for f in Steps.Train.TaskFailed if f])
    bash:
      script: |
        merge {{repr_sh(Param.Dataset)}} --failed-shards {{failed}}
```

* With 8 shards, if shard 3 still fails once the scheduler stops retrying it, `Train` runs its other 7 Tasks and ends
  `SUCCEEDED`, with the Task for shard 3 shown as failed. `Steps.Train.TaskFailed` is `[false, false, false, true,
  false, false, false, false]`, so `RecordFailures` has one Task, for shard 3, and `Merge` runs with `failed = 1`. The
  Job succeeds.
* `Steps.Train.Output.Loss` is `null` if any Task of `Train` failed finally, as a skipped Step's outputs are, so it is
  typed `list[float]?`. A consumer that reduces it guards: `min(Steps.Train.Output.Loss) if not
  any(Steps.Train.TaskFailed) else null`.
* Without `onFailure: CONTINUE`, the template is rejected, because it reads `TaskFailed`. A template like it that
  doesn't read `TaskFailed` fails `Train` at its first final Task failure, and the Steps after it never run.
* A compiler from Metaflow flows to OpenJD can map a step with Metaflow's `@catch` this way: the caught step becomes a
  Step like `Train`, and a Step like `RecordFailures` runs Metaflow's fallback for each failed split, so that Metaflow's
  datastore records the failure as Metaflow's own runtime would. Every Step after the caught step depends on both.

## Motivation

An Open Job Description Job is created from a template and Job Parameter values, and every Step's Tasks are known at
that moment. Discussion #22 defended this immutability: it lets a scheduler show the whole Job, estimate when it will
finish, and tell a healthy Job from a stuck one. It also asked that "specific dynamic job structures" be added through
RFCs rather than by opening the Job to arbitrary mutation. This RFC is that addition for the cases the community has
asked for.

The cases share a shape. A Job's first Step discovers something, and the rest of the Job depends on what it found:

* How many frames does this video have? (#111, Example 1)
* Which objects are under this S3 prefix? (crowecawcaw, #111)
* What does this scene graph look like? (#111, Example 2)
* Which of these 27 configurations scored best? (folouiseAWS, #111)
* Is the render noisy enough to need denoising? (#111 introduction, #81)

None of these is known to the person submitting the Job, and some can't be computed on the submitter's machine at all
because the input lives on the farm or in a bucket the workstation can't reach.

### Use cases

| ID | Use case | Source | Unknown at submission | Covered by |
|---|---|---|---|---|
| U1 | **Video frame count.** Extract frames, process one Task per frame, re-encode. | #111 Ex. 1 | Task count of the middle Step | Outputs, dynamic ranges |
| U2 | **Scene-graph DAG.** Analyze a 3D scene into a DAG for lightmap baking, GI, or spatial partitioning; leaves run in parallel and parents wait for their children. | #111 Ex. 2 | Task count and the edges between Tasks | Outputs, dynamic ranges, and `TASK_DEPENDENCIES` |
| U3 | **S3-prefix fan-out.** List the objects under a prefix and process each in its own Task. Today this is a pre-submission script, which blocks use of the job bundle submitter. | crowecawcaw, #111 | Task count and `STRING` Task parameter values | Outputs, dynamic ranges, fan-in |
| U4 | **Parameter sweep, then run the winner.** 27 configurations × 10 episodes = 270 Tasks, each reporting accuracy and speed metrics; pick the best and run it on the full dataset in the same Job. | folouiseAWS, #111 | Which configuration the final Step uses | Outputs, `Steps.*.TaskParam`, fan-in |
| U5 | **Optional Step from a `BOOL` parameter**, such as skipping a video encode. | #81, issue #80 | Nothing | Static `enableIf` |
| U6 | **Optional Environment** gated by a parameter. | #81 | Nothing | RFC 0010's *enableIf* on `<Environment>` (`ENV_PARAMS`) |
| U7 | **CPU-only vs. GPU host requirements** chosen by a parameter. | #81 | Nothing | Already expressible with EXPR (see [Future Work](#future-work)) |
| U8–U14 | **Static task-task dependencies**: export→render per frame, simulation chains, temporal offsets, static DAGs, fan-in by frame. | #82, #79 | Nothing | `TASK_DEPENDENCIES` (separate extension) |
| U15 | **Fully dynamic work items** such as Houdini PDG. | #22 | Number and shape of the work | Out of scope |
| U16 | **Task metrics.** Each Task reports measurements (error, coverage, frames per second, render time, peak memory) that a scheduler shows as sortable columns beside the Task's parameters. | folouiseAWS, #111; a `TASK_METRICS` extension that was considered | Nothing; the values are the result | Outputs with no consumer, `unit`, `collect` |
| U17 | **Loop until done.** Repeat a group of Steps until a condition holds, each repetition's work computed from what the one before it found: render, check, and re-render the frames that failed until the check passes; refine until converged; list S3 one page at a time with a continuation token. | Discussion of this draft: a group of Steps repeated until a condition holds | How many times the group runs, and what each repetition does | Loops, [RFC 0013](0013-step-loops.md) |
| U18 | **Job outputs.** Report a Job's results back to its caller as typed values: the winning configuration of a sweep, the number of items processed, the directories that hold the results. A caller reads them as it supplies job parameters, and a user interface shows each as soon as it is known. | Discussion of this draft | The values, until the Steps they come from run | `jobOutputDefinitions`, `PATH` reverse mapping |
| U19 | **Tolerating failed Tasks.** Fan out over items, some of which may fail for reasons the template can't prevent (bad input, a lost host, a timeout), and go on with the items that succeeded, handling the failed ones in a later Step. Metaflow's `@catch` is this for one step. | Compiling Metaflow flows to OpenJD Jobs | Which Tasks fail | `onFailure: CONTINUE`, `Steps.*.TaskFailed` |

U1–U4 need a value from a running Task and are the core of this RFC. U5 needs no run-time data, but its hard questions
(what happens to a disabled Step's outputs and dependents) are data-flow questions, so they are answered here too. U6 is
covered by RFC 0010, which defines *enableIf* on every `<Environment>`; this RFC extends it so that a Step Environment's
*enableIf* can read the outputs of the Step's dependencies (see [`<Environment>`](#environment)). U8–U14 need per-Task
scheduling and nothing else from this RFC; they belong to a separate extension (see [Task-task dependencies are a
separate extension](#8-task-task-dependencies-are-a-separate-extension)). U15 is the territory of the standalone
StepTemplate mechanism discussed in #22, and CONTROL_FLOW does not replace it.

U4 also shows that outputs are useful with no consumer at all, which is U16. A scheduler or UI that shows each
Task's metrics next to its parameters replaces the workarounds users reach for today. A separate `TASK_METRICS`
extension with its own `openjd_metric:` directive was considered for U16; this RFC covers it with output variables
instead (see [RFC 0012 Design Choice 3](0012-step-output-variables.md#3-task-metrics-are-output-variables)).

U17 needs everything this RFC adds, and one thing more: a group of Steps that runs again, with inputs computed
from its own previous run, until a condition holds. Under this RFC alone it can only be written by unrolling the loop
into a fixed number of copies of the Steps, chained with *enableIf*. [RFC 0013](0013-step-loops.md) adds loops for
it.

U18 is the Job-level counterpart of U16. Today a caller learns a Job's results only from files at agreed-upon
locations, and a downstream system has to know the Job's internals to find them. A job output names each result, its
type, and for a `PATH`, where it is in the caller's own filesystem.

U19 needs a failure that satisfies `dependsOn`. Without one, a Task that fails after every retry fails its Step, and
every Step that depends on it is blocked, even where the rest of the work could use the Tasks that succeeded. A Task can
catch an error in its own code, but not a failure that ends the Task: an Action's `timeout`, a lost host, or an
Environment that fails to enter.

### Workarounds in use today

* **A pre-submission script** discovers the inputs and generates the template. It requires the submitter to be able
  to reach the data and to run code at submission, which job bundle submitters and web UIs can't do, and the template
  that reaches the scheduler no longer describes how it was made.
* **A Task that calls the farm's submit command** to add work. It isn't portable across schedulers, and the scheduler
  can't show the Job's shape until it happens.
* **Files and conventions**: each Task writes a file, and an aggregation Step reads them; or numbers are packed into
  `openjd_status` messages; or results go to an external tracker. None of these is visible to the scheduler or to
  tooling, and none can change how many Tasks a later Step has.

### Why now

EXPR (RFCs 0005–0007) supplies nearly everything this RFC needs: a type system with lists, nested lists, and optional
types; progressive evaluation with `unresolved[T]` placeholders, which type-checks an expression whose inputs are not
known yet; symbol collection for data-flow analysis; list-valued parameter ranges; and a function library with the
reductions (`min`, `max`, `sum`, `len`, `sorted`, comprehensions) that fan-in needs. What is missing is a way for a
Task to produce a value, a symbol to read it by, and a stage at which to evaluate expressions that depend on it.

### Backward compatibility

This RFC is additive and gated by the `CONTROL_FLOW` extension name declared under RFC 0002:

* `CONTROL_FLOW` requires `ENV_PARAMS` and `EXPR`. A template that lists `CONTROL_FLOW` must also list both, and a
  scheduler or validator must reject one that does not.
* No existing field changes meaning in a template that doesn't list `CONTROL_FLOW`. A scheduler that does not
  implement `CONTROL_FLOW` rejects a template that lists it, so a Job is never run with its outputs or conditions
  silently ignored.
* Listing `CONTROL_FLOW` requires listing `ENV_PARAMS`, which changes a few rules for the Job Template's own content
  (see [Design Choice 13](#13-control_flow-requires-env_params)).
* Within a template that lists `CONTROL_FLOW`, three existing rules are relaxed: a Task parameter range given as an
  expression may evaluate to an empty list (see [Empty parameter spaces](#empty-parameter-spaces)); the 1024-element
  maximum of a range list applies only to its items as written, not to the values they evaluate to (see [Range
  length](#range-length)); and the TEMPLATE-scope format strings of a Step Environment whose *enableIf* is `false` are
  not evaluated, where RFC 0010 resolves and checks them whether or not it is disabled (see
  [`<Environment>`](#environment) item 4).
* One existing rule is changed: which errors template validation reports in a Step not known to be enabled, a Step
  Environment that may be disabled, a loop body that may not run, or a non-literal `default` that such a Step may take
  and no Step known to be enabled is known to take ([Validation](#validation) item 10, in place of a sentence of RFC
  0010's Template Schemas §7.4 and an exception to its §7.6 rule 6, and [`<Environment>`](#environment) item 3 for RFC
  0010's own checks).
* One existing rule is tightened: in a Job that lists `CONTROL_FLOW`, a line beginning `openjd_output_var:` that an
  action of the Job Template prints is a directive, and one printed where no output can be reported, such as by the
  `onRun` of a Step that declares no outputs, fails the action, where it was ordinary output before (see [RFC 0012
  §Output emission](0012-step-output-variables.md#output-emission)).
* A Step outside a loop's body that declares no outputs, has no `enableIf`, has no `onFailure: CONTINUE`, and reads no
  `Steps.*` symbols behaves exactly as it does with `ENV_PARAMS` and `EXPR` alone, except for the rules above. For a
  Step with `onFailure: CONTINUE`, a final failure of one of its Tasks doesn't fail the Step (see [Continuing after Task
  failures](#continuing-after-task-failures-onfailure)).

## Technical Requirements

1. **Backward compatibility.** Existing templates behave exactly as they do today. A template that lists `CONTROL_FLOW`
   but doesn't use a given feature behaves as it does with `ENV_PARAMS` and `EXPR` alone, except for the relaxed,
   changed and tightened rules that [Backward compatibility](#backward-compatibility) lists. Listing `CONTROL_FLOW`
   requires `ENV_PARAMS`, whose rules change a few things about the Job Template's own content, as [Design Choice
   13](#13-control_flow-requires-env_params) says.
2. **Opt-in activation.** Every new field and symbol is available only when `CONTROL_FLOW` is listed in
   `extensions`, and `CONTROL_FLOW` requires `ENV_PARAMS` and `EXPR`.
3. **Fixed step graph.** The Steps of a Job, their names, their dependencies, and their output types are determined by
   the template and are the same for every Job created from it, whatever the parameter values or run-time data. A
   loop's body Steps are Steps of the template; how many times a loop instantiates them is late-bound, as a Task
   count is, within its declared bound (RFC 0013).
4. **Fail fast where possible.** Every reference to an output, every expression that uses one, and every type error
   in those expressions is detected at template validation, before submission. Only the values themselves, and the
   checks that depend on them, are deferred.
5. **Fail at the cause.** A value that violates its declared type or constraints fails the Task that produced it, not
   a consumer that reads it later. A consumer whose expressions fail on valid values fails before any of its Tasks
   runs.
6. **Deterministic results.** The value a consumer sees does not depend on the order in which the producer's Tasks ran
   or finished. A Job run twice on the same data has the same structure. Under *onFailure* `CONTINUE`, which Tasks fail
   can also depend on causes outside the data and on the scheduler's retries. `TaskFailed` reports which did, so a Step
   that fans out over it can have a different Task count from run to run (see [Design Choice
   14](#14-a-step-may-continue-after-its-tasks-fail)).
7. **Bounded.** Output values have a size limit with a guaranteed minimum, a computed parameter space can be bounded
   by a scheduler limit, and reductions are evaluated under EXPR's existing memory and operation limits.
8. **Strict emission.** An output value is set only by a directive that names a declared output and is well formed
   and well typed. Anything else that looks like a directive fails the Task rather than being ignored, truncated, or
   silently overriding a value, so a script bug or a stray log line is detected where it happens.
9. **Implementation strategy is the scheduler's choice.** A scheduler may create a waiting Step's Tasks only once they
   are known (at the latest, when the Step is bound), or create the Step first and fill it in. The specification
   states the observable contract.
10. **Composable.** The design composes with `TASK_CHUNKING`, `WRAP_ACTIONS`, and a future `TASK_DEPENDENCIES`
    extension. The additions for `TASK_CHUNKING` are a selector on each directive naming the Task of the chunk and,
    under *onFailure* `CONTINUE`, the rules for a failed, canceled, or retried chunk, under which each Task of a failed
    chunk that had not already succeeded has `TaskFailed` `true` once its failure is final ([RFC 0012 §Chunked
    Steps](0012-step-output-variables.md#chunked-steps) item 3 and [§Retries and
    re-runs](0012-step-output-variables.md#retries-and-re-runs)).
11. **Prompt delivery.** A runtime can validate and forward each value as soon as the Task reports it, so the values
    are at the scheduler when the Task ends, and figures such as metrics can be shown while it runs.
12. **Early visibility.** A waiting Step's Tasks, and separately its host requirements, are known as soon as the
    values they read exist, so a scheduler can show them and plan capacity before the Step can run.

## Design Choices

### 1. Variable data flow is part of CONTROL_FLOW, not a standalone extension

Discussion #111 framed the idea as variable data flow along step dependencies, and folouiseAWS suggested shipping it
in two parts: Task outputs reported to the scheduler first, data flow into downstream Steps second. An early outline
of this work also had a standalone `VAR_DATA_FLOW` extension. This RFC folds all of it into one `CONTROL_FLOW`
extension, for three reasons.

* **Outputs exist to steer the Job.** Every use case for passing data between Steps (U1–U4) passes it in order to
  change the Job's structure: its fan-out, its enablement, or the configuration a later Step runs. A data-flow
  extension without dynamic ranges or `enableIf` would solve none of them, and dynamic ranges or dynamic `enableIf`
  without data flow have nothing to read. The pieces are one feature.
* **The hard questions are shared.** What a skipped Step's outputs evaluate to, whether its dependents run, how an
  empty fan-out behaves, when expressions are evaluated: each of these involves both data flow and control flow.
  Every surveyed system that designed skip semantics separately from data flow has a pitfall at the join between
  them (see [Prior Art](#prior-art)).
* **Two extensions would freeze the smaller one.** RFC 0002 extensions are versioned by name. An outputs-only
  extension would have to stay as it is, and the data-flow half most users want would need a second name. Templates
  that use only outputs are a subset of templates that use the whole extension, so splitting buys nothing for
  authors. Implementations can still phase their work: a scheduler can build output collection and display first
  and advertise `CONTROL_FLOW` once binding works.

Static `enableIf` on Steps alone (U5) is cheap and would close issue #80 sooner. It stays here because its semantics
are data-flow semantics, and because nothing in its syntax would change if it later had to be split out. Static
`enableIf` on Environments (U6) has no such semantics, and RFC 0010 defines it (see [Design Choice
11](#11-an-environments-enableif-extends-rfc-0010s)).

### 2. A new `Steps` root, with `Output` and `TaskParam` levels

#111 wrote references as `Step.<StepName>.<VarName>`. `Step` already means "the current Step" in EXPR
(`Step.Name`), so reusing it would make a Step named `Name` unreachable and turn every future `Step.<Property>` into a
breaking change. RFC 0008 avoided the same problem with a separate `WrappedStep` root. This RFC uses:

* `Steps.<StepName>.Output.<VarName>` for an output value,
* `Steps.<StepName>.TaskParam.<ParamName>` for the producer's Task parameter values, aligned with its output lists,
* `Steps.<StepName>.TaskFailed` for which of the producer's Tasks failed, for a producer whose *onFailure* is
  `CONTINUE` (see [Design Choice 14](#14-a-step-may-continue-after-its-tasks-fail)), and
* `Steps.<StepName>.RawOutput.<VarName>` and `Steps.<StepName>.TaskRawParam.<ParamName>` for the same values with no
  path mapping applied, as `RawParam.*` is to `Param.*` (see
  [RFC 0012 Design Choice 5](0012-step-output-variables.md#5-path-values-are-stored-in-the-submission-path-context)).

The `Output` level costs one word per reference. It leaves room for `TaskParam`, `TaskFailed`, and later per-Step
symbols such as a Task count or a parameter-space introspection (#82 proposed
`Step.<Name>.ParameterSpace.<Param>.Range`) without any risk of collision with user-chosen output names.

Dotted access can't name a Step called `Render Frames`, so a Step referenced through `Steps.` must have an
`<Identifier>` name. That is a validation error on the referencing expression, not a new rule for every Step name.

### 3. Only direct dependents may read a Step's outputs

A Step may read `Steps.P.*` only if it lists `P` in its own `dependencies`. Transitive access would save a line in a
long chain, but it would hide data flow from a reader and from tools, which would have to compute reachability to know
what a Step consumes. The extra `dependsOn` never changes scheduling, since a transitive dependency already orders the
Steps. A reference does not create an edge: a missing edge is a validation error that names the fix. GitHub Actions
(`needs`) and Argo make the same choice, and it keeps the template's explicit `dependencies` the only source of
edges.

Job outputs are the exception: a job output's *value* may read any Step, except a loop's body Step, which RFC 0013
keeps inside its loop (see [RFC 0013 §`Steps.*` in and around a loop](0013-step-loops.md#steps-in-and-around-a-loop)).
A job output is not scheduled, so there is no edge to declare, and the Job is the consumer of all of its Steps
outside loop bodies.

### 4. Output shape is determined by the template

`Steps.P.Output.X` has the declared type `T` if `P` has no `parameterSpace`, and `list[T]` in iteration order if it
has one, even if that space happens to contain one Task or none. The type is therefore known at template validation,
which EXPR's static type checking requires, and a reader can tell the shape of a value from the producer's definition
alone. #111 Example 1 (a scalar `FrameCount` from a single-Task Step) and the sweep's per-Task lists both fall out of
this rule.

### 5. A skipped Step satisfies ordering and yields `null` data

A Step whose `enableIf` is false is `SKIPPED`. It satisfies `dependsOn`, so its dependents run, and every
`Steps.<It>.*` symbol is `null`. If a Step has an `enableIf`, its `Steps.*` symbols are typed `T?` everywhere, so a
consumer handles `null` where a reader can see it: `Steps.P.Output.X or 0`, a conditional expression, a `fail(...)`,
or an `enableIf` of its own.

The alternative most often proposed is Tekton's: a dependent that reads a skipped Step's outputs is itself skipped.
That makes enablement flow along an edge that is implicit in expression text, and its pitfall ("why did my publish
step vanish?") is the join problem every surveyed system has. A consumer that wants Tekton's behavior gets it in one
line: `enableIf: "Steps.P.Output.X != null"`. The rule is applied to the skipped Step only: a Step that runs
after a skipped Step behaves normally, and its own outputs keep type `T`.

"Satisfies ordering" means the skipped Step stands in for a Step that finished instantly at the moment it would have
started. Its dependents wait for its own dependencies, so skipping a Step in the middle of a chain never lets the end
of the chain start early.

EXPR's type checker accepts a `T?` placeholder where `T` is required and defers the check to the concrete value (RFC
0005, *Coercion of Unresolved Values*). So misuse of a skipped Step's `null` is detected when the consumer's group that
reads it is evaluated (at Job creation, for a producer skipped then, which fails Job creation), or when its Task
starts, not at validation. Both are loud failures that name the expression.
The silent cases are the places where EXPR discards a `null` by design: text interpolation, where it becomes `""`
(`"--size {{Steps.P.Output.X}}"` becomes `--size `); a list item such as an `args` entry, which is dropped; and an
optional field, which is omitted. This RFC requires a validation warning for each. *enableIf*, and a loop's *while*
and *until* (RFC 0013), are not among them: each is an expression field whose target type, `bool`, does not admit
`nulltype`, so a `null` result is an error, never an omitted field (RFC 0010's Template Schemas §7.6 rule 2), and a
skipped producer can never silently enable a Step or decide a loop's condition.

### 6. An empty computed parameter space is a zero-Task success

If a Step's computed parameter space is empty, the Step succeeds with zero Tasks and its `Output` lists are `[]`.
Treating it as skipped instead (as Airflow and Argo do) would make every Step with a computed parameter space
potentially skipped, so all of its `Steps.*` symbols would have to be typed `T?`, which would push `null` handling
into every reduction. As a success, `sum([])` is `0` and the empty manifest is just empty. An author who considers
emptiness an error says so with `minLength: 1` on the producer's output or a `fail(...)` in the range expression.

### 7. Reductions are ordinary EXPR over ordered lists

There are no declared reductions (`reduce: MAX` on an output, for example). A multi-Task producer's output is the full
list in parameter-space iteration order, and the consumer reduces it with RFC 0006 functions. (`collect: APPEND`
collects the values one Task reports into that Task's value; it doesn't reduce across Tasks.) Keeping the full list
loses nothing, lets one consumer take the `max` while another takes the `sum`, and lets the sweep correlate three
metrics with the configuration that produced them, which no scalar reduction can do. `Steps.P.TaskParam.*` provides
the configuration side of that correlation without any new EXPR type.

The order is the iteration order the producer's `combination` defines, not the order in which Tasks finished, so the
result is deterministic.

### 8. Task-task dependencies are a separate extension

Per-Task dependencies (#82 `dependsOnSubspace`, self-dependencies, `anyOf`) go in their own extension, provisionally
`TASK_DEPENDENCIES`, which neither depends on CONTROL_FLOW nor is required by it. Seven of the eight task-task use cases
(U8–U14) are fully static and need nothing from this RFC; bundling them would make render pipelines wait for data flow,
or data-flow users wait for per-Task scheduling. For a scheduler the costs are independent and both large: this RFC
needs value storage and a binding stage, and task-task dependencies need per-Task readiness instead of per-Step
readiness. Their open questions don't overlap either.

Composition needs no new syntax. A subspace range is a TEMPLATE-scope field of the dependent Step, so under this RFC's
rules it is evaluated at step input binding, in a Task graph group of its own, and may read `Steps.*`, which is all
the computed DAG of U2 requires (see
[Composition with `TASK_DEPENDENCIES`](#composition-with-task_dependencies)).

### 9. Job outputs are expressions over Step outputs

A job output is declared at the Job level with a *value* expression, and is never written by a Task. GitHub Actions
reusable workflows (`outputs.<name>.value`), Tekton Pipeline `results`, CWL workflow `outputs` (`outputSource`), and
Argo workflow outputs all take this shape. It keeps one reporting mechanism, `openjd_output_var:`, and makes the Job
one more consumer of Step outputs, with the reductions of EXPR available to it. Four further choices:

* **Evaluated as soon as possible**, one output at a time, so a user interface can show `VideoCount` long before the
  renders that follow it finish. An output that reads only job parameters, such as the results directory, is known
  at Job creation.
* **A failure fails the Job.** A job output that can't be evaluated means the Job can't report what it promised, and
  finding that out at once, at its cause, beats finding it out at the end. This matches the strict handling of
  invalid directives (see [RFC 0012 §Processing a directive](0012-step-output-variables.md#processing-a-directive)).
* **Not a symbol in the template.** Nothing in a Job runs after its outputs are known, so no format string can use
  them. They are for callers, including a future mechanism that feeds one Job's outputs into another's parameters,
  for which the shared type vocabulary is the point.
* **The same count limit as job parameters.** Job outputs are the Job's typed results, as job parameters are its
  typed inputs, so a Job Template may declare 50 of each, or 200 with `FEATURE_BUNDLE_1`. A Job that takes many inputs
  can then report as many results. RFC 0010's Environment parameters stay at 50 with `FEATURE_BUNDLE_1`, because they
  are internal to an Environment and no caller of the Job supplies or reads them. The 1 MiB floor on the total size of
  job output values ([Job outputs](#job-outputs) item 7) does not change with the count.

### 10. Step input binding is progressive, and records facts rather than states

A Step's parameter space, its host requirements, and its other materialization expressions may read different
producers that finish at different times. Binding them together, when the last input arrives, would hide a Step's
Tasks and host needs until the moment it could run. Binding each group as its inputs arrive lets a scheduler show
the Tasks to someone monitoring the Job and plan capacity for them, and choose the hosts or fleets the Step will need
(Windows or Linux, GPU or not), while slower producers are still running, and it fails a Step at the first error
instead of after unrelated work.

The progress is recorded as facts about a `PENDING_INPUTS` Step ("Tasks known", "host requirements known") rather
than as new states:

* **Groups resolve in any order.** Which of a Step's groups is evaluable first depends on which producer finishes
  first, so the facts are independent, and a state for each combination of them would multiply with every group a
  later extension adds.
* **Dispatch timing is unchanged.** A Step's Tasks wait for its direct dependencies, which are the only producers
  its groups can read, so every input is concrete by the time a Task could start, and dispatch stays atomic. The
  facts change what is visible and plannable, not what runs, so they don't belong in the state machine that
  schedulers and tools already follow.
* ***enableIf* comes first.** Evaluating anything of a Step that may not run would show Tasks that never exist and
  report errors in fields that never apply, so a Step gains no fact until its *enableIf* is decided.

A scheduler SHOULD evaluate each group as soon as it can, rather than MUST, because a scheduler that does so later
reaches the same outcome for that Step, and a simple implementation can evaluate them together. It reports errors
later, though, so other Steps may run before a failing Step fails: which other Steps run before a Job fails depends on
timing. That claim covers only Steps' outcomes: which job outputs of a Job that fails have been evaluated is not
specified, because it depends on when groups are evaluated, and partial completion is out of scope for this RFC.
Groups whose inputs are concrete at Job creation, in a Step outside a loop's body whose *enableIf* is absent or decided
`true` then, are the exception: they MUST be evaluated then, as every TEMPLATE-scope field is today, so that an error in
such a group is reported at submission on every scheduler. A body Step's groups are evaluated within their iteration
instead (see [RFC 0013 §Iterations](0013-step-loops.md#iterations)).

### 11. An Environment's `enableIf` extends RFC 0010's

Earlier drafts of this RFC defined an *enableIf* on Job and Step Environments, as a format string and only in Job
Templates. RFC 0010 needs the same field without `CONTROL_FLOW`, for an Environment whose own author decides when it
applies, such as a Conda Environment with nothing to install for a Step. Two definitions of one field would have to
agree on every rule, so RFC 0010 defines it, and this RFC states only what needs its own stages (see
[`<Environment>`](#environment)). The field therefore has RFC 0010's form and scopes, may appear in Environment
Templates, and is decided per Step with the Step's Environment parameter values.

* **Only a Step Environment's *enableIf* reads `Steps.*`.** A Job Environment and an attached Environment serve every
  Step, and an Environment Template can't see the Steps of the Job it is used with. RFC 0010 decides their *enableIf*
  per Step, together with which Environments of an `exclusiveGroup` are superseded, constraint 7, and the Environments'
  host requirements, all from values known when the Job is created. A Step Environment is entered only by its own Step's
  Sessions and has no `activation`, `exclusiveGroup`, *hostRequirements*, or parameters, so deciding its *enableIf*
  later changes no parameter value, supersession, constraint 7 result, or host requirement. It is evaluated with the
  Step's other Step Environment fields, in the remaining group.
* **An `environment:` entry doesn't read `Steps.*`.** Choosing a Step's packages from a producer's output is useful,
  but it would make a Step's Environment selection depend on run-time data. Then it could differ from one loop
  iteration to the next, and RFC 0010's checks could no longer be computed from the Job Template and its Environment
  Templates before submission. Keeping the selection a function of values known at Job creation keeps it the same in
  every iteration and keeps those checks computable early, though this draft makes them only once the Step is
  enabled (see the cost below). Reading `Steps.*` there is deferred (see [Future Work](#future-work)), and allowing
  it later breaks no template.
* **Environment selection follows *enableIf*.** A Step gains no fact until its *enableIf* is decided (Design Choice 10),
  and a `SKIPPED` Step has no Sessions, so RFC 0010's checks of the Environments its Sessions would enter do not apply
  to it. The selection reads only values known at Job creation, so it is made as soon as the Step's *enableIf* is
  `true`: at Job creation for every Step outside a loop's body whose *enableIf* is absent or decided `true` then.
* **A disabled Step Environment's fields are not evaluated.** A Step Environment is often disabled because the value it
  would use is missing, such as the `null` output of a skipped producer, and its other fields read the same value.
  Evaluating them anyway would fail the Step for a Step Environment it never enters, as evaluating a skipped Step's
  fields would. RFC 0010 combines an Environment's *hostRequirements* only into the requirements of the Steps that enter
  it, and resolves and checks its other fields that are resolved at Job creation, such as an action's *timeout*, whether
  or not it is disabled (its Template Schemas §3.2.2, the paragraph after item 6). Under RFC 0010 alone those fields can
  read only values known at Job creation, which is its reason for the rule ([RFC 0010 §A disabled Environment's other
  fields are resolved](0010-environment-parameters.md#a-disabled-environments-other-fields-are-resolved)). This RFC
  therefore keeps the rule for Job Environments and attached Environments, which read no `Steps.*`, and makes an
  exception only for a Step Environment's TEMPLATE-scope format strings, which may read `Steps.*` (see Open Question
  15).
* **The cost.** For a Step whose *enableIf* is not decided at Job creation, and for every body Step of a loop, an error
  that RFC 0010 alone would report at Job creation, such as constraint 7 or a missing `required: true` external
  Environment, is reported only once the Step is enabled, which may be after other Steps have run, and never if the Step
  is skipped. Likewise, an error that RFC 0010 reports at template validation for one Step and whose outcome depends on
  whether the Step runs or on which Environments its Sessions enter, such as constraint 7 for a Job Environment, is
  reported then only for a Step known to be enabled. The other errors, such as one in an entry's or an Environment's
  *enableIf* itself or in a literal `default`, are reported whatever any Step's *enableIf*, as
  [`<Environment>`](#environment) item 3 says. A value that Job creation may not evaluate, such as an entry's value in a
  Step not known to be enabled, is checked before Job creation only for the errors that RFC 0010's Template Schemas
  §7.4.2 lists, as item 3 says, such as a name that resolves nowhere, so a type error in it is reported only once a
  Step's Environment selection evaluates it, and never for a skipped Step. Open Question 14 asks whether that is the
  right trade.

### 12. `enableIf` is RFC 0010's field on more entities

A Step, a loop, an Environment, and an `environment:` entry each have an *enableIf*, and it is one kind of field: the
one RFC 0010 defines for Environments and entries, which this RFC adds to Steps and loops. It has the same name and the
same form everywhere, an expression field of type `bool` (RFC 0010's Template Schemas §7.6, Expression Fields; see [RFC
0010 §Processing stages and expression fields](0010-environment-parameters.md#processing-stages-and-expression-fields)).
`false` means the same everywhere: the entity is not in effect for what it would apply to. A Step or a loop is
`SKIPPED`, an Environment is not entered by the Step's Sessions, and an entry requests nothing and supplies no values.
RFC 0010 adds the consequences that depend on an Environment's `activation`: a disabled entry declines a `BY_DEFAULT`
Environment, and a disabled entry for, or a `false` *enableIf* of, an `ALWAYS` Environment is an error. The Job Template
lists `ENV_PARAMS` (Design Choice 13), but the Environment of an attached Environment Template that does not list it is
an Environment without `ENV_PARAMS` active, which behaves as `ALWAYS` with no *enableIf*, except that a disabled entry
for it has no effect and is not an error (RFC 0010's Terminology and its Template Schemas §4 item 4). A `null` result is
an error everywhere. Otherwise what differs from one entity to another is when the field is evaluated, which for a Step
or a loop may be at step input binding, and for a body Step of a loop is within each iteration (see [Step input
binding](#step-input-binding) and [RFC 0013 §Iterations](0013-step-loops.md#iterations)), and what it may reference,
which for a Step or a loop includes `Steps.*` (see [`<StepTemplate>`](#steptemplate)). This RFC also leaves a disabled
Step Environment's TEMPLATE-scope format strings unevaluated, an exception to RFC 0010's rule for a disabled
Environment's other fields (see [`<Environment>`](#environment) item 4 and Open Question 15). Mark Wiebe decided the
name and the form on 2026-11-12, together with RFC 0010's question of the name, which RFC 0010 lists as decided (see
Open Question 13).

* **The form.** Earlier drafts wrote a Step's *enableIf* as a format string, `"{{Param.X}}"`. An expression field holds
  the expression alone, `"Param.X"`. RFC 0010 gives the reasons ([RFC 0010 §Expression fields rather than format
  strings](0010-environment-parameters.md#expression-fields-rather-than-format-strings)): the braces have nothing to
  interpolate, they admit errors that exist only because of them, such as `"x{{true}}"`, and they bring implicit
  conversions under which a string such as `'yes'` becomes `true`. One field in two forms would also make authors
  remember which entity takes which. The YAML literals `true` and `false` mean what they did.
* **The name.** Most of the systems surveyed name the field `when`: Argo Workflows, Tekton, CWL, Nextflow, Ansible,
  CircleCI, and Jenkins. GitHub Actions, Buildkite, and GitLab CI use `if`, and Azure Pipelines uses `condition`.
  `enableIf` says what `false` does, which is to skip the Step, not to hold it back. `when` can read as "wait until
  this is true", and OpenJD Steps do wait, for their dependencies and, with this RFC, for their inputs. `enableIf` is
  also the name discussion #81 proposed.
* **What changes for authors.** A value written with `{{ }}` is rejected at template validation (RFC 0010's Template
  Schemas §7.6 rules 1 and 4). An expression whose static type is neither `bool` nor `bool?` is a type error, whatever
  its value would convert to (with `bool?`, a `null` result is an error when it is evaluated), so a STRING parameter is
  compared, as in `"Param.Mode == 'on'"`. Before it is evaluated, its value is known as RFC 0010's Template Schemas §7.6
  rule 5 says: a literal `true` or `false` is known, and so is an expression that gives a value that is not unresolved
  when every value not yet known is `unresolved`, by the Expression Language's rules for unknown operands. With a BOOL
  Job Parameter `F`, `"true"` and `"Param.F or true"` are known to be `true`, and `"Param.F"` is not.
  [`<Environment>`](#environment) item 3 uses that rule to decide which Steps are known to be enabled before Job
  creation.
* **Not the Step's own `let`.** A Step's *enableIf* still cannot read the Step's *let* bindings, because nothing of a
  Step is evaluated before its *enableIf* is decided (Design Choice 10). The *enableIf* of its Step Environments and of
  its `environment:` entries can read them, as RFC 0010 allows, because their evaluation for the Step comes after the
  Step is enabled (the evaluation once for the Job of [`<Environment>`](#environment) item 3 reads the bindings as
  unresolved).
* **A loop's other conditions.** A loop's *while* and *until* are not *enableIf*, but each also holds one condition.
  They are expression fields of type `bool` too, for the same reasons, so every condition in a template has one form.
  Mark Wiebe decided this on 2026-11-12 ([RFC 0013 Design Choice 4](0013-step-loops.md#4-exactly-one-of-while-and-until)
  and [RFC 0013 Open Question 9](0013-step-loops.md#open-questions)). A loop's *maxIterations*, its
  variables' *initial* and *next*, and its outputs' *value* compute values rather than conditions, and stay format
  strings, as a job output's *value* does.

### 13. `CONTROL_FLOW` requires `ENV_PARAMS`

A Job Template that lists `CONTROL_FLOW` must also list `ENV_PARAMS`. Mark Wiebe decided this on 2026-11-13. Earlier
drafts let a Job Template list `CONTROL_FLOW` without `ENV_PARAMS`, and applied the rules for Environments only when the
Job Template or an attached Environment Template listed `ENV_PARAMS`.

* **One `enableIf`.** A Step, a loop, an Environment, and an `environment:` entry each have an *enableIf*, and it is one
  design: one form, one meaning of `false`, and one rule for which values are known before it is evaluated (Design
  Choice 12). With `ENV_PARAMS` optional, a Job Template could have *enableIf* on its Steps and loops but not on its
  Environments, and each rule of this RFC that touches Environments, Environment selection, combined host requirements,
  and `Job.EnvNames` needed a case for a Job Template without it. Requiring it removes those conditional cases: every
  Job Template that lists `CONTROL_FLOW` has RFC 0010's Environments, and [`<Environment>`](#environment) always
  applies to it.
* **What stays conditional.** An attached Environment Template need not list `ENV_PARAMS`, so the rules RFC 0010 gives
  for an Environment without `ENV_PARAMS` active still apply to its Environment.
* **The cost.** A Job Template that uses only Step outputs or loops must list `ENV_PARAMS` too, and a scheduler must
  implement RFC 0010 before it can implement `CONTROL_FLOW`. Listing `ENV_PARAMS` also changes a few rules for the Job
  Template's own content: for example, a host requirement that resolves to nothing is discarded rather than rejected
  ([RFC 0010 §Host requirements](0010-environment-parameters.md#host-requirements)), and a RANGE_EXPR Job Parameter's
  *minLength* and *maxLength* are checked against its canonical form too, and a PATH Job Parameter's literal `default`
  is checked at template validation with both POSIX and Windows path rules ([RFC 0010 §Backward
  compatibility](0010-environment-parameters.md#backward-compatibility)). `CONTROL_FLOW` is new, so no existing Job
  Template changes meaning.

### 14. A Step may continue after its Tasks fail

A Step whose *onFailure* is `CONTINUE` treats a Task's final failure, once the scheduler has stopped retrying it, as a
result rather than an error: the Step runs its other Tasks and ends `SUCCEEDED`, so it satisfies `dependsOn`, its
`Output` and `RawOutput` symbols are `null` if any of its Tasks failed finally, and `Steps.<StepName>.TaskFailed` says
which Tasks failed. It is the same idea as Metaflow's `@catch`, GitHub Actions' `continue-on-error`, and Argo's
`continueOn`. The choices:

* **On the producer, not on the dependency edge.** Argo's `depends: "A.Failed"` and Airflow's trigger rules let each
  consumer say which results of a producer it accepts. Then the type of `Steps.A.Output.X` would differ by consumer,
  `A` would be failed for one dependent and satisfied for another, the Job's status would need a rule for a failed Step
  some of whose dependents ran, and job outputs, which have no edge, would have no way to say. On the producer, one
  field decides the Step's state and the types of its symbols, so every consumer and job output sees the same thing. A
  consumer that should run only after a failure, or never after one, says so with an *enableIf* that reads
  `TaskFailed`: for a producer `A` with a *parameterSpace*, Argo's `.Failed` is `any(Steps.A.TaskFailed)`, `.AllFailed`
  is `all(Steps.A.TaskFailed)`, and `.AnySucceeded` is `not all(Steps.A.TaskFailed)`. They differ from Argo for zero
  Tasks, where `all([])` is `true`, and in that `TaskFailed` doesn't tell a non-zero exit from another error, as Argo's
  `.Failed` and `.Errored` do. Argo has both forms and forbids using them together; one is enough.
* **`null` outputs if any Task failed.** Element `i` of every `Output` and `TaskParam` list belongs to the `i`-th Task
  ([Reductions](#reductions) item 2), and a list can't hold `null`, so a failed Task's element needs a value or the list
  can't exist. Lists over the succeeded Tasks only would silently misalign them with `TaskParam`, so that
  `Steps.Sweep.TaskParam.Window[best_i]` names the wrong Task; filtering `TaskParam` as well would keep them aligned but
  make `TaskParam` depend on which Tasks fail, so it could no longer be known before the Tasks run. Full lists with a
  default for each failed Task's element would need each output to declare that default, which [RFC 0012 Future
  Work](0012-step-output-variables.md#future-work) defers. So the whole `Output` is `null`, as a skipped Step's is
  (Design Choice 5), and its symbols are typed `T?`, with the same validation warnings where EXPR discards a `null`
  ([Modifications to the Expression Language](#modifications-to-the-expression-language)). The successful Tasks' values
  are still committed, and a scheduler SHOULD show them to users ([RFC 0012 §Committing
  values](0012-step-output-variables.md#committing-values)). A producer-declared default can be added later without
  breaking a template.
* **A failed Task is told from a skipped Step by `TaskFailed`.** It is `null` for a skipped Step and a value for a Step
  that ran: `false`, or all `false`, if no Task failed. It is a `bool`, or a `list[bool]` aligned with `TaskParam`,
  rather than a status string such as `"FAILED"`, because expressions such as `any(...)` and `if f[i]` read better, and
  the statuses a string would leave room for, such as canceled, are not caught. It exists only for a Step with
  `onFailure: CONTINUE`; anywhere else it would always be `false`, so a reference to it is a validation error that
  names the fix.
* **Every Task failure is caught.** Each of these fails the Task, and each is caught: an Action that exits non-zero or
  times out; a Session that can't enter an Environment; a Task on a lost host, or one that the scheduler stops on its
  own account, once the scheduler stops retrying it; an invalid output directive or a missing output value ([RFC 0012
  §Processing a directive](0012-step-output-variables.md#processing-a-directive)); and an error in a format string
  resolved when the Task starts. Leaving some of them uncaught, such as an undeclared output name, which fails every
  attempt alike, would need the scheduler to keep each Task's failure reason. Metaflow's `@catch` also catches
  everything a step raises. The cost is that such a bug in a `CONTINUE` Step yields `null` outputs and a successful Step
  rather than a failed one. So does a host-scope expression of a `CONTINUE` Step that fails on another Step's `null`
  output, which it can guard with `TaskFailed` or `or`. The failed Tasks' messages still name the cause, and each Task
  still fails on an invalid directive, so [Technical Requirements](#technical-requirements) 5 and 8 hold for each Task;
  only the Step goes on.
* **Cancellation and binding failures are not caught.** Before the Step ends, a Task that a user cancels, or that the
  scheduler cancels because the Step or the Job is canceled or the Job has failed, is not caught: canceling is a
  decision about the Job, not a result of the Task. If a user individually cancels a retry of an already-caught Task, or
  any retry is canceled once the Step has ended `SUCCEEDED`, the retry counts as a failed retry instead (see [Continuing
  after Task failures](#continuing-after-task-failures-onfailure) item 2). A Task that the scheduler stops on its own
  account, such as when its host is lost or it reaches a run-time limit, and doesn't retry, has failed, and is caught. A
  materialization group that fails, including a Task count over a scheduler limit, happens before or instead of the
  Tasks, so there is no Task for `TaskFailed` to mark, and it still fails the Step.
* **After the scheduler's retries.** The specification leaves retries to the scheduler, so it says only that a failure
  is caught once it is final: the Task is `FAILED` and the scheduler has no retry or requeue of it pending or running.
  Two schedulers with different retry policies can release a `CONTINUE` Step's dependents at different times, and one
  may retry a flaky Task to success where another gives up; the template sees which happened, through `TaskFailed`, but
  can't choose.
* **The Job succeeds.** A Job whose only failures were caught succeeds, as a Metaflow run with a caught step does and a
  GitHub Actions workflow with a `continue-on-error` step does. The failures were declared acceptable, and a scheduler
  shows the failed Tasks. Ending such a Job `FAILED` once every Step has run would be safer for an operator who scans
  Job statuses, but would report a failure for a run its author said could tolerate one (Open Question 17).
* **Not on a loop.** A loop's own failures are mostly failures of its own expressions and limits, such as reaching
  *maxIterations*, and *onFailure* doesn't catch a Step's expression failures either. Metaflow doesn't catch the steps
  that decide a flow's shape. A body Step of a loop may have *onFailure* (see [RFC 0013
  §Failure](0013-step-loops.md#failure)).

### 15. Design tenets

* **Portable.** A scheduler that doesn't implement the extension rejects the template rather than mis-running it. The
  directive is the stdout protocol every runtime already implements, on Linux, macOS, and Windows and through
  `WRAP_ACTIONS`, and a relative `@` path resolves against the Session's Working Directory wherever the Action runs. The
  observable contract of binding allows both deferred-creation and create-then-update schedulers. The tension is that
  this is the most demanding extension for schedulers so far (persisted values, new evaluation stages, two new states,
  and with RFC 0013, Steps instantiated per loop iteration); keeping task-task dependencies out of it keeps the minimum
  smaller.
* **Expressive.** One mechanism, typed outputs read by EXPR expressions at a defined stage, covers fan-out,
  conditions, reductions, and (with `TASK_DEPENDENCIES`) computed DAGs. The fixed step graph rules out PDG-style work
  by design, as #22 accepted.
* **Human readable and writable.** `outputVariables` declares what flows, and `Steps.P.Output.X` reads plainly. The
  tensions: correlating results with configurations needs index arithmetic until `argmin`/`argmax` or similar land;
  `Steps.P.Output.X` is longer than #111's `Step.P.X`; a directive's value must be JSON, so a shell script that
  reports arbitrary text needs a JSON encoder such as `jq`; `"1-{{N}}"` and `"{{range(1, N + 1)}}"` behave differently for `N = 0`; and EXPR silently discards a
  skipped Step's `null` in text interpolation, list items, and optional fields, which the validation warning
  mitigates.
* **Tooling parseable.** Outputs and their types are declared, references and edges are explicit and checked before
  submission, and the directive has a strict grammar. This replaces opaque workarounds. The tension is that a Job's
  Task count is no longer always known at submission, which #22 warned about. The fixed step graph, declared
  constraints that bound fan-out, progressive binding, which makes a pending Step's Tasks and host requirements
  known as soon as the values they read exist, and the requirement to report pending Steps explicitly limit the
  loss.

## Specification

### Extension name and dependencies

The extension name is `CONTROL_FLOW`. Every field, symbol, and behavior in this section is available only in a Job
Template whose `extensions` list includes `CONTROL_FLOW`.

* A Job Template that lists `CONTROL_FLOW` MUST also list `ENV_PARAMS` and `EXPR`. A scheduler or validator MUST reject
  a Job Template that lists `CONTROL_FLOW` but not both `ENV_PARAMS` and `EXPR` (see [Design Choice
  13](#13-control_flow-requires-env_params)). RFC 0002 does not define dependencies between extensions; this is a rule
  of the `CONTROL_FLOW` extension, as the same rule is for `WRAP_ACTIONS`, and RFC 0010 requires `EXPR` for `ENV_PARAMS`
  in the same way.
* `CONTROL_FLOW` applies to Job Templates. An Environment Template cannot declare it: a scheduler or validator MUST
  reject an Environment Template that lists it. Nothing in an Environment Template can reference the symbols it adds. An
  Environment Template attached to a Job whose Job Template lists `CONTROL_FLOW` need not list `ENV_PARAMS`. Its
  Environment is then an Environment without `ENV_PARAMS` active, and behaves as RFC 0010 says for one (its Terminology
  and its Template Schemas §4 item 4).
* `CONTROL_FLOW` adds no field to `<Environment>`. An Environment's *enableIf* is defined by RFC 0010.
  [`<Environment>`](#environment) says what `CONTROL_FLOW` changes about it and about RFC 0010's per-Step Environment
  work.
* The *enableIf* of a Step and of a loop, and a loop's *while* and *until* (RFC 0013), are expression fields, which
  RFC 0010 defines for any document that lists `EXPR` (its Template Schemas §7.6).

### Terminology

| Term | Definition |
|------|------------|
| **Producer** | A Step whose `Steps.*` symbols another Step reads. A Step that declares `outputVariables` is a producer of `Steps.*.Output`; any Step with a `parameterSpace` can be a producer of `Steps.*.TaskParam`. |
| **Consumer** | A Step that reads a producer's `Steps.*` symbols. It must list the producer directly in its `dependencies`. |
| **Output variable** | A typed value declared in a Step's `outputVariables` and reported by each of its Tasks. A **metric** is an output variable that no Step reads. |
| **Materialization expressions** | The format strings and expression fields of a Step that the scheduler must evaluate before it can dispatch the Step's Tasks: whether the Step runs, what its Tasks are, which hosts can run them, and how to run them. See [Step input binding](#step-input-binding). |
| **Materialization group** | One of the sets into which a Step's materialization expressions are divided: enablement (*enableIf* and the Step's Environment selection), Task enumeration (*parameterSpace*), host selection (*hostRequirements*), with `TASK_DEPENDENCIES` the Task graph, and the remaining group. Each is evaluated when its own inputs are concrete. See [Materialization groups](#materialization-groups). |
| **Step input binding** | The evaluation stage at which a Step's materialization groups are evaluated, each once its `Steps.*` inputs are concrete, with *enableIf* first. With `TASK_DEPENDENCIES`, the Task graph group also waits until the Tasks of every Step its subspace dependencies name are known. It is progressive: a Step gains facts as its groups evaluate. |
| **Tasks known** | A fact about a Step: it is `SKIPPED` (it has no Tasks), or its *enableIf* is `true` and its Task enumeration group has evaluated, so its Tasks are enumerable and their count is known. With `TASK_CHUNKING` the count is of Tasks, not chunks (see [RFC 0012 §Chunked Steps](0012-step-output-variables.md#chunked-steps) item 4), and the chunks may still be formed adaptively. |
| **Host requirements known** | A fact about a Step that is not `SKIPPED`: its *enableIf* is `true` and its host selection group has evaluated, so its combined host requirements are known. It does not apply to a `SKIPPED` Step, which runs nothing. |
| **Bound** | A Step is bound when its *enableIf* is `true` and every one of its materialization groups has evaluated successfully. Only a bound Step's Tasks may be dispatched. |
| **Conditional Step** | A Step that has an `enableIf`, even the literal `true`. |
| **Final failure** | The failure of a Task once the Task is `FAILED` and the scheduler has no retry or requeue of it pending or running. Which failures a scheduler retries, and how often, is its choice. A later requeue of the Task is a retry. |
| **Caught failure** | A final failure of a Task of a Step whose *onFailure* is `CONTINUE`. It doesn't fail the Step. See [Continuing after Task failures](#continuing-after-task-failures-onfailure). |
| **Known to be enabled** | Before Job creation, a Step whose *enableIf* is absent or known to be `true` by RFC 0010's Template Schemas §7.6 rule 5, and for a body Step of a loop, one whose loop's *enableIf* is also absent or known to be `true`, and whose loop has no *while* or one known to be `true`. See [`<Environment>`](#environment) item 3. |
| **Environment selection** | The work that RFC 0010 does for one Step at Job creation, less the parts [`<Environment>`](#environment) item 3 places elsewhere: deciding which of the Job's Environments and attached Environments its Sessions enter, with which Environment parameter values, and checking them. Part of the Step's enablement group. See [`<Environment>`](#environment) item 3. |
| **Job output** | A typed value declared in the Job Template's `jobOutputDefinitions`, computed from job parameters and `Steps.*`, and reported to the Job's callers. |
| **`PENDING_INPUTS`** | The state of a Step that is not yet bound and is neither `SKIPPED` nor `FAILED`: its *enableIf* is undecided, or at least one of its materialization groups has not been evaluated yet, usually because an input is not concrete. Its Tasks, and separately its host requirements, may already be known. |
| **`SKIPPED`** | The terminal state of a Step whose `enableIf` evaluated to `false`. |
| **`SUCCEEDED` with failed Tasks** | A `SUCCEEDED` Step whose *onFailure* is `CONTINUE` and one or more of whose Tasks failed finally. Retries that succeed for every failed Task, before the failures are consumed, can later make it an ordinary `SUCCEEDED` Step. It is `SUCCEEDED` for every rule of these RFCs; a scheduler shows the failed Tasks. |

The terms *output directive*, *collect mode*, and *submission path context* are defined in
[RFC 0012 §Terminology](0012-step-output-variables.md#terminology), and the terms for loops in
[RFC 0013 §Terminology](0013-step-loops.md#terminology).

### Schema modifications

> Changes to [the template schema](https://github.com/OpenJobDescription/openjd-specifications/wiki/2023-09-Template-Schemas).

#### Job Template

> A modification to [`1.1. Job Template`](https://github.com/OpenJobDescription/openjd-specifications/wiki/2023-09-Template-Schemas#11-job-template)

```diff
  specificationVersion: "jobtemplate-2023-09"
  $schema: <string> # @optional
  extensions: [ <ExtensionName>, ... ] # @optional
  name: <JobName> # @fmtstring
  description: <Description> # @optional
  parameterDefinitions:  [ <JobParameterDefinition>, ... ] # @optional
+ jobOutputDefinitions: [ <JobOutputDefinition>, ... ] # @optional @extension CONTROL_FLOW
  jobEnvironments: [ <Environment>, ... ] # @optional
  steps: [<StepTemplate>, ...]
```

Extension list addition to item 3 (*extensions*): `CONTROL_FLOW` (this RFC), with the rule that a template that lists it
must also list `ENV_PARAMS` and `EXPR` (see [Extension name and dependencies](#extension-name-and-dependencies)). RFC
0013 also lets *steps* hold `<StepLoop>` entries (see [RFC 0013 §Job Template](0013-step-loops.md#job-template) and [RFC
0013 §`<StepLoop>`](0013-step-loops.md#steploop)). New property:

* *jobOutputDefinitions* — The Job's outputs: typed values computed from the Job's parameters and its Steps' outputs,
  for the submitter and other callers to read. See [`<JobOutputDefinition>`](#joboutputdefinition) and
  [Job outputs](#job-outputs). Constraints:
    1. Minimum number of elements: If provided, then this list must contain at least one element.
    2. Maximum number of elements: 50, or 200 with the `FEATURE_BUNDLE_1` extension, the same as for
       *parameterDefinitions* (see [Design Choice 9](#9-job-outputs-are-expressions-over-step-outputs)). The total
       size of the job output values is limited separately ([Job outputs](#job-outputs) item 7).
    3. No two elements in this list may have the same value for the `name` property. Job output names and job
       parameter names are separate namespaces, so a job output may have the same name as a job parameter.

#### `<StepTemplate>`

> A modification to [`3. <StepTemplate>`](https://github.com/OpenJobDescription/openjd-specifications/wiki/2023-09-Template-Schemas#3-steptemplate)

```diff
  name: <StepName>
  description: <Description> # @optional
+ enableIf: <Expression> # @optional @expr bool @extension CONTROL_FLOW
  let: <LetBindings> # @optional @extension EXPR
  dependencies: [ <StepDependency>, ... ] # @optional
+ onFailure: <StepFailurePolicy> # @optional @extension CONTROL_FLOW
  stepEnvironments: [ <Environment>, ... ] # @optional
  hostRequirements: <HostRequirements> # @optional
  parameterSpace: <StepParameterSpaceDefinition> # @optional
  script: <StepScript>
```

```bnf
<StepFailurePolicy> ::= "FAIL" | "CONTINUE"
```

RFC 0012 adds *outputVariables* to this object (see
[RFC 0012 §`<StepTemplate>`](0012-step-output-variables.md#steptemplate)).

New properties:

* *enableIf* — Whether the Step runs. It is RFC 0010's *enableIf* field on a Step (see [Design Choice
  12](#12-enableif-is-rfc-0010s-field-on-more-entities)): an expression field of type `bool`, whose form, type rules,
  and treatment of `null` are those of RFC 0010's Template Schemas §7.6. A `null` result is an error, not an omitted
  field, so a skipped producer's `null` can never silently enable a Step. If it evaluates to `false`, the Step is
  `SKIPPED`: none of its Tasks runs, its Step Environments are not entered, its `Steps.*` symbols are `null`, and it
  satisfies the `dependsOn` of the Steps that depend on it once its own dependencies are satisfied. If omitted, the Step
  is always enabled, and where this RFC says a Step's *enableIf* is `true`, that includes a Step without one. For a Step
  outside a loop's body, it is evaluated at Job creation if its inputs are concrete then, and otherwise at step input
  binding, before anything else of the Step (see [Conditional execution](#conditional-execution-enableif)); a body Step
  of a loop evaluates it for each instance, within the instance's iteration, and never at Job creation. Like every field
  resolved at Job creation or step input binding, it is evaluated in template scope, not in a host context: `path`
  values have POSIX semantics and no path mapping applies (Expression Language §1.2.1). Constraints:
    1. It may reference `Param.*` (except `PATH` and `LIST[PATH]` parameters, which are available only on the worker
       host), `RawParam.*`, `Job.Name`, `Job.EnvNames`, `Step.Name`, and the `Steps.*` symbols of the Step's direct
       dependencies (see [The `Steps.*` scope](#the-steps-scope)). A body Step of a loop may also reference what [RFC
       0013 §The `Loop.*` scope](0013-step-loops.md#the-loop-scope) and [RFC 0013 §`Steps.*` in and around a
       loop](0013-step-loops.md#steps-in-and-around-a-loop) allow.
    2. It may not reference names bound by the Step's own `let`, `Task.*`, or `Session.*`.
* *onFailure* — What a final failure of one of the Step's Tasks does: a failure once the Task is `FAILED` and the
  scheduler has no retry or requeue of it pending or running. `FAIL`, the default, fails the Step, as a failed Task does
  without this field. `CONTINUE` catches the failure: the Step runs all of its Tasks until each has succeeded or failed
  finally, and then ends `SUCCEEDED`, so it satisfies `dependsOn`; its `Output` and `RawOutput` symbols are `null` if
  any Task failed finally; and `Steps.<StepName>.TaskFailed` says which Tasks failed. Canceling and a materialization
  group that fails are not caught. See [Continuing after Task failures](#continuing-after-task-failures-onfailure). A
  `<StepLoop>` has no *onFailure*; a body Step of a loop may have one (see [RFC 0013
  §Failure](0013-step-loops.md#failure)).

Changed semantics of existing properties:

* *dependencies* — A dependency on a `SKIPPED` Step, or on a Step that succeeded with zero Tasks, is satisfied once that
  Step's own dependencies are satisfied, and one on a Step whose *onFailure* is `CONTINUE` that succeeded with failed
  Tasks is satisfied as one on any succeeded Step is (see [`<StepDependency>`](#stepdependency)). Listing a producer
  here is also what makes its `Steps.*` symbols visible to this Step.
* *let*, *hostRequirements*, *parameterSpace*, *stepEnvironments*, *script* — These fields may reference the `Steps.*`
  symbols of the Step's direct dependencies. A format string among them that is resolved at Job creation (not annotated
  `@fmtstring[host]`), or a Step Environment's *enableIf*, is evaluated with its materialization group: at Job creation
  if the Step is outside a loop's body, its *enableIf* is absent or decided `true` then, and every `Steps.*` symbol the
  group reads is concrete then; otherwise at step input binding, or within its iteration for a body Step of a loop. See
  [Step input binding](#step-input-binding) and [When groups are evaluated](#when-groups-are-evaluated). In
  a body Step of a loop, they may also read `Loop.*`, `RawLoop.*`, and the `Steps.*` symbols that RFC 0013 allows (see
  [RFC 0013 §The `Loop.*` scope](0013-step-loops.md#the-loop-scope) and [RFC 0013 §`Steps.*` in and around a
  loop](0013-step-loops.md#steps-in-and-around-a-loop)).

##### `<JobOutputDefinition>`

A `<JobOutputDefinition>` is the object:

```yaml
name: <Identifier>
type: <OutputVariableType>
value: <FormatString> # @fmtstring
description: <Description> # @optional
unit: <OutputVariableUnit> # @optional
# Constraint properties, @optional, as on <OutputVariableDefinition>.
```

Where:

1. *name* — The name by which a caller reads the output. Job outputs are not symbols in any format string of the
   template: nothing in a Job runs after them.
2. *type* — The output's type, from the same vocabulary as
   [`<OutputVariableDefinition>`](0012-step-output-variables.md#outputvariabledefinition), with the same mapping to
   expression types and the same constraint properties (including `objectType` for `PATH` and `LIST[PATH]`).
   `LIST[LIST[INT]]` is allowed.
3. *value* — The value, as a format string whose target type is the expression type of *type*, made optional: an
   expression that reads a conditional Step, or the `Output` of a Step whose *onFailure* is `CONTINUE`, can evaluate to
   `null`, which means the output has no value. It may reference `Param.*` (except `PATH` and `LIST[PATH]` parameters),
   `RawParam.*`, `Job.Name`, `Job.EnvNames`, and the `Steps.*` symbols of any Step of the Job except a loop's body Step
   (see [RFC 0013 §`Steps.*` in and around a loop](0013-step-loops.md#steps-in-and-around-a-loop)), with values whose
   type is or contains `path` read through `RawOutput` and `TaskRawParam`. It may not reference `Step.Name`, `Task.*`,
   `Session.*`, or names bound by `let`.
4. *description* and *unit* — For display, as on `<OutputVariableDefinition>`.
5. Constraint properties — Checked against the value when it is evaluated. A violation fails the Job. A `null`
   value is not checked. A *value* with no `{{ }}` is a literal: template validation converts it to *type* and checks it
   against these properties, and a failure is an error there. Such an output fails Job creation for every input the Job
   could be created with, so RFC 0010's Template Schemas §7.6 rule 6 recommends reporting it before the Job is created;
   here template validation must report it.

There is no `collect`: a job output is evaluated, not reported. See [Job outputs](#job-outputs).

##### `<StepDependency>`

> A modification to [`3.2. <StepDependency>`](https://github.com/OpenJobDescription/openjd-specifications/wiki/2023-09-Template-Schemas#32-stepdependency)

The object is unchanged. With `CONTROL_FLOW`, the dependency is satisfied when the depended-upon Step has completed
successfully (including with zero Tasks, or with failed Tasks under `onFailure: CONTINUE`), or has been `SKIPPED` and
its own dependencies are satisfied. The second condition keeps ordering transitive: if `C` depends on `B` and `B` on
`A`, then `C` never starts before `A` has finished, whether or not `B` runs. A dependency on a Step that failed, or that
can never run because one of its own dependencies failed, is never satisfied, as today.

RFC 0010 evaluates an `environment:` entry's *enableIf*, and checks its keys and values and constraint 7, when the Job
is created. With `CONTROL_FLOW` that is part of the Step's Environment selection, made once the Step's own *enableIf* is
absent or decided `true`, and the checks of its keys, its values (constraint 6), and constraint 7 before Job creation
are made only for a Step known to be enabled (see [`<Environment>`](#environment) item 3). The wiki states this beside
RFC 0010's text, and in the same way beside its other statements that per-Step Environment work is done when the Job is
created (§3.2.1, §3.2.2, §3.3, §3.3.2.1, §3.3.3, §4, §4.5, §7.3.2, §7.4, §7.4.1, and §7.6 rules 5 and 6; see also
[Environment parameters](#environment-parameters)).

##### Task parameter ranges

> A modification to [`3.4.1. <TaskParameterDefinition>`](https://github.com/OpenJobDescription/openjd-specifications/wiki/2023-09-Template-Schemas#341-taskparameterdefinition)
> and to EXPR's [Task Parameter Range Field Extensions](https://github.com/OpenJobDescription/openjd-specifications/wiki/2026-02-Expression-Language#1312-task-parameter-range-field-extensions)

The schema of each `<TaskParameterDefinition>` is unchanged. With `CONTROL_FLOW`, a `range` that is a format string may
reference the `Steps.*` symbols of the Step's direct dependencies. It is part of the Task enumeration group and is
evaluated with that group: at Job creation if the Step is outside a loop's body, its *enableIf* is absent or decided
`true` then, and every `Steps.*` symbol the group reads is concrete then; otherwise at step input binding, or within its
iteration for a body Step of a loop (see [When groups are evaluated](#when-groups-are-evaluated)). The `combination`
expression may not reference `Steps.*`: the shape of a parameter space (which parameters it has and how they combine) is
fixed by the template, even when its size is not.

```yaml
range: "1-{{Steps.VideoToFrames.Output.FrameCount}}"     # INT, a range string
range: "{{Steps.Discover.Output.Keys}}"                  # STRING, a ListExpressionString
range: "{{range(len(Steps.Analyze.Output.Children))}}"   # INT, list[int]; zero Tasks if the list is empty
```

###### Empty parameter spaces

With `CONTROL_FLOW`, a `range` given as a format string may evaluate to an empty list, for any Task parameter type.

* If the Step's `combination` combines that parameter by product (`*`, the default), the parameter space is empty.
* If it combines it by association (`(A, B)`), the usual rule that associated ranges have equal lengths applies: an
  empty range associated with a non-empty one is an error when that range is evaluated, at Job creation or at binding,
  and associated empty ranges give an empty space.

A Step with an empty parameter space has zero Tasks and completes successfully as soon as its own dependencies are
satisfied. Its `Steps.*.Output` and `Steps.*.TaskParam` lists are `[]`, as is its `Steps.*.TaskFailed` if its
*onFailure* is `CONTINUE`.

This applies to list results only. A range string has no empty value: `"1-{{N}}"` with `N = 0` is the range `1-0`,
which §3.4.1.1.1 defines as `[1]` (some implementations reject it instead). An author who wants zero Tasks for
`N = 0` writes `"{{range(1, N + 1)}}"`, which is a valid empty list. A `range` written as a YAML list literal must
have at least one item as written; after its items are evaluated (where EXPR flattens a list-valued item), the
result follows the same rules as a `range` given as a format string, and so may be empty.

###### Range length

With `CONTROL_FLOW`, the 1024-element maximum of §3.4.1 applies to the items of a `range` written as a YAML list
literal, counted as written, and not to the values a format string evaluates to, which follows the rule §3.4.1.1.1
already states for `<IntRangeExpr>`: the number of values is not constrained by this specification, and a scheduler that
needs to bound it does so with its own per-Step or per-Job Task limit (see [Limits](#limits) item 1). Computed fan-out
is the purpose of this extension, and a discovered list of 5,000 object keys is ordinary.

#### `<Environment>`

> An extension of the `<Environment>` *enableIf* that [RFC 0010](0010-environment-parameters.md) adds with
> `ENV_PARAMS`, as RFC 0010's [Extensions specified after this
> one](0010-environment-parameters.md#extensions-specified-after-this-one-non-normative) asks of a later RFC that
> adds an evaluation stage.

The `<Environment>` object is unchanged by this RFC. RFC 0010 gives every `<Environment>`, in Job Environments, Step
Environments, and Environment Templates, an *enableIf*, and gives a Step's `environment:` dependency entries one too
(see [RFC 0010 §Which Sessions enter an Environment](0010-environment-parameters.md#which-sessions-enter-an-environment)
and [§Requesting an Environment from a Step](0010-environment-parameters.md#requesting-an-environment-from-a-step)). RFC
0010 is the only definition of those fields: their form, an expression field of type `bool`; the values they may read;
that an Environment's is decided once per Step that it applies to and for which it is not superseded, with that Step's
Environment parameter values, and an entry's once for its Step, before those values are resolved; what `false` and
`null` mean; and how they interact with `activation`, `exclusiveGroup`, constraint 7, and combined host requirements. A
document can use them only if it lists `ENV_PARAMS`, which a Job Template that lists `CONTROL_FLOW` always does, and an
attached Environment Template need not. A Step's and a loop's *enableIf* are the same kind of field, with the same form
and the same meaning of `false` (see [Design Choice 12](#12-enableif-is-rfc-0010s-field-on-more-entities)). Since the
Job Template lists `ENV_PARAMS`, RFC 0010's rules apply to every submission of a Job Template that lists `CONTROL_FLOW`
(its Template Schemas §7.4.1). These rules extend them, and RFC 0010's rules hold except where these say otherwise:

1. **Scope.** The *enableIf* of a Step Environment may also reference the `Steps.*` symbols of the enclosing Step's
   direct dependencies (see [The `Steps.*` scope](#the-steps-scope)), directly or through the Step's *let* bindings,
   which RFC 0010 lets it read. In a body Step of a loop, it may also reference what
   [RFC 0013 §The `Loop.*` scope](0013-step-loops.md#the-loop-scope) and
   [RFC 0013 §`Steps.*` in and around a loop](0013-step-loops.md#steps-in-and-around-a-loop) allow. No other field that
   RFC 0010 adds gains a scope: the *enableIf* and *hostRequirements* of a Job Environment or an attached Environment,
   and Environment parameter `default`s, read no `Steps.*`, `Loop.*`, or `RawLoop.*`.
2. **`environment:` entries.** An entry's *parameters* values and *enableIf* may not reference `Steps.*`, `Loop.*`, or
   `RawLoop.*`, directly or through a *let* binding that does, however indirectly. So a Step's Environment parameter
   values, and which of the Job's Environments and attached Environments its Sessions enter, depend only on values
   concrete at Job creation and the Step's `Step.Name`, as RFC 0010 says. For a body Step of a loop, `Step.Name` is the
   body Step's `name` in every iteration and every strand (see [RFC 0013 §Terminology](0013-step-loops.md#terminology)),
   so they are the same for every instance of a loop's body Step. `Loop.*` here includes a loop's `Loop.Param.*`.
3. **Environment selection.** The work that RFC 0010 does for one Step at Job creation is that Step's **Environment
   selection**: evaluating its entries' *enableIf*; checking constraint 5 for its enabled entries, rejecting an enabled
   entry with `required: true` that resolves to no Environment (an enabled `required: true` entry whose Environment is
   disabled or superseded for the Step is not an error, as RFC 0010's Template Schemas §3.2 *required* says), and
   rejecting an enabled entry whose name resolves to two or more attached Environments; fixing the set of the Job's
   Environments and attached Environments that apply to the Step, where a disabled entry whose name resolves to several
   attached Environments applies to each of them (RFC 0010's Template Schemas §3.2.1 item 3), and rejecting a disabled
   entry for an Environment whose *activation* is `ALWAYS` as written in its document (a disabled entry for an
   Environment without `ENV_PARAMS` active, which is the Environment of an attached Environment Template that does not
   list `ENV_PARAMS`, has no effect, RFC 0010's Template Schemas §4 item 4); resolving their parameter values, and
   checking constraint 7 for every Environment that applies to the Step, before any of their *enableIf* is evaluated, as
   RFC 0010's Template Schemas §7.4.1 step 5 says; evaluating each one's *enableIf* in the Job's Environment order and
   applying `exclusiveGroup`; rejecting a `false` *enableIf* of an `ALWAYS` Environment; then, for the Environments not
   disabled for the Step, checking constraint 6, which includes the 1024-character limit on a value (RFC 0010's Template
   Schemas §4.5 item 5), for the Step's effective values, including a non-literal `default` that the Step takes, as its
   §3.2.2 and §4.5 item 2 say; resolving each entered Environment's *hostRequirements* with the Step's values,
   discarding those of its requirements that resolve to nothing, rejecting an *anyOf* or *allOf* of its that resolves to
   no values, and checking what remains against RFC 0010's rules for one source of requirements; and combining the
   entered Environments' requirements with each other and checking that combination. These are steps 2 and 4 to 8 of RFC
   0010's ordering of Job creation (its Template Schemas §7.4.1; see [RFC 0010 §Processing stages and expression
   fields](0010-environment-parameters.md#processing-stages-and-expression-fields)), and the checks of its step 3 that
   apply only to enabled entries (items 1 to 3 of its Template Schemas §3.2.1), less what items 4 to 6 place elsewhere:
   the *enableIf* of Step Environments, the checks over the Step's whole set of Environments other than the value
   checks, and everything done with the Step's own host requirements; and less the evaluation once for the Job at the
   ends of steps 6 and 8, which stays at Job creation (the first bullet below). It is part of the Step's enablement
   group: it is made once the Step's own *enableIf* is absent or decided `true`, before any other group. That is at Job
   creation for a Step outside a loop's body whose *enableIf* is absent or decided `true` then, at step input binding
   for one whose *enableIf* is decided later, and within its iteration for each body Step instance of a loop, even for a
   body Step without *enableIf*, since nothing of a body Step is evaluated at Job creation except the evaluation once
   for the Job of the first bullet below. Item 2 makes its inputs concrete by then. An error in it fails the Step at
   once, or fails Job creation if it is made then. RFC 0010's Template Schemas §7.4.1 holds as it says: a rule that the
   extension adds for a document's content applies only to a document that lists it, and when a submission, or a Step's
   Environment selection, has several errors, which of them an implementation reports, and in what order, is not
   specified.
    * **What stays at Job creation.** This RFC 0010 work is done when the Job is created, whatever any Step's
      *enableIf*, before any Step's Environment selection: attaching the Environment Templates and making `Job.EnvNames`
      concrete (step 1); resolving every entry that names no Job Environment against the attached Environments, enabled
      or disabled (step 3), where an entry may resolve to several (Environment selection then rejects the entry if it
      is enabled, and applies it to each if it is disabled); rejecting an `ALWAYS` Environment whose
      *enableIf* is known to be `false` by RFC 0010's Template Schemas §7.6 rule 5 with the values of template
      validation, which template validation already reports where it is given that Environment; and rejecting an
      attached `ALWAYS` or `BY_DEFAULT` Environment that has the name of a Job Environment and a parameter without a
      `default`, which RFC 0010 says always rejects the submission (its Template Schemas §3.2.1 item 4). RFC 0010
      evaluates an entry's *enableIf* before resolving its name; resolving every entry first, as here, gives the same
      result, because disabled entries are resolved too and a disabled entry that matches nothing has no effect.
      RFC 0010's evaluation of an Environment's *enableIf*, and resolution of its *hostRequirements*, once for the Job
      where no Step evaluates or resolves them (its Template Schemas §4 items 5 and 6, and the ends of §7.4.1 steps 6
      and 8) also stays at Job creation, after the Environment selections and groups that Job creation makes. It is made
      for each Job Environment and attached Environment whose *enableIf*, or whose *hostRequirements*, no Step's
      Environment selection made at Job creation evaluates or resolves, and for each Step Environment whose Step's
      remaining group is not evaluated then (item 4), which includes every Step Environment of a body Step of a loop.
      `Steps.*`, `Loop.*`, and `RawLoop.*` are `unresolved[T]` of their types in it, beside the values RFC 0010 makes
      unresolved. A Step whose Environment selection or remaining group comes later still evaluates them with its own
      values.
    * **A `SKIPPED` Step** has no Environment selection. It has no Sessions, so no entry *enableIf* or Environment
      *enableIf* is evaluated for it (the previous bullet says which Environments get the evaluation once for the Job
      instead), and none of the checks of Environment selection or of item 6 is made for it: not
      constraints 5 to 7 (constraint 7 included for an attached Environment whose name two or more attached
      Environments share, whose parameters no enabled entry can supply), not the checks of its Environment parameter
      values, not the `ALWAYS` errors, not combined host requirements, and not the `WRAP_ACTIONS` single-layer rule.
      There are two exceptions, both errors in an
      Environment's definition and reported whatever any Step's *enableIf*: an `ALWAYS` Environment whose *enableIf* is
      known to be `false` before Job creation, reported then or at Job creation (see the previous and next bullets), and
      the attached Environment named like a Job Environment of the previous bullet.
    * **Before Job creation.** Every check that RFC 0010 makes before Job creation is made then whatever any Step's
      *enableIf*, and whatever a loop's *enableIf* and *while*, except the checks whose outcome depends on whether the
      Step runs or on which Environments its Sessions enter. That includes every schema check, every parse, type, and
      scope check (of a value that Job creation may not evaluate, only those that RFC 0010's Template Schemas §7.4.2
      lists), a literal `default`'s type and constraints, an `ALWAYS` Environment whose *enableIf* is known to be
      `false`, and the checks of an entry's form, which do not depend on whether the entry is enabled: RFC 0010's
      constraints 1 to 4, 8, and 9, and that each value is one of the forms of an `<EnvironmentParameterValue>`. (RFC
      0010's Template Schemas §3.2.2 item 4 also holds a disabled Environment to constraint 5, which here is part of
      Environment selection, since it applies only to an enabled entry.) The checks excepted are constraints 5 and 6 for
      an entry, wherever RFC 0010 makes them before Job creation (for example, for an entry that names a Job
      Environment, and constraints 5 and 6 of an external entry when a validator is given the Environment Templates),
      and constraint 6 includes a value's type, such as the rule that a value for a list-typed parameter is a list
      literal or a single `{{ }}` expression (RFC 0010's Template Schemas §3.2.2 item 3), and a value, or a non-literal
      `default` that the Step takes, that fails to resolve or convert (its Template Schemas §3.2.2 item 2); constraint 7
      for an Environment, wherever RFC 0010 checks it before Job creation; the error for a disabled entry that names an
      Environment whose *activation* is `ALWAYS` as written in its document; the rejection of an enabled `required:
      true` entry that resolves to no Environment (its Template Schemas §3.2.1 item 2), and of an enabled entry whose
      name resolves to two or more attached Environments (its item 3), where a validator given the Environment Templates
      makes them; each entered Environment's *hostRequirements* resolved with the Step's values (its Template Schemas
      §3.3), and a conflict in the combined host requirements (its §3.3.3), but not an *anyOf* or *allOf* of the Step's
      own that resolves to no values, which is an error in the Step's own field (see [Validation](#validation) item 10);
      and the checks over a Step's whole set of Environments. An error in an entry's or an Environment's *enableIf*
      itself, such as a type error or an evaluation error that holds whatever values it reads, is not excepted, nor is
      an error in an Environment's fields that RFC 0010 checks whether or not any Step enters it, such as a literal
      `default`, nor an error that holds whatever the Environment's values in a field that Job creation evaluates for a
      Step or once for the Job whatever any Step's *enableIf*, which are its *enableIf* and *hostRequirements* (RFC
      0010's Template Schemas §7.4.2). An Environment's *hostRequirements* and non-literal `default`s, like an entry's
      values, are resolved per Step, so an error that depends on the Step's values, such as an `Env.Param.*` value of
      the Step's that does not convert, is excepted above; an error in an Environment's form or literal text (text
      outside `{{ }}`), such as a list `default` that is not a single `{{ }}` expression (RFC 0010's Template Schemas
      §4.5 item 1), a literal capability name, amount, or attribute value that its field rejects, or two literal
      requirements with the same name (RFC 0010's Template Schemas §3.3 constraints 3 and 4), is not. The attached
      Environment named like a Job Environment of the first bullet is not excepted: a validator given the Environment
      Templates reports it whatever any Step's *enableIf*. RFC 0010 reports some of them early only once Job creation
      fails with them for every input the Job could be created with (its Template Schemas §7.6 rule 6, read with the
      Step's Environment selection failing, at Job creation or later, in place of Job creation failing). Each of them is
      made before Job creation only for a Step known to be enabled, and otherwise in the Step's Environment selection,
      except that the checks over the Step's whole set of Environments are made as item 6 says and a conflict between
      the Step's own host requirements and its Environments' when its host selection group is evaluated, as item 5 says;
      or never if the Step is skipped. This list has no separate entry for an Environment *enableIf* that reads a
      missing value. RFC 0010 rejects a missing value under constraint 7, which is checked before any Environment's
      *enableIf*, and a value that an *enableIf* reads but that does not resolve or convert under constraint 6 (its
      Template Schemas §3.2.2 item 2), and both are deferred above. Apart from the schema checks and the checks of form
      and literal text that this bullet makes whatever any *enableIf*, such as a literal *allOf* of RFC 0010's Template
      Schemas §3.3.2.1, and the limits of items 1 and 2 on what a value may reference, directly or through a *let*
      binding, which are made whatever any *enableIf* too, a *value that Job creation may not evaluate* is checked
      before Job creation only for the errors that RFC 0010's Template Schemas §7.4.2 lists, as that section says for a
      value that may not be evaluated, where a symbol that the field's scope does not provide is undefined for it. It is
      evaluated with the target type that §7.4.2 gives a value of the `ENV_PARAMS` extension. Such a value is one that
      §7.4.2 lists or one of these, which with `CONTROL_FLOW` are values that may not be evaluated too, in place of
      §7.4.2's sentence that every other value is certainly evaluated: an entry's value in a Step not known to be
      enabled, whatever the *activation* of the Environment it names; a non-literal `default` that a Step not known to
      be enabled may take and no Step known to be enabled is known to take, where a Step may take the `default` when its
      Sessions may enter the Environment, defined below, and no entry of the Step for the Environment both gives the
      parameter a value and has an *enableIf* that is absent or known to be `true`, and is known to take the `default`
      when the Step is known to enter the Environment, as the bullets of RFC 0010's Template Schemas §4 on what is known
      before the Job is created and the paragraph after them say, and none of its entries for the Environment gives the
      parameter a value. A Step's Sessions may enter an Environment unless those bullets and that paragraph say they are
      known not to enter it, except that they never enter an `ON_REQUEST` Environment that none of the Step's entries
      names, where an entry names each Environment its name resolves to (RFC 0010's Template Schemas §3.2.1), so that no
      entry names an attached Environment that has a Job Environment's name (its §3.2.1 item 4). In deciding whether a
      Step may take or is known to take a `default`, or may enter or is known to enter an Environment, the Step's own
      *enableIf*, and for a body Step its loop's *enableIf* and *while*, do not count. Wherever those bullets are used,
      and in the exception just given for an `ON_REQUEST` Environment that none of the Step's entries names, an entry
      whose *enableIf* is absent or known to be `true` and whose name resolves to two or more attached Environments is
      read, for each of them, as if the Step had no entry for it, whatever their *exclusiveGroup*: it names and requests
      none of them, and a `BY_DEFAULT` one is known to be entered, or not, as it would be without the entry. The Step's
      Environment selection, if it is made, rejects such an entry (RFC 0010's Template Schemas §3.2.1 item 3). A
      `default` that §7.4.2 says a Step certainly uses for the Environment's own *enableIf* is not one of these when
      that Step is known to be enabled, since the Step's Environment selection evaluates it whatever any *enableIf*
      gives. A Step known to be enabled whose Sessions are known to enter an `ALWAYS` Environment but for its *enableIf*
      is also known to enter it here, and to take its `default` where none of the Step's entries for it gives the
      parameter a value, whatever that *enableIf*, since an `ALWAYS` Environment cannot be disabled (RFC 0010's Template
      Schemas §3.2.2 item 6): the Step's values for the Environment are resolved before its *enableIf* is evaluated (its
      §7.4.1 steps 5 and 6), and a `false` result is an error in the Step's Environment selection. This decides only
      whether a `default` is one of the values added here: one that §7.4.2 counts as a value that may not be evaluated
      (case 4) still is one. Every other entry value and non-literal `default`, and every Environment's
      *hostRequirements*, is checked before Job creation as RFC 0010 checks it, with the checks it makes for each Step
      made, as above, only for a Step known to be enabled, so a template in which every Step is known to be enabled is
      checked as it is without this RFC. RFC 0010 itself checks a non-literal `default`'s resolved value only for the
      Steps that take it (its Template Schemas §4.5 item 2). An Environment's *hostRequirements* are never a value that
      Job creation may not evaluate, since Job creation resolves them whatever any Step's *enableIf*, so `min:
      '{{[1]}}'` in the *hostRequirements* of an `ON_REQUEST` Job Environment that only a Step with `enableIf:
      Param.Run` requests is reported before Job creation, as it is when no Step requests it, while an error that
      depends on a Step's values is made, as above, only for a Step known to be enabled.
    * **Known to be enabled.** A Step is known to be enabled before Job creation when its *enableIf* is absent or known
      there to be `true`, as RFC 0010's Template Schemas §7.6 rule 5 says, with `Steps.*`, `Loop.*`, and `RawLoop.*`
      among the values not yet known. So, with a BOOL Job Parameter `F`, `true`, `"true"`, and `"Param.F or true"` are
      known to be `true`, and `"Param.F"` and `"Steps.A.Output.Ok"` are not. A body Step of a loop is known to be
      enabled when, in addition, the loop's *enableIf* is absent or known to be `true`, and the loop has no *while* or a
      *while* known to be `true`, so that it runs at least once. This is RFC 0010's rule that what a check depends on
      includes what decides whether it applies (its Template Schemas §7.4), with the Step's own *enableIf*, and for a
      body Step the loop's *enableIf* and *while*, among what it depends on: a skipped Step is held to none of these
      checks. Making them before Job creation only for a Step known to be enabled is in place of its §7.6 rule 6 for
      these checks: they are not reported then for a Step that is not known to be enabled, even where its *enableIf* is
      `true` for every input, such as `"Param.F or not Param.F"`. For a Step known to be enabled, rule 6 is read with
      the Step's Environment selection failing, at Job creation or later, in place of Job creation failing. Being known
      to be enabled decides only which checks are made before Job creation. A Step's *enableIf* is still evaluated only
      once its inputs are concrete, so a Step whose *enableIf* is `"Steps.A.Output.Ok or true"` is `PENDING_INPUTS` at
      Job creation and makes its Environment selection at step input binding. From Job creation on, the checks of
      Environment selection are made when it is made, even where one of them would already hold at an earlier stage. RFC
      0010's statements that a check is made at the first stage at which everything it depends on is known (its Template
      Schemas §7.4), and that an error should be reported before Job creation once it can be shown (its §7.6 rule 6),
      apply to them only before Job creation, and then only for a Step known to be enabled, with rule 6 read as above.
      RFC 0010's Template Schemas §4 item 4 says when the `ALWAYS` errors are reported; that is replaced too, before and
      after Job creation: they are reported at template validation where the "Before Job creation" bullet makes them, at
      Job creation where the "What stays at Job creation" bullet makes them, and otherwise when the Step's Environment
      selection is made, which is at Job creation only for a Step outside a loop's body whose *enableIf* is absent or
      decided `true` then. The checks of item 6 are made as item 6 says.
4. **Step Environments.** The *enableIf* of a Step Environment is evaluated in the Step's remaining group (see
   [Materialization groups](#materialization-groups)), before that Environment's TEMPLATE-scope format strings, rather
   than in the Step's Environment selection. Those format strings are the fields of its *script* that are resolved
   before its Sessions run, which with `FEATURE_BUNDLE_1` are its Actions' *timeout* and *cancelation*. If the
   *enableIf* is `false`, they are not evaluated, so an error in one of them does not fail the Step. That is its
   evaluation for the Step. Where item 3 says, it is also evaluated once for the Job at Job creation, whatever the
   Step's *enableIf*, and for a body Step the loop's *enableIf* and *while*; that evaluation is not part of any of the
   Step's groups and decides nothing for the Step. This RFC decides this for a Step Environment because its fields may
   read the `Steps.*` symbols that disabled it, such as the `null` outputs of a skipped producer, and evaluating them
   would fail the Step for an Environment it never enters. It is an exception to RFC 0010's rule that an Environment's
   fields resolved when the Job is created are resolved and checked whether or not it is disabled for any Step (its
   Template Schemas §3.2.2, the paragraph after item 6), and it covers only those fields of a Step Environment. A Job
   Environment's and an attached Environment's are resolved and checked as that rule says, since they read no `Steps.*`
   (see [The `Steps.*` scope](#the-steps-scope)), and RFC 0010 makes `Env.Param.*` unavailable in an Action's *timeout*
   and *cancelation* (its Template Schemas §4 and §7.3.1), so they read only values known when the Job is created (see
   Open Question 15). Template validation still reports an error in a Step Environment's fields that it can compute,
   such as a *timeout* of `"{{1 - 1}}"`, whatever this Environment's *enableIf*, the Step's, and for a body Step the
   loop's *enableIf* and *while* (see [Validation](#validation) item 10 and Open Question 16). The Step's *let* bindings
   are still evaluated, since the remaining group uses every binding, so a binding that only a disabled Step Environment
   needs must itself allow for the missing value, for example with `or`. RFC 0010 permits none of `activation`,
   `exclusiveGroup`, *hostRequirements*, and *envParameterDefinitions* on a Step Environment, so this later decision
   changes no Environment parameter value, supersession, constraint 7 result, or host requirement. A failure, including
   a `null` result, fails the Step at once, or fails Job creation if the group is evaluated then.
5. **Combined host requirements.** A Step's own *hostRequirements* may be evaluated at step input binding, so its
   combined host requirements ([RFC 0010 §Host requirements](0010-environment-parameters.md#host-requirements)) are
   completed when its host selection group is evaluated: the Step's own requirements that resolve to nothing are
   discarded (RFC 0010's Template Schemas §7.4.1 step 8), an *anyOf* or *allOf* of its own that resolves to no values is
   rejected, and so is an *allOf* of its own for `attr.worker.os.family` or `attr.worker.cpu.arch` that resolves to
   more than one value (its §3.3.2.1), and the rest are combined with the Environments' requirements that its
   Environment selection combined, and the result is checked. A conflict among the Environments' requirements alone is
   found earlier, by Environment selection. The Step's **host requirements are known** (see
   [Terminology](#terminology)) when its combined host requirements are. The checks are RFC 0010's (its Template
   Schemas §3.3.3), including that an implementation may reject combined requirements that name more distinct
   capabilities than a limit it documents, which must be at least 50, counting a capability that several sources name
   once. A failure fails the Step at once, or fails Job creation if the group is evaluated then.
6. **Checks over a Step's whole set of Environments.** A check over the whole set of Environments a Step's Sessions
   enter (in step 7 of RFC 0010's Template Schemas §7.4.1, other than the value checks), such as the `WRAP_ACTIONS`
   single-layer rule, needs the Step Environments the Step enters, which are known once its remaining group has been
   evaluated. From Job creation on, the check MUST be made no later than the group that decides it is evaluated, and
   SHOULD be made as soon as its outcome is determined, even where an *enableIf* it depends on is not yet known (in
   place of RFC 0010's Template Schemas §7.4 sentence that such a check need not be made), but not before the Step's
   Environment selection is made. The group that decides it is the first whose evaluation determines its outcome, and at
   the latest the remaining group. This matches [Design Choice
   10](#10-step-input-binding-is-progressive-and-records-facts-rather-than-states): evaluating a group as soon as its
   values exist is a SHOULD, so the check can be required only by the group, and asked for as soon as its outcome is
   known. For a Step outside a loop's body whose *enableIf* is absent or decided `true` at Job creation, that can be
   when the Job is created. For a body Step of a loop, nothing beyond item 3's Job-level work is done at Job creation,
   so the check is made for each instance, at the earliest when its Environment selection is made. Its outcome is
   determined when it holds, or fails, whatever every *enableIf* whose value is not yet known resolves to, the Step's
   own included; and since it is not made before the Step's Environment selection, from Job creation on a violation is
   never reported before the Step's own *enableIf* is decided `true`. An *enableIf* not yet evaluated is known when RFC
   0010's Template Schemas §7.6 rule 5 says, with each value not yet concrete taken as `unresolved`, so a literal `true`
   or `false` is known, and so is a Step Environment's *enableIf* such as `"Steps.A.Output.Ok or true"`. Before Job
   creation, item 3 applies. A violation fails the Step at once, or fails Job creation if it is found then.
7. **Sessions.** RFC 0010's rule that a Session runs a Step's Tasks only if it entered exactly that Step's Environments,
   each with values *equal* to that Step's effective values as RFC 0010's Template Schemas §3.2.2 defines equality, is
   unchanged. Which Step Environments a Step enters is part of its set of Environments, so a Step Environment's
   *enableIf* can decide which Sessions may run the Step's Tasks. No Task of a Step is dispatched before the Step is
   bound, by which time its Environment selection and every Step Environment *enableIf* are decided, so the rule is
   applied to a fixed set, as RFC 0010 says. By items 1 and 2, the instances of one body Step have the same Job
   Environments, attached Environments, and Environment parameter values in every iteration and every strand; their Step
   Environments may differ, since a Step Environment's *enableIf* may read `Loop.*` (see [RFC 0013
   §Sessions](0013-step-loops.md#sessions)).
8. **`exclusiveGroup`.** It is applied per Step within the Step's Environment selection, as RFC 0010 says (its
   Template Schemas §4 *exclusiveGroup*, which also says what of a superseded Environment is still evaluated for the
   Step), and a `SKIPPED` Step evaluates none of them (item 3). Every member of a group is a Job Environment or an
   attached Environment, so by items 1 and 2 which member a Step enters never depends on run-time data, and a Step
   Environment *enableIf* decided later never changes it.

`Job.EnvNames` is unchanged: it lists the Job's Environments whether or not any Step enters them, and is concrete at Job
creation before anything else is evaluated. RFC 0010 makes it available, except in an Environment parameter `default`
and the Job's `name`, in every format string and expression field resolved at Job creation or later, so the fields
this RFC and RFC 0013 add may read it too: a Step's and a loop's *enableIf*, a loop's other expressions, and a job
output's *value*.

A `<StepLoop>` (RFC 0013) has no Sessions, so it has no Environment selection, and its `dependencies` may not have an
`environment:` entry. The body Steps of a loop may have them.

> **TODO (deferred): `Steps.*` in an `environment:` entry.** A Step could choose an Environment's parameter values or
> enablement from a producer's output, such as the packages a probe Step found. Item 2 forbids it in this draft,
> because the Step's Environment selection would then depend on run-time data, could differ between loop iterations,
> and could not be checked from the templates before submission (see [Design Choice
> 11](#11-an-environments-enableif-extends-rfc-0010s)). Allowing it later is backward compatible.

> **TODO (deferred): `enableIf` on individual host requirements.** #81 proposed it for CPU-only vs. GPU templates
> (U7). EXPR already covers that case: an amount requirement's `min` can be computed (a `min` of `0` imposes nothing)
> and an attribute requirement's `anyOf` list can be computed. Adding *enableIf* to `<AmountRequirement>` and
> `<AttributeRequirement>` later is backward compatible.

#### Format strings

> A modification to [`7.3. Format Strings`](https://github.com/OpenJobDescription/openjd-specifications/wiki/2023-09-Template-Schemas#73-format-strings)

##### The `Steps.*` scope

CONTROL_FLOW adds five symbol families to the value references of §7.3.1. The `Raw` forms relate to the others as
`RawParam.*` relates to `Param.*`:

| Value | Type | Description |
|---|---|---|
| `Steps.<StepName>.Output.<VarName>` | See below | The value of output variable `<VarName>` of Step `<StepName>`. A `PATH` value has the consuming Session's path mapping rules applied. |
| `Steps.<StepName>.RawOutput.<VarName>` | As `Output` | The same value with no path mapping applied: a `PATH` value in the submission path context (see [RFC 0012 §Path values](0012-step-output-variables.md#path-values)). For other types, identical to `Output`. |
| `Steps.<StepName>.TaskParam.<ParamName>` | See below | The value of Task parameter `<ParamName>` for every Task of Step `<StepName>`, in iteration order. A `PATH` value has the consuming Session's path mapping rules applied. |
| `Steps.<StepName>.TaskRawParam.<ParamName>` | As `TaskParam` | The same values with no path mapping applied. For other types, identical to `TaskParam`. |
| `Steps.<StepName>.TaskFailed` | See below | Whether each Task of Step `<StepName>` had failed finally when the Step completed, for a Step whose *onFailure* is `CONTINUE`; it changes later only as [RFC 0012 §Retries and re-runs](0012-step-output-variables.md#retries-and-re-runs) says (see [Continuing after Task failures](#continuing-after-task-failures-onfailure)). For a Step with a *parameterSpace*, one element per Task in iteration order, aligned with `TaskParam`. It has no `Raw` form: it holds no paths. |

**Types.** Let `T` be the expression type of one Task's value of output `<VarName>` (from the table in
[RFC 0012 §`<OutputVariableDefinition>`](0012-step-output-variables.md#outputvariabledefinition)), and `U` the expression type of Task parameter
`<ParamName>` for one Task:

| Producer `<StepName>` | `Steps.<StepName>.Output.<VarName>` | `Steps.<StepName>.TaskParam.<ParamName>` | `Steps.<StepName>.TaskFailed` |
|---|---|---|---|
| no `parameterSpace`, no `enableIf` | `T`, or `T?` with `onFailure: CONTINUE` | (validation error: no Task parameters) | `bool` |
| no `parameterSpace`, has `enableIf` | `T?` | (validation error) | `bool?` |
| has `parameterSpace`, no `enableIf` | `list[T]`, or `list[T]?` with `onFailure: CONTINUE` | `list[U]` | `list[bool]` |
| has `parameterSpace`, has `enableIf` | `list[T]?` | `list[U]?` | `list[bool]?` |

`TaskFailed` is available only for a producer whose *onFailure* is `CONTINUE`. For any other Step, including a loop, a
reference to it is a validation error. The `RawOutput` and `TaskRawParam` forms have the same types as `Output` and
`TaskParam`. `U` is `int`, `float`, `string`, or `path` for a Task parameter of type `INT`, `FLOAT`, `STRING`, or
`PATH`. For a `CHUNK[INT]` Task parameter, `U` is `int`: the list has one element per Task, not per chunk, because the
Tasks of a Step are defined before they are grouped into chunks.

Element `i` of an `Output` list, element `i` of every `TaskParam` list, and element `i` of the `TaskFailed` list of the
same Step belong to the same Task: the `i`-th Task in the Step's parameter-space iteration order (see
[Reductions](#reductions)).

A loop's outputs have types of their own, given by their *collect* mode and by whether the loop has *while*,
*enableIf*, or a *parameterSpace*: for example `T?` for a `LAST` output of a loop with *while*, which is `null` after
zero iterations, and `list[T]` for a `LAST` output of a loop with *until* and a *parameterSpace*, one element per
strand. A loop with a *parameterSpace* also has `TaskParam` and `TaskRawParam` symbols, typed as a Step's are. See
[RFC 0013 §`Steps.*` in and around a loop](0013-step-loops.md#steps-in-and-around-a-loop).

**Where available.** A `Steps.<StepName>.*` symbol is available in a format string or expression field of Step `S`,
including the *enableIf* of one of its Step Environments, if and only if all of the following hold:

1. `S` lists `<StepName>` in its own `dependencies` as a whole-Step dependency. A transitive dependency is not
   enough, and with `TASK_DEPENDENCIES` a dependency that selects a subspace of the producer's Tasks is not enough.
2. `<StepName>` is not `S` itself.
3. The format string or expression field is in one of `S`'s *enableIf*, *let*, *hostRequirements*, *parameterSpace* Task
   parameter `range`s and the other format strings of *parameterSpace*, *stepEnvironments* (any format string, and their
   *enableIf*), *script*, or, with `TASK_DEPENDENCIES`, the subspace ranges of its *dependencies* (see [Composition with
   `TASK_DEPENDENCIES`](#composition-with-task_dependencies)).

For a Step in a loop's body, for a loop's own expressions, and for the Steps and job outputs that read a loop, these
rules, including the job output rule below, are modified by
[RFC 0013 §`Steps.*` in and around a loop](0013-step-loops.md#steps-in-and-around-a-loop).

In addition, the *value* of a [`<JobOutputDefinition>`](#joboutputdefinition) may read the `Steps.*` symbols of any
Step of the Job except a loop's body Step, with no dependency required (see [Job outputs](#job-outputs)).

`Steps.*` is not available in the Job Template's `name`, in `jobEnvironments`, in `parameterDefinitions`, in a
`combination` expression, or anywhere in an Environment Template.

A `PATH` or `LIST[PATH]` value of `Steps.<StepName>.Output.<VarName>` or `Steps.<StepName>.TaskParam.<ParamName>` is
available only in format strings resolved on the worker host (`@fmtstring[host]`), as `PATH` `Param.*` values are,
because path mapping depends on the consuming Session. Format strings and expression fields resolved earlier, including
the materialization expressions (a Step's *enableIf* among them, and a Step Environment's) and job output *value*s, use
`RawOutput` and `TaskRawParam` instead, as they use `RawParam.*` for a job parameter. A consumer's `PATH` Task parameter
whose `range` comes from `RawOutput` or `TaskRawParam` holds submission-context values, and its `Task.Param.*` is mapped
forward on the worker host, as a range from `RawParam.*` is.

`<StepName>` must be an `<Identifier>`: a Step whose name is not of that form cannot be referenced through `Steps.`
(the Step itself is still valid). `<VarName>` must name an output declared by the Step, and `<ParamName>` a Task
parameter of the Step.

**Concreteness.** At template validation every `Steps.*` symbol is an `unresolved` value of the type above, so every
expression that uses one is type-checked by EXPR's existing progressive evaluator. The value becomes concrete:

* `Steps.<StepName>.Output.<VarName>` and `RawOutput.<VarName>` — when Step `<StepName>` is terminal and has not
  failed: `SUCCEEDED` (with the values of all of its Tasks, or `null` if its *onFailure* is `CONTINUE` and one of its
  Tasks failed finally) or `SKIPPED` (with the value `null`).
* `Steps.<StepName>.TaskFailed` — at the same time as `Output`: when Step `<StepName>` is `SUCCEEDED` (with whether
  each Task failed finally) or `SKIPPED` (with the value `null`).
* `Steps.<StepName>.TaskParam.<ParamName>` and `TaskRawParam.<ParamName>` — when Step `<StepName>`'s Tasks are
  known (its *enableIf* is `true` and its Task enumeration group has evaluated) or it is `SKIPPED` (with the value
  `null`), which can be before it is bound. For a producer whose *enableIf* and Task enumeration group have inputs
  that are concrete at Job creation, that is at Job creation.

##### Template processing stages

> A modification to [`7.4. Template Processing Stages`](https://github.com/OpenJobDescription/openjd-specifications/wiki/2023-09-Template-Schemas#74-template-processing-stages)

| Stage | When | Known Values | Unknown Values | What Happens |
|---|---|---|---|---|
| **Template validation** | as today | as today | as today, and `Steps.*` | With `CONTROL_FLOW`: `Steps.*` symbols are `unresolved` with the types of [The `Steps.*` scope](#the-steps-scope), and every template-validation rule of [Validation](#validation) and of [RFC 0012 §Validation](0012-step-output-variables.md#validation) and [RFC 0013 §Validation](0013-step-loops.md#validation) is checked. |
| **Job creation** | as today | as today, and the `Steps.*` symbols that are concrete then, other than the `Output` and `TaskParam` forms of a value whose type is or contains `path`; each Step's Environment parameter values, set of Job and attached Environments, and their host requirements only once its Environment selection is made | as today, and `Steps.*` symbols that are not yet concrete; every `Steps.*`, `Loop.*`, and `RawLoop.*` symbol in the evaluation once for the Job of an Environment's *enableIf* or *hostRequirements* (see [`<Environment>`](#environment) item 3); and the `Output` and `TaskParam` forms of every `Steps.*` value whose type is or contains `path`, which only format strings resolved on the worker host read; a Step's Environment parameter values, set of Job and attached Environments, and their host requirements, for a Step whose Environment selection is not made at Job creation | With `CONTROL_FLOW`, in Step dependency order: every Step's *enableIf* whose inputs are concrete is evaluated, and for each Step whose *enableIf* is then absent or decided `true`, its Environment selection (see [`<Environment>`](#environment)) and every materialization group whose inputs are concrete; a failure fails Job creation. After these, the evaluation once for the Job of an Environment's *enableIf* and *hostRequirements* that [`<Environment>`](#environment) item 3 keeps at Job creation is made. Nothing of a loop's body Steps is evaluated, except the evaluation once for the Job of an Environment's *enableIf* and *hostRequirements* that [`<Environment>`](#environment) item 3 keeps at Job creation: they are bound per iteration (see [RFC 0013 §Template processing stages](0013-step-loops.md#template-processing-stages)). A Step all of whose groups evaluate is bound now; every other Step that is not `SKIPPED` enters `PENDING_INPUTS`, possibly with its Tasks or host requirements already known. A job output that reads no unresolved `Steps.*` is evaluated. |
| **Step input binding** (new, `CONTROL_FLOW` only) | Per materialization group of a Step, once its inputs are concrete (with `TASK_DEPENDENCIES`, the Task graph group also once the Tasks of every Step its subspace dependencies name are known), with *enableIf* first | Every document of the submission, `Param.*` other than PATH and LIST[PATH], `RawParam.*`, `Job.Name`, `Step.Name`, the value of each format string not annotated `@fmtstring[host]` once it is resolved, the referenced `Steps.*` other than the `Output` and `TaskParam` forms of a value whose type is or contains `path`, `Job.EnvNames`, and, once the Step's Environment selection is made, its effective values (`Env.RawParam.*`, and `Env.Param.*` other than PATH and LIST[PATH]) | `Task.*`, `Session.*`, `Env.File.*`; `Env.Param.*` of PATH and LIST[PATH] type; every other `Steps.*` value; the effective values of a Step whose Environment selection is not yet made; the value of each format string annotated `@fmtstring[host]` that contains a `{{ }}` expression; the Worker Host and its path mapping rules; `Param.*` of PATH and LIST[PATH] type, and the `Output` and `TaskParam` forms of every `Steps.*` value whose type is or contains `path`, which only format strings resolved on the worker host read | The group's expressions are evaluated and checked. *enableIf* `false` makes the Step `SKIPPED`, and `true` is followed at once by the Step's Environment selection; Task enumeration makes its Tasks known; host selection makes its host requirements known; a failure makes it `FAILED` at once; when every group has evaluated, it is bound and `READY`. See [Step input binding](#step-input-binding). |
| **Job output evaluation** (new, `CONTROL_FLOW` only) | Per job output, once every `Steps.*` symbol its *value* references is concrete | Every document of the submission, `Param.*` other than PATH and LIST[PATH], `RawParam.*`, `Job.Name`, the value of each format string not annotated `@fmtstring[host]` once it is resolved, the referenced `Steps.*` other than the `Output` and `TaskParam` forms of a value whose type is or contains `path`, `Job.EnvNames` | `Step.Name`, `Task.*`, `Session.*`, every `Env.*` value, every other `Steps.*` value, the value of each format string annotated `@fmtstring[host]` that contains a `{{ }}` expression; the Worker Host and its path mapping rules; `Param.*` of PATH and LIST[PATH] type, and the `Output` and `TaskParam` forms of every `Steps.*` value whose type is or contains `path`, which only format strings resolved on the worker host read | The output's *value* is evaluated, converted, and checked; a failure fails the Job, or Job creation if the output is evaluated then. See [Job outputs](#job-outputs). |
| **Task execution** | as today | as today, and the `Steps.*` symbols of the Step's direct dependencies | *(none)* | As today. With `CONTROL_FLOW`, the runtime processes `onRun`'s output directives as they are printed, reverse-maps `PATH` values, and commits the values when the Task succeeds. |

### Modifications to the Expression Language

CONTROL_FLOW adds no types, functions, or operators to EXPR, and no new kind of field: a Step's and a loop's
*enableIf*, and a loop's *while* and *until* (RFC 0013), are expression fields as RFC 0010 defines them. It adds:

* The `Steps` root symbol and its `Output`, `RawOutput`, `TaskParam`, `TaskRawParam`, and `TaskFailed` members, with the
  types and scopes of [The `Steps.*` scope](#the-steps-scope).
* The empty-list rule of [Empty parameter spaces](#empty-parameter-spaces) and the rule of [Range length](#range-length)
  for Task parameter ranges, with a note after its §1.3.12 sentence on a range list's minimum and maximum number of
  elements that points to them.
* Two notes in its Progressive Expression Evaluation, at template validation and after Job parameter binding, which
  point to the Template Schemas §7.4 table: its template validation row for which errors are reported before a Step is
  known to run or in a value that Job creation may not evaluate, and its Job creation row and the rows after it for
  which expressions are evaluated after Job creation (see [Validation](#validation) item 10 and [When groups are
  evaluated](#when-groups-are-evaluated)).
* A validation warning. EXPR discards a `null` silently in three places (§1.3.2 of the Expression Language): an
  interpolation with text around it becomes the empty string, so `"--size {{Steps.P.Output.X}}"` becomes `"--size "`; a
  list item (such as an entry of `args`) is dropped; and an optional field is omitted. An implementation of template
  validation MUST emit a warning (not an error) for every interpolated expression in one of those three positions whose
  static type includes `nulltype` and that references, directly or through a `let` binding, a `Steps.*` symbol of a
  conditional Step, an `Output` or `RawOutput` symbol of a Step whose *onFailure* is `CONTINUE`, or a `LAST` output of a
  loop with *while*, whose type is `T?` (see [RFC 0013 §`Steps.*` in and around a
  loop](0013-step-loops.md#steps-in-and-around-a-loop)). The warning names the expression and suggests a conditional
  expression or an `or` default. An expression whose type has no `nulltype`, such as `'frames only' if x == null else
  string(x)`, draws no warning. Nor does an expression field such as *enableIf*, or a loop's *while* or *until*: it
  interpolates nothing, and its target type, `bool`, does not admit `nulltype`, so a `null` result is an error (RFC
  0010's Template Schemas §7.6 rule 2).

Symbol collection (RFC 0005) is how an implementation finds a Step's `Steps.*` references, both to check them and to
decide whether the Step needs step input binding and what the inputs of each of its materialization groups are.

> **TODO (deferred): functions for correlating results.** Finding the Task that produced the best value currently
> needs a comprehension over indices (see the sweep example). `argmin(list[T]) -> int` and `argmax`, or a list
> `index(list, item)`, would make it direct. They are a change to RFC 0006 and don't depend on this RFC.

### Step input binding

#### Materialization expressions

A Step's **materialization expressions** are its format strings and expression fields that the scheduler must evaluate
to know whether the Step runs, what its Tasks are, which hosts can run them, and how to run them. They are all of the
Step's format strings that are resolved at Job creation today (those not annotated `@fmtstring[host]`), plus its new
*enableIf*, the *enableIf* of its Step Environments, and the expression fields and format strings of RFC 0010 that its
Environment selection evaluates (see [`<Environment>`](#environment) item 3). Format strings resolved on the worker host
are not materialization expressions, even if they reference `Steps.*`: a Step's `dependencies` already guarantee that
the values they read are concrete before any of its Tasks runs.

#### Materialization groups

A Step's materialization expressions are divided into **materialization groups**, which are evaluated separately.
When more than one group can be evaluated at the same moment, they are evaluated in this order:

1. **Enablement:** *enableIf*, and, once it is `true`, the Step's Environment selection (see
   [`<Environment>`](#environment) item 3).
2. **Task enumeration:** the `range` of each Task parameter in *parameterSpace*, in declaration order, then the other
   format strings of *parameterSpace* (with `TASK_CHUNKING`, the `chunks` fields such as `defaultTaskCount`).
3. **Host selection:** the format strings of *hostRequirements*, and the forming and checking of the Step's combined
   host requirements (see [`<Environment>`](#environment) item 5).
4. **Task graph** (with `TASK_DEPENDENCIES` only): the subspace ranges of its *dependencies* and the checks of the
   Task-level dependency graph built from them (see
   [Composition with `TASK_DEPENDENCIES`](#composition-with-task_dependencies)).
5. **Remaining:** every other materialization expression: for each of its *stepEnvironments*, in order, its *enableIf*
   and then, unless that is `false`, its TEMPLATE-scope format strings; the TEMPLATE-scope format strings of its
   *script*, such as an action's `timeout` and `cancelation` fields; and a format string that a future extension adds to
   a Step and that is resolved at Job creation, unless that extension places it in another group.

*let* is not a group of its own. A group **uses** the *let* bindings that its format strings and expression fields
reference, and the bindings that those reference, transitively. The remaining group uses every *let* binding of the
Step, so that a binding read only by host-scope fields is still evaluated before any of the Step's Tasks is dispatched,
as every *let* binding is today. Each binding is evaluated once, when the first group that uses it is evaluated, and
later groups reuse its value. A group evaluates the bindings it uses in declaration order, so a binding is never
evaluated before one it reads, but a later binding may be evaluated before an earlier one that it doesn't read. A Step's
*enableIf* may not reference *let* (see [`<StepTemplate>`](#steptemplate)). The enablement group's Environment selection
uses the bindings that the Step's `environment:` entries reference, which read no `Steps.*` symbol (see
[`<Environment>`](#environment) item 2), so the group's inputs are those of the Step's *enableIf*.

A group's **inputs** are the `Steps.*` symbols that its format strings and expression fields reference, directly or
through the *let* bindings it uses. The inputs of the Task graph group also include those of the Task enumeration group,
because its subspace ranges are evaluated once per Task of the materialized parameter space, and the group also waits
until the Tasks of every Step that one of its subspace dependencies names are known, because its out-of-range check
needs them. Because nothing else of a Step is evaluated before its *enableIf* is decided, the inputs of every group
other than enablement also include those of the enablement group, and such a group is evaluated only once *enableIf* is
`true`. A group that has no format strings or expression fields and uses no *let* binding, such as the host selection
group of a Step without *hostRequirements*, has no inputs of its own and evaluates trivially once *enableIf* is `true`.

#### How a Step is bound

Step input binding is progressive. While a Step is `PENDING_INPUTS`, each of its groups can be evaluated once its own
inputs are concrete (a scheduler SHOULD evaluate it then; see [When groups are evaluated](#when-groups-are-evaluated)),
and the Step gains a fact with each one, independently of its other groups and in whatever order their inputs
arrive:

1. **Enablement is decided first.** No other group is evaluated, and no *let* binding, until *enableIf* is decided.
   A Step without *enableIf* is decided `true` at once.
    * If *enableIf* is `false`, the Step becomes `SKIPPED`. It has zero Tasks, its `Steps.*` symbols are `null`, not
      `[]`, and none of its other groups is evaluated, so a disabled Step's *let* bindings may assume that the Step runs
      (for example, `min(...)` of a list that is only non-empty when it does).
    * If evaluating *enableIf* fails, including a `null` result, the Step becomes `FAILED` at once.
    * If *enableIf* is `true`, the Step's Environment selection is made at once (see [`<Environment>`](#environment)
      item 3). If it fails, the Step becomes `FAILED` at once.
2. **Each group can be evaluated when its inputs are concrete.** Once *enableIf* is `true`, every group whose inputs
   are concrete can be evaluated, in the order above, and each other group once its inputs become concrete (see
   [When groups are evaluated](#when-groups-are-evaluated)). A group that evaluates successfully gives the Step a
   fact:
    * Task enumeration: the Step's parameter space is materialized from the evaluated ranges and its `combination`, and
      checked against the scheduler's per-Step and per-Job Task limits (see [Limits](#limits) item 1). The Step's
      **Tasks are known**: they are enumerable, and so is their count.
    * Host selection: the Step's **host requirements are known**.
    * Task graph: the Step's Task-level dependency graph is known and has passed its checks.
    * Remaining: nothing new is visible; these values are needed only to run the Step's Tasks.
3. **A failure fails the Step at once.** If evaluating any group fails (including a `fail(...)` call, a `null` where a
   value is required, and a type or constraint error) or any check fails (a Task count over the scheduler's per-Step or
   per-Job limit, or with `TASK_DEPENDENCIES` a cycle or an out-of-range index), the Step becomes `FAILED` as soon as
   that group is evaluated, without waiting for the inputs of its other groups, and before any of its Tasks is
   dispatched. The failure message names the field and the expression. A Step that fails this way has the consequences
   of any failed Step. The facts it gained before the failure remain: if its Tasks were known, they stay known, and its
   `TaskParam` and `TaskRawParam` symbols stay concrete. Once the Step is `FAILED`, none of its other groups is
   evaluated, so its Tasks are known only if its Task enumeration group evaluated successfully before the failure.
4. **The Step is bound when every group has evaluated.** A Step is **bound** when *enableIf* is `true` and every
   one of its groups has evaluated successfully. It becomes `READY`, and its Tasks are scheduled as today: when
   every dependency is satisfied and a Worker Host meets its host requirements. A Step with zero Tasks completes
   successfully when its dependencies are satisfied.

Dispatch is atomic: no Task of a Step is dispatched before the Step is bound, so either every one of its
materialization expressions succeeds before any of its Tasks runs, or none of them runs. Progressive binding
changes when a Step's Tasks and host requirements are visible, not when its Tasks can start. A Step can read only
the `Steps.*` symbols of its direct dependencies, and its Tasks wait for those dependencies, by which time all of its
inputs are concrete.

If a producer whose `Output`, `RawOutput`, or `TaskFailed` symbols are inputs of a group that has not been evaluated
fails, or can never run because one of its own dependencies failed, that group can never be evaluated and the Step can
never be bound. The same holds for a group whose inputs include the `TaskParam` or `TaskRawParam` symbols of a producer
that fails, or can never run, before its Tasks are known. Whether or not the Step is bound, it stays blocked and never
runs when any of its dependencies fails, as a Step whose dependency failed does today. The facts it already has remain:
its Tasks may be known even though none of them will run. A producer whose *onFailure* is `CONTINUE` does not fail when
its Tasks fail finally: it ends `SUCCEEDED`, and a group that reads it is evaluated with its `null` outputs and its
`TaskFailed` (see [Continuing after Task failures](#continuing-after-task-failures-onfailure)).

#### When groups are evaluated

* **At Job creation**, the scheduler MUST decide every Step's *enableIf* whose inputs are concrete and, for each Step
  whose *enableIf* is then absent or decided `true`, make its Environment selection and evaluate every group whose
  inputs are concrete, as it resolves every TEMPLATE-scope format string today. It works through the Steps in dependency
  order, because a Step decided `SKIPPED` there makes its `null` symbols concrete, and a Step whose Tasks become known
  there makes its `TaskParam` symbols concrete, for the Steps that read them. An *enableIf* whose inputs are concrete at
  Job creation is one that references no `Steps.*` symbol, or only symbols that are concrete then. If an evaluation or
  check fails there, Job creation fails, as it does for a job output evaluated at Job creation. A Step all of whose
  groups evaluate is bound at Job creation, as every Step is today. Every other Step that is not `SKIPPED` enters
  `PENDING_INPUTS`. A Step whose *enableIf* is not decided at Job creation evaluates nothing else then, so an error in
  one of its other groups fails it only once its *enableIf* is decided `true`, even where everything the check depends
  on is known at Job creation, as for a Step whose *enableIf* is `"Steps.A.Output.Ok or true"`. Likewise, in a Step
  whose *enableIf* is absent or decided `true` at Job creation, every check of a group that waits for a `Steps.*` symbol
  is made when that group is evaluated, even where everything the check itself depends on is known at Job creation, and
  nothing of a loop's body Steps is checked before its iteration, other than in the evaluation once for the Job of
  [`<Environment>`](#environment) item 3. Each of these is in place of RFC 0010's Template
  Schemas §7.4 statement that a check is made at the first stage at which everything it depends on is known, which
  applies to these checks only before Job creation, and, for the checks of Environment selection, then only for a Step
  known to be enabled (see [`<Environment>`](#environment) item 3). RFC 0010's Job-level work, such as resolving every
  Step's `environment:` entries that name no Job Environment against the attached Environments, is still done at Job
  creation (see [`<Environment>`](#environment) item 3). A loop is a Step for these rules, with the groups of [RFC 0013
  §Loop binding](0013-step-loops.md#loop-binding), and nothing of a loop's body Steps is evaluated at Job creation
  except the evaluation once for the Job of [`<Environment>`](#environment) item 3: an
  instance of each body Step is created when its iteration starts and is bound progressively within it (see [RFC 0013
  §Iterations](0013-step-loops.md#iterations) and [RFC 0013 §Template processing
  stages](0013-step-loops.md#template-processing-stages)).
* **After Job creation**, a scheduler SHOULD evaluate each group of a `PENDING_INPUTS` Step as soon as its inputs become
  concrete, and MUST have evaluated every group before it dispatches any of the Step's Tasks. A `Steps.*` symbol becomes
  concrete when a producer succeeds or is skipped, and, for `TaskParam`, when a producer's Tasks become known, so
  evaluating one group can make another Step's inputs concrete in turn. A scheduler that evaluates a group later than it
  could reaches the same outcome for that Step, except under a per-Job Task limit ([Limits](#limits) item 1), but it
  shows that Step's Tasks and host requirements later and reports an error later, so other Steps may run first (which
  other Steps run before a Job fails depends on timing; partial completion is out of scope). When its host selection or
  remaining group fails, whether the Step's Tasks were known before the failure can also differ ([Job
  outputs](#job-outputs) item 4). A Step whose error is found late may by then be blocked behind a failed producer
  rather than `FAILED`; it never runs in either case.

#### Implementation strategy

A scheduler may create a `PENDING_INPUTS` Step's Tasks only when it is bound (deferred creation), when its Tasks are
known, or create the Step first and fill in its Tasks later (create-then-update). The observable contract is the
same: a Step's Tasks are enumerable once its Task enumeration group has evaluated, after its *enableIf* is decided
`true` (a `SKIPPED` Step has none), and none of them is dispatched before the Step is bound. Enumerable means the
scheduler can list and count them, whether or not it has created records for them.

A loop has no Tasks of its own, and its body Steps' Tasks become known iteration by iteration, so a loop's Task count
is not known until it ends; see [RFC 0013 §Iterations](0013-step-loops.md#iterations).

A scheduler or tool that reports a `PENDING_INPUTS` Step SHOULD report, for its enablement, its Tasks, and its host
requirements, whether each is known, and for each that is not, what it is waiting for: the `Steps.*` symbols that
are not concrete yet, or the Step's undecided *enableIf*. For example:
"Tasks: known, 240 Tasks; host requirements: waiting for `Steps.Analyze.Output.NeedsGpu`", or "enabled: waiting for
`Steps.QualityCheck.Output.MeanNoise`; Task count determined at run time". Known Tasks let a scheduler show the Step's
work to the people monitoring the Job and plan capacity for it, and known host requirements tell it which Worker
Hosts or fleets the Step may need, such as Windows or Linux hosts, or hosts with a GPU, before any of its Tasks can
run.

### Conditional execution: `enableIf`

* **The field.** A Step's *enableIf* is RFC 0010's expression field of type `bool` (see [Design Choice
  12](#12-enableif-is-rfc-0010s-field-on-more-entities)), written without `{{ }}`: `true`, `false`, or an expression
  such as `"Param.EncodeVideo"` or `"Steps.QualityCheck.Output.MeanNoise > Param.NoiseThreshold"`. Its type follows RFC
  0010's Template Schemas §7.6 rule 2, as [`<StepTemplate>`](#steptemplate) says: a `bool?` expression, such as one that
  reads a conditional producer's output, is accepted, and a `null` result fails the Step, or fails Job creation if it is
  evaluated then.
* **Static or dynamic.** An *enableIf* whose inputs are concrete at Job creation (it references no `Steps.*` symbol, or
  only symbols that are concrete then, such as a statically skipped producer's) is decided at Job creation. Otherwise it
  is decided at step input binding, once its inputs are concrete and before any other group of the Step is evaluated
  (see [How a Step is bound](#how-a-step-is-bound) and [When groups are evaluated](#when-groups-are-evaluated)). A body
  Step of a loop is the exception: other than the evaluation once for the Job of its Step Environments' *enableIf*
  ([`<Environment>`](#environment) item 3), nothing of it is evaluated at Job creation, so its *enableIf* is decided for
  each instance, within the instance's iteration (see [RFC 0013 §Iterations](0013-step-loops.md#iterations)). A
  statically disabled Step is still part of the Job and is shown as `SKIPPED`, so every Job created from a template has
  the same Steps, whatever its parameter values.
* **A skipped Step** runs no Tasks and enters no Environments. It satisfies the `dependsOn` of the Steps that depend on
  it once its own dependencies are satisfied, and its `Steps.*.Output`, `Steps.*.TaskParam`, and `Steps.*.TaskFailed`
  symbols are `null`. Its dependents run, and those that read its outputs must handle `null`, which the `T?` type of the
  symbols makes visible:

  ```yaml
  let:
    - video_bytes = Steps.EncodeVideo.Output.VideoBytes or 0
  ```

  A consumer that should not run when its producer was skipped says so:

  ```yaml
  enableIf: "Steps.EncodeVideo.Output.VideoBytes != null"
  ```

* **Only the skipped Step's own symbols are `null`.** A Step that ran after a skipped Step has ordinary outputs.
* **Environments.** An Environment's *enableIf* is RFC 0010's, and [`<Environment>`](#environment) says what
  `CONTROL_FLOW` adds to it. A skipped Step has no Sessions and no Environment selection, so no Environment, Job,
  attached, or Step, is entered or evaluated for it.
* **Failure is not skipping.** A Step that fails, or can never run because a dependency failed, does not satisfy
  `dependsOn`, as today. A Step that is `SKIPPED` but one of whose own dependencies fails never satisfies `dependsOn`
  either. Its `null` symbols are concrete as soon as it is skipped, so a consumer's groups that read them may be
  evaluated, but the consumer stays blocked behind the failure, as any Step behind a failed dependency does. The
  exception is a Step whose *onFailure* is `CONTINUE`: a final failure of its Tasks doesn't fail it, so it ends
  `SUCCEEDED` and satisfies `dependsOn` (see [Continuing after Task
  failures](#continuing-after-task-failures-onfailure)). Its `Output` symbols are then `null`, as a skipped Step's are,
  and its `TaskFailed` tells the two apart: `null` for a skipped Step, a value for one that ran. Such a Step still fails
  when a materialization group fails, and canceling still keeps it from succeeding as item 2 of [Continuing after Task
  failures](#continuing-after-task-failures-onfailure) says, so in both cases its dependents stay blocked.

### Continuing after Task failures: `onFailure`

> A new section of the template schema, [`3.9. Continuing after Task failures`](https://github.com/OpenJobDescription/openjd-specifications/wiki/2023-09-Template-Schemas#39-continuing-after-task-failures-extension-control_flow)

A Step's *onFailure* says whether a Task's final failure fails the Step (`FAIL`, the default) or is caught
(`CONTINUE`). [Design Choice 14](#14-a-step-may-continue-after-its-tasks-fail) gives the reasons for each rule below.

1. **What is final.** A Task's failure is final once the Task is `FAILED` and the scheduler has no retry or requeue of
   it pending or running. Which failures a scheduler retries, and how often, is its choice. Finality is a fact about
   one Task, and a later requeue of a Task whose failure was final is a retry of it (see item 3 and [RFC 0012
   §Retries and re-runs](0012-step-output-variables.md#retries-and-re-runs)). Under `CONTINUE`, a failed attempt that
   is not final doesn't make the Step `FAILED`.
2. **What is caught.** Under `CONTINUE`, every final failure of a Task is caught, whatever made the Task fail. That
   includes:
    * an Action that exits non-zero or reaches its *timeout*;
    * a Session that can't enter an Environment, which fails each Task that the Session was to run;
    * a Task on a host that is lost, and a Task that the scheduler stops on its own account, such as at a run-time
      limit, once the scheduler stops retrying it;
    * an invalid output directive or a missing output value ([RFC 0012 §Processing a
      directive](0012-step-output-variables.md#processing-a-directive));
    * an error in a format string resolved when the Task starts.

   The Task is still `FAILED`, and its messages still name the cause. A caught failure ends its Session as any Task
   failure does ([How Jobs Are
   Run](https://github.com/OpenJobDescription/openjd-specifications/wiki/How-Jobs-Are-Run#sessions)), so the Step's
   other Tasks run in other Sessions. These are not caught:
    * Canceling before the Step has ended. A Task canceled before its Step ends is not caught, whether the Step or the
      Job is canceled, the scheduler cancels it because the Job has failed, such as after a job output fails ([Job
      outputs](#job-outputs) item 3), or a user cancels it individually. A Task that the scheduler cancels because the
      Job has failed is canceled with the Job. While any of the Step's Tasks is canceled, the Step doesn't end
      `SUCCEEDED`, whatever the states of its other Tasks, its dependents don't run, and a scheduler shows the Step as
      it would without *onFailure*. A retry or requeue of such a Task that succeeds or fails finally lets the Step
      complete.

      If a user individually cancels a retry of a Task whose failure was already caught, the retry counts as a failed
      retry, not a canceled Task. Once the Step has ended `SUCCEEDED`, any canceled retry of one of its Tasks counts as
      a failed retry, whatever canceled it, so the Step stays `SUCCEEDED` ([RFC 0012 §Retries and
      re-runs](0012-step-output-variables.md#retries-and-re-runs)).
    * A materialization group that fails, including a Task count over a scheduler limit ([How a Step is
      bound](#how-a-step-is-bound) item 3 and [Limits](#limits)). No Task has run, and the Step fails.

   A failure that is not a Task's, such as an Environment's `onExit` that fails after its Session's Tasks have
   succeeded, is outside *onFailure*: it has whatever effect it has without it, and a scheduler that records it against
   a Task doesn't make it a caught failure.
3. **The Step.** Under `CONTINUE`, the Step stays `RUNNING`, including while a retry of one of its Tasks is pending or
   running, until each of its Tasks has succeeded or failed finally, and then completes; while one is canceled, item 2
   applies instead. If every Task succeeded, it ends as under `FAIL`. If any failed finally, the Step ends `SUCCEEDED`
   with failed Tasks: it is `SUCCEEDED` for every rule of these RFCs, including `dependsOn`, so ordering stays
   transitive, and its failed Tasks stay `FAILED`. A scheduler SHOULD show such a Step as succeeded with failed Tasks,
   and show which Tasks failed. A Step with zero Tasks succeeds with `[]` outputs and a `TaskFailed` of `[]` (Design
   Choice 6). Once the Step is `SUCCEEDED`, a retry or requeue of one of its failed Tasks leaves it `SUCCEEDED`, with
   its `TaskFailed` and outputs unchanged, while the retry is pending or running and after it fails; only a retry that
   succeeds can change them, under [RFC 0012 §Retries and re-runs](0012-step-output-variables.md#retries-and-re-runs).
4. **Outputs.** If any Task failed finally, the Step's `Output` and `RawOutput` symbols are `null`, as a skipped Step's
   are. Its succeeded Tasks' values are committed, and a scheduler SHOULD show them to users ([RFC 0012 §Committing
   values](0012-step-output-variables.md#committing-values)), but they are not visible to consumers or job outputs. If
   none failed, the symbols hold every Task's values. So under `CONTINUE` they are typed `T?` or `list[T]?` (see [The
   `Steps.*` scope](#the-steps-scope)). `TaskParam` and `TaskRawParam` are unchanged.
5. **`TaskFailed`.** `Steps.<StepName>.TaskFailed` is committed when the Step completes. It is `true` for a Task whose
   failure was final then, and `false` for one that had succeeded: a `bool` for a Step without a *parameterSpace*, and
   otherwise a `list[bool]` in parameter-space iteration order, aligned with `TaskParam` ([Reductions](#reductions) item
   2). It changes later only when a retry succeeds under [RFC 0012 §Retries and
   re-runs](0012-step-output-variables.md#retries-and-re-runs). It is concrete when `Output` is: when the Step is
   `SUCCEEDED`, or `SKIPPED`, where it is `null`. It is available only for a Step whose *onFailure* is `CONTINUE`. A
   consumer that must not run after a failure says so, as in `enableIf: "not any(Steps.Train.TaskFailed)"`, and one that
   handles the failed Tasks fans out over them, as in the example [Fan-out that tolerates failed
   Tasks](#fan-out-that-tolerates-failed-tasks).
6. **The Job.** A Job whose only failures were caught succeeds (see [Job success](#job-success)).

With `TASK_CHUNKING`, a chunk that fails fails each of its Tasks that had not already succeeded, so each of them has
`TaskFailed` `true` once its failure is final, while a chunk canceled by a user, or with its Step or Job, including by
the scheduler because the Job has failed, has its Tasks canceled, not caught ([RFC 0012 §Chunked
Steps](0012-step-output-variables.md#chunked-steps) item 3); for a canceled retry of caught Tasks, see item 2, and for a
retried chunk that mixes caught and succeeded Tasks, [RFC 0012 §Retries and
re-runs](0012-step-output-variables.md#retries-and-re-runs). Job outputs over a Step whose *onFailure* is `CONTINUE` are
in [Job outputs](#job-outputs) items 1, 4, and 5, a subspace dependency on it with `TASK_DEPENDENCIES` is in
[Composition with `TASK_DEPENDENCIES`](#composition-with-task_dependencies) item 5, and a body Step of a loop with
*onFailure* is in [RFC 0013 §Failure](0013-step-loops.md#failure). When a loop's expressions consume a caught failure,
of a body Step or of a Step the loop depends on, is in [RFC 0013 §Retries and
re-runs](0013-step-loops.md#retries-and-re-runs).

> **TODO (deferred): the succeeded Tasks' values, and loops.** An output that declares a default for a failed Task's
> element would let a `CONTINUE` Step give full lists rather than `null`, which a sweep that tolerates failures needs to
> reduce its successful Tasks' metrics. It needs RFC 0012's deferred producer-declared default, and adding it later
> changes no existing template, whose outputs declare none. *onFailure* on a `<StepLoop>` would need semantics of its
> own, since a loop's failures are mostly failures of its own expressions, which *onFailure* doesn't catch for a Step.

### Reductions

A multi-Task producer's output is a list with one element per Task, and the Steps that read it reduce it with the
existing EXPR function library:

```yaml
let:
  - total = sum(Steps.Transcode.Output.OutputBytes)
  - best = min(Steps.Sweep.Output.mpjpe_mm)
  - best_i = [i for i in range(len(Steps.Sweep.Output.mpjpe_mm)) if Steps.Sweep.Output.mpjpe_mm[i] == best][0]
  - best_window = Steps.Sweep.TaskParam.Window[best_i]
```

1. **Order.** The list is in the producer's parameter-space iteration order: the order in which the producer's
   `combination` expression enumerates its Tasks, independent of the order in which Tasks ran, finished, or were
   retried. Each part of the expression enumerates a sequence of positions, each giving a value to every Task
   parameter the part names:
   * A Task parameter's positions are the values of its `range`, in order. For a `CHUNK[INT]` parameter, these are
     the values of its Tasks in `range` order, however the Tasks are grouped into chunks.
   * A product `X * Y` gives, for each position of `X` in order, every position of `Y` in order. This is row-major
     order: the last operand varies fastest, and `X * Y * Z` is `(X * Y) * Z`.
   * In an association `(X, Y, ...)`, every member has the same number of positions, and the association's `i`-th
     position combines the `i`-th position of each member, in that member's own order.
   * A Step with no `combination` uses the product of its Task parameters in the order *taskParameterDefinitions*
     lists them.

   A loop with a *parameterSpace* (RFC 0013) orders its strands, and so its outputs and `TaskParam` lists, the same
   way ([RFC 0013 §Strands](0013-step-loops.md#strands)).

   For example, with `combination: "A * B"` the last parameter varies fastest. With `A = [1, 2, 3, 4]`,
   `B = [10, 11]` and `C = [20, 21]`, `(A, B * C)` gives (A=1, B=10, C=20), (A=2, B=10, C=21), (A=3, B=11, C=20),
   (A=4, B=11, C=21). Template Schemas §3.4.3 lists more examples, including `(A,B) * C`. A multi-dimensional space is
   flattened in this order (CWL's `flat_crossproduct`).
2. **Alignment.** Element `i` of every `Steps.P.Output.*` list, every `Steps.P.TaskParam.*` list, and the
   `Steps.P.TaskFailed` list belongs to the same Task.
3. **Completeness.** The list is concrete only when every Task of the producer has succeeded, so there are no partial
   values. A producer with zero Tasks has empty lists. For a producer whose *onFailure* is `CONTINUE`, the symbol is
   concrete once every Task has succeeded or failed finally and the Step has succeeded, and it is `null` if any of them
   failed finally (see [Continuing after Task failures](#continuing-after-task-failures-onfailure) item 4), so it never
   holds only some Tasks' values either.
4. **Nesting.** A per-Task `LIST[T]` output becomes `list[list[T]]`. A per-Task `LIST[LIST[INT]]` output is not
   allowed on a multi-Task producer (see [RFC 0012 §`<OutputVariableDefinition>`](0012-step-output-variables.md#outputvariabledefinition)).
5. **Cost.** An implementation may assemble a list when it is first used rather than when the producer finishes.

> **TODO (deferred): partial reductions.** Values from the Tasks of a producer that have finished, before all of them
> have, would let a consumer start early. "Iteration order" is not well defined for an incomplete set, and such a
> value would make a consumer's structure depend on scheduling. A separate symbol can be added later.

> **TODO (deferred): shaped views of collected values.** A consumer of a multi-dimensional space may want its values
> as a grid rather than a flat list: the shape of the *combination*'s factors and each Task's coordinates in it, or
> nested or labeled arrays. The flat lists are row-major over the combination's top-level factors, the elements its
> top-level `*` joins (`A`, `(B, C)` and `D` in `A * (B, C) * D`), so the flat list and the factors' lengths hold the
> whole grid, and a shaped view can be added beside `Output` and `TaskParam` without changing them.

### Limits

Limits on output values, which a producer's Tasks report, are in [RFC 0012
§Limits](0012-step-output-variables.md#limits), the limits on job outputs, their count and the total size of their
values, are in [Job outputs](#job-outputs) item 7, and limits on loops, including how loops, body Steps, and their Tasks
count toward the limits below, are in [RFC 0013 §Limits](0013-step-loops.md#limits). RFC 0010's limits apply unchanged.
Its limits on values and combined host requirements apply to each body Step instance as to a Step, and are checked when
[`<Environment>`](#environment) items 3 and 5 say. An implementation that limits a Step's *dependencies* must accept at
least 50 `environment:` entries besides its entries that name Steps (its Template Schemas §3 *dependencies*). A STRING
or PATH effective value, and each element of a LIST[STRING] or LIST[PATH] one, is at most 1024 characters where the
Environment is not disabled for the Step (its Template Schemas §4.5 item 5). An implementation's limit on the distinct
capabilities that a Step's combined host requirements name is at least 50 (its Template Schemas §3.3.3). This RFC adds
two more:

1. A scheduler MAY impose a maximum number of Tasks per Step, and MAY impose a maximum total number of Tasks per Job. A
   materialized parameter space that exceeds the Step limit, or that would take the Job's total over the Job limit, is
   an error when the Step's Task enumeration group is evaluated, before any of its Tasks runs, with a message that names
   the limit: it fails Job creation if that group is evaluated then, and the Step otherwise. The Job's total is the sum
   of the Task counts of every Step outside a loop body whose Tasks are known and, with RFC 0013, of every body Step
   instance whose Tasks are known, in every iteration and every strand, whatever its state; retries and re-runs add no
   Tasks to it. With `TASK_CHUNKING`, Tasks are counted, not chunks. When two Steps' Tasks become known after Job
   creation, which of them exceeds the Job limit can depend on the order in which their groups are evaluated.
2. Expressions over output values are evaluated under EXPR's existing memory and operation limits.

Where these RFCs measure a value by its **JSON serialization** (job outputs in [Job outputs](#job-outputs) item 7,
loop values in [RFC 0013 §Limits](0013-step-loops.md#limits) item 4, and the stored form of a `PATH` value in
[RFC 0012 §Limits](0012-step-output-variables.md#limits) item 2), its size is the number of bytes of its serialization
under the JSON Canonicalization Scheme ([RFC 8785](https://www.rfc-editor.org/rfc/rfc8785)): no whitespace, a `string`
or `path` as a UTF-8 JSON string with that scheme's escapes, and a `float` in its ECMAScript number form (`2`,
`1.5e-7`, `1e+300`). There are two exceptions. An `int` is written in plain decimal, because that scheme's numbers are
64-bit floats, and a `range_expr` is a JSON string of its canonical form, the text EXPR's `string()` gives it (`1-5`).
An implementation may store values in any form, but measures them this way. RFC 0012 otherwise measures a Task's
values by the bytes that reported them, so a value built from a Task output can measure differently here: a `FLOAT`
reported as `1.50` counts as `1.5`.

### Job outputs

A Job's outputs are what it reports back to the submitter and to any other caller, as its parameters are what the
caller gives it: a frame count, the winning configuration of a sweep, the directory that holds the results. Each is
an expression over the Job's parameters and its Steps' outputs. A Task never writes a job output directly.

1. **When an output is evaluated.** Each job output is evaluated on its own, as soon as every `Steps.*` symbol its
   *value* references is concrete (see [The `Steps.*` scope](#the-steps-scope)), by the same rule that decides when a
   Step's materialization group is evaluated. An output that references no `Steps.*` symbol, or only `TaskParam` and
   `TaskRawParam` symbols of Steps whose Tasks are known at Job creation, or of loops whose strands are ([RFC 0013
   §Strands](0013-step-loops.md#strands)), is evaluated at Job creation. An output that reads `Output` or `RawOutput`
   of a Step is evaluated when that Step succeeds or is skipped, because its values are concrete only then
   ([Reductions](#reductions) item 3). An output that reads `TaskFailed` is evaluated at the same time. A Job does not
   succeed until every job output whose inputs are concrete has been evaluated, so a Job never reports success and then
   fails on a job output, except after a re-run, or after a successful retry of a Task whose failure was caught (item
   5). A user interface can therefore show each output as soon as it exists, before the Job finishes.
2. **Commit and display.** An evaluated output is committed at once and retained by the scheduler for the life of
   the Job. A scheduler SHOULD make job outputs visible to users and return them to callers, using *description* and
   *unit*, and SHOULD show an output that is not yet evaluated as pending and name what it waits for.
3. **Failure.** If evaluating an output fails (including a `fail(...)` call, a value that doesn't convert to *type*,
   or a violated constraint property), the scheduler MUST fail the Job: it marks the Job failed with a message that
   names the output, the expression, and the problem, dispatches no further Tasks, and SHOULD cancel Tasks that are
   running. A job output evaluated at Job creation that fails makes Job creation fail, as an invalid job parameter
   value does; a literal *value* is checked earlier, at template validation
   ([`<JobOutputDefinition>`](#joboutputdefinition) item 5). Failing at once puts the error next to its cause and
   doesn't spend the rest of the Job's run time on results that can't be reported.
4. **Missing producers.** An output is evaluated as soon as every symbol it reads is concrete, including a `TaskParam`
   or `TaskRawParam` symbol that is concrete because a Step's Tasks are known before that Step is bound. Once evaluated,
   it stays committed even if a Step it reads later fails; the Job then fails as it otherwise would. A Step's
   `TaskParam` and `TaskRawParam` symbols are concrete once its Tasks are known, and a loop's once its strands are, and
   they stay concrete if the Step or loop then fails ([How a Step is bound](#how-a-step-is-bound) item 3). So an output
   that reads only the `TaskParam` and `TaskRawParam` symbols of a failed Step whose Tasks or strands were known when it
   failed is evaluated once the other symbols it reads are concrete. This includes a Step whose Task enumeration group
   evaluates and whose later group then fails, and a loop whose strand enumeration group evaluates and whose start group
   then fails for a strand ([RFC 0013 §Loop binding](0013-step-loops.md#loop-binding)), even when the failing group is
   evaluated right after the Task or strand enumeration group, at the same moment ([Materialization
   groups](#materialization-groups) gives the order). (If both are evaluated at Job creation, the failure fails Job
   creation instead.) Once the Tasks or strands are known, neither the order in which the groups' inputs arrived nor
   when the scheduler evaluates the output decides whether the output is evaluated. A Step that fails before its Task
   enumeration group has evaluated, including a failure in that group itself, has no known Tasks, and its `TaskParam` is
   not concrete, since none of its other groups is evaluated once it has failed ([How a Step is
   bound](#how-a-step-is-bound) item 3). Its host selection and remaining groups can be evaluated before its Task
   enumeration group when their inputs are concrete first, so whether a Step that fails in one of them has known Tasks
   can depend on the order in which the groups' inputs arrive and on when the scheduler evaluates them ([When groups are
   evaluated](#when-groups-are-evaluated)). A loop's bound group is evaluated before its other groups, and its start
   group only after its strand enumeration group ([RFC 0013 §Loop binding](0013-step-loops.md#loop-binding)). So whether
   a failed loop's strands were known when it failed does not depend on that order or timing. An output not yet
   evaluated waits while any symbol it reads is not concrete. Of a Step that has failed, or that can never run because
   one of its dependencies failed, the `Output`, `RawOutput`, and `TaskFailed` symbols are not concrete, and nor are its
   `TaskParam` and `TaskRawParam` while its Tasks are not known. An output that waits on such a symbol is not evaluated
   while that remains so, and a scheduler SHOULD show it as unavailable, naming the Step, rather than as pending. If a
   requeue later makes the Step succeed, the output is evaluated then. A Step that can never run may still have its
   Tasks become known, if the scheduler evaluates its Task enumeration group, which [When groups are
   evaluated](#when-groups-are-evaluated) makes a SHOULD, so whether an output that reads only its `TaskParam` is
   evaluated is up to the scheduler. If a Step the output reads is `SKIPPED`, its symbols are `null` and the output is
   evaluated with them; a `null` result means the output has no value, which is not an error. A Step whose *onFailure*
   is `CONTINUE` and one or more of whose Tasks failed finally has not failed: it is `SUCCEEDED`, and an output is
   evaluated with its `null` outputs as for a skipped Step, and with its `TaskFailed`. One that passes a `null` output
   through has no value; one that reduces it, such as `sum(Steps.Train.Output.X)`, fails the Job as in item 3, unless it
   guards, as in `sum(Steps.Train.Output.X) if not any(Steps.Train.TaskFailed) else null`. A Job that such an output has
   failed stays failed, even if a later retry of a caught Task succeeds and the output then evaluates (item 5). A Step
   with zero Tasks gives empty lists, so `min(Steps.P.Output.X)` fails the Job when the space is empty; write
   `min(Steps.P.Output.X) if len(Steps.P.Output.X) > 0 else null` where emptiness is expected (see [Design
   Choices](#6-an-empty-computed-parameter-space-is-a-zero-task-success)).
5. **Re-runs.** Job outputs do not count as consumers for [RFC 0012 §Retries and
   re-runs](0012-step-output-variables.md#retries-and-re-runs): a caller outside the Job can't be tracked. When a re-run
   commits new values for a Task, or when, after its Step has succeeded, a retry of a Task whose failure was caught
   succeeds, which changes the Step's `TaskFailed` ([RFC 0012 §Retries and
   re-runs](0012-step-output-variables.md#retries-and-re-runs)), the scheduler re-evaluates every job output that
   references the Task's Step and replaces its value. If a re-evaluation fails, the values of the re-run or retry stay
   committed, the job output keeps its earlier value and is marked stale, and the Job fails as in item 3, including a
   Job that had already succeeded. If it succeeds, a Job that a job output had already failed stays failed (items 3 and
   4).
6. **Paths.** A `PATH` or `LIST[PATH]` job output built from `PATH` values is in the submission path context,
   because every `PATH` value it can read (`RawParam.*`, `Steps.*.RawOutput.*`, `Steps.*.TaskRawParam.*`) is. A value
   built from a `STRING`, which EXPR converts implicitly to `path`, is whatever that string holds, so a path that a
   Task reports belongs in a `PATH` output variable. A caller can use it directly
   on the submitting host, for example to download or open the results.
7. **Limits.** A Job Template declares at most 50 job outputs, or 200 with `FEATURE_BUNDLE_1`, as it does job
   parameters ([Job Template](#job-template) *jobOutputDefinitions* constraint 2). Separately, a scheduler MUST accept
   job output values totaling at least 1 MiB (1,048,576 bytes) per Job, measured as their JSON serialization (see
   [Limits](#limits)), and MAY accept more. The total counts each job output's current value, and an output with no
   value counts nothing. Job output values over the scheduler's size limit fail the Job, as in item 3; too many job
   outputs is an error at template validation.
8. **Secrets.** Job outputs are stored and displayed, so they are not redacted and MUST NOT be used to pass secrets.

```yaml
jobOutputDefinitions:
  - name: FrameCount
    type: INT
    value: "{{Steps.VideoToFrames.Output.FrameCount}}"     # evaluated when VideoToFrames succeeds
  - name: OutputVideo
    type: PATH
    objectType: FILE
    value: "{{RawParam.OutputVideo}}"                       # evaluated at Job creation
```

### Modifications to How Jobs Are Run

> A modification to [How Jobs Are Run](https://github.com/OpenJobDescription/openjd-specifications/wiki/How-Jobs-Are-Run)

#### Step states

A scheduler tracks, for each Step of a Job, a state from the diagram in [Step states](#step-states). The states this
RFC adds to the model are:

* `PENDING_INPUTS` — The Step is not bound yet: its *enableIf* is not decided, or it is `true` and at least one of
  its materialization groups has not been evaluated, usually because an input is not concrete. None of its Tasks
  can be dispatched. As its inputs
  arrive, its Tasks may become known and its host requirements may become known, in either order, while it stays
  in this state (see [How a Step is bound](#how-a-step-is-bound)).
* `SKIPPED` — The Step's *enableIf* evaluated to `false`. It is terminal, has zero Tasks, and runs nothing. A
  dependency on it is satisfied once the skipped Step's own dependencies are satisfied, so ordering stays transitive.

A Step that has been bound is `READY` and is gated by its dependencies exactly as today. A Step one of whose
materialization groups fails to evaluate is `FAILED` at once, which, like any failed Step, does not satisfy
`dependsOn`.
A re-run of a Task does not move a `SUCCEEDED` Step out of `SUCCEEDED` (see
[RFC 0012 §Retries and re-runs](0012-step-output-variables.md#retries-and-re-runs)).

A Step whose *onFailure* is `CONTINUE` is not made `FAILED` by its Tasks' final failures. It stays `RUNNING`, including
while a retry of one of its Tasks is pending or running, until each of its Tasks has succeeded or failed finally, and
then ends `SUCCEEDED`, with any failed Tasks shown as `FAILED`. Canceling is not caught: a Task canceled before the Step
ends, with the Step or the Job, by the scheduler because the Job has failed, or by a user individually, keeps the Step
from ending `SUCCEEDED` while it stays canceled (see [Continuing after Task
failures](#continuing-after-task-failures-onfailure) items 2 and 3). The wiki adds this to How Jobs Are Run §Step States
and Step Input Binding, with the rules for which failures are caught, and points to Template Schemas §3.9 for the rest.

#### Job success

> An addition to [How Jobs Are Run §Step States and Step Input Binding](https://github.com/OpenJobDescription/openjd-specifications/wiki/How-Jobs-Are-Run#step-states-and-step-input-binding)

Without `CONTROL_FLOW`, a Job succeeds, as today, when all of its Steps have succeeded. With it, a Job succeeds when
every one of its Steps, loops included, is `SUCCEEDED` or `SKIPPED`, every job output whose inputs are concrete has been
evaluated, and no evaluation of a job output has failed ([Job outputs](#job-outputs) items 1, 3, 4, and 5). A Step whose
*onFailure* is `CONTINUE` and one or more of whose Tasks failed finally is `SUCCEEDED`, so a Job whose only failures
were caught succeeds. A scheduler SHOULD show that such a Job has failed Tasks. A retry of a caught Task of a Step that
has already succeeded doesn't keep the Job from succeeding, and a Job that has succeeded can still fail later, when a
re-run or a retry of a caught Task succeeds and a job output that is evaluated again fails ([Job outputs](#job-outputs)
item 5).

#### Environment parameters

> A modification to [How Jobs Are Run §Environment Parameters](https://github.com/OpenJobDescription/openjd-specifications/wiki/How-Jobs-Are-Run#environment-parameters)
> and its Host Requirements section

RFC 0010's text says that a Step's Environment parameter values, which Environments its Sessions enter, and their
combined host requirements are worked out once, when the Job is created, and that an error in them rejects the Job. Two
`CONTROL_FLOW` paragraphs after these statements, and one in the Host Requirements section, say that they are worked out
for each Step once the Step is enabled, which can be after Job creation, and for each instance of a loop's body Step in
its iteration; that they depend only on the Job Parameters and the templates, so they come out the same whenever they
are worked out; that an error found after Job creation fails only that Step, and for a Step of a loop's body the loop;
and that a skipped Step is held to none of them except as `<Environment>` item 3 says. The first points to Template
Schemas §4 `CONTROL_FLOW` rule 3, the wiki's text of [`<Environment>`](#environment) item 3, for which errors are
reported whatever any Step's *enableIf*, which only for a Step known to be enabled, and how a value that Job creation
may not evaluate is checked, rather than listing them.

#### Job output evaluation

> An addition to [How Jobs Are Run](https://github.com/OpenJobDescription/openjd-specifications/wiki/How-Jobs-Are-Run)

Add a paragraph to Step States and Step Input Binding that describes job outputs, says that the scheduler evaluates each
one as soon as the Step values it reads are known, and points to Template Schemas §2.17, the wiki's text of [Job
outputs](#job-outputs), for when each is evaluated and when a failure fails the Job, rather than listing them.

### Composition with `TASK_DEPENDENCIES`

`TASK_DEPENDENCIES` is a separate extension, not yet specified, for dependencies between individual Tasks (#82). It
does not depend on `CONTROL_FLOW`, and `CONTROL_FLOW` does not depend on it. When a template lists both:

1. The subspace ranges of a Step's *dependencies* are materialization expressions of that Step, in its own Task
   graph group (see [Materialization groups](#materialization-groups)). They may reference the `Steps.*` symbols of
   the Step's direct whole-Step dependencies. They are evaluated once per Task of the Step, so the group is
   evaluated once the Step's Tasks are known, its subspace ranges' own inputs are concrete, and the Tasks of each
   Step that a subspace dependency names are known (the out-of-range check needs them).
2. When the group is evaluated, the scheduler builds the Step's Task-level dependency graph from those ranges and
   checks it. A cycle, or an index outside the depended-upon Step's parameter space where `TASK_DEPENDENCIES` makes
   that an error, fails the Step at once, before any of its Tasks runs. An empty subspace selects no Tasks.
3. The Task graph is a group of its own, rather than part of Task enumeration or of the remaining group, for two
   reasons. Keeping it out of Task enumeration lets the Step's Tasks and their count be known before the subspace
   ranges' inputs are concrete: the graph decides when each Task may be dispatched, not which Tasks exist. Keeping it
   out of the remaining group means a cycle or an out-of-range index fails the Step as soon as both the parameter
   space and the subspace ranges' inputs are concrete, without waiting for the inputs of, for example, a Step
   Environment field.
4. A dependency with a subspace does not satisfy rule 1 of [The `Steps.*` scope](#the-steps-scope), because it lets
   the Step's Tasks start before every Task of the producer has finished.
5. A subspace dependency on a Task whose failure was caught, because its Step's *onFailure* is `CONTINUE`, is satisfied,
   as the whole-Step dependency on that Step is. So a dependent Task runs once each Task it selects has succeeded or
   failed finally, which can be before the producer Step completes. It reads nothing of the producer through that
   dependency (item 4). A dependent that must not run after a failure must instead depend on the whole Step and read its
   `TaskFailed`, which waits for every Task of the producer. A later retry of the selected Task that succeeds doesn't
   run a dependent Task again that has already run; whether it should is left to `TASK_DEPENDENCIES`.

> **TODO (depends on `TASK_DEPENDENCIES`):** the subspace field's name and schema, the scope of `Task.Param.*` inside
> it, and the treatment of out-of-range values belong to the `TASK_DEPENDENCIES` RFC. Whichever of the two RFCs is
> accepted second states these rules unconditionally.

### Validation

Every rule this RFC adds, and when it is checked. The rules of RFC 0012 and RFC 0013 are indexed in
[RFC 0012 §Validation](0012-step-output-variables.md#validation) and
[RFC 0013 §Validation](0013-step-loops.md#validation).

**At template validation** (by the model library, before submission):

1. `CONTROL_FLOW` is listed only in a Job Template, and only together with both `ENV_PARAMS` and `EXPR`.
2. Every `Steps.<StepName>.Output.<VarName>` and `RawOutput.<VarName>` names a Step with an `<Identifier>` name
   that declares output `<VarName>`. Every `Steps.<StepName>.TaskParam.<ParamName>` and `TaskRawParam.<ParamName>`
   names a Step that has Task parameter `<ParamName>`. Every `Steps.<StepName>.TaskFailed` names a Step whose
   *onFailure* is `CONTINUE`. The error for any other Step names the fix, and for a loop says that a loop has no
   *onFailure*.
3. A Step that references `Steps.<StepName>.*` lists `<StepName>` directly in its `dependencies` as a whole-Step
   dependency, and `<StepName>` is not the Step itself. For a loop's expressions and its body Steps, this rule is
   modified by [RFC 0013 §`Steps.*` in and around a loop](0013-step-loops.md#steps-in-and-around-a-loop).
4. `Steps.*` appears only in the fields listed in [The `Steps.*` scope](#the-steps-scope), and in the loop fields that
   [RFC 0013 §`Steps.*` in and around a loop](0013-step-loops.md#steps-in-and-around-a-loop) adds, and a
   `Steps.*.Output.*` or `Steps.*.TaskParam.*` whose type is or contains `path` only in format strings resolved on the
   worker host.
5. A Step's *enableIf* references only the symbols [`<StepTemplate>`](#steptemplate) allows. A Step Environment's
   *enableIf* references only what RFC 0010 and [`<Environment>`](#environment) item 1 allow, and an `environment:`
   entry's *parameters* and *enableIf* reference no `Steps.*`, `Loop.*`, or `RawLoop.*` symbol, directly or through a
   *let* binding ([`<Environment>`](#environment) item 2). A check that RFC 0010 makes at template validation, or before
   Job creation, and whose outcome depends on whether a Step runs or on which Environments its Sessions enter is made
   then only for a Step known to be enabled: these are the checks that [`<Environment>`](#environment) item 3's "Before
   Job creation" bullet lists, and every other check is made whatever any *enableIf* (see item 10), except that a value
   that Job creation may not evaluate is checked as that bullet says.
6. Every expression type-checks with `Steps.*` symbols as `unresolved` values of their types, except that a value that
   Job creation may not evaluate is checked as [`<Environment>`](#environment) item 3 says. A Step's *enableIf* is an
   expression field of type `bool` (RFC 0010's Template Schemas §7.6 rules 1, 2, and 4): it parses as one expression, so
   a value written as a format string, such as `"{{Param.Run}}"`, is an error, and its static type fits `bool` or
   `bool?` with no conversion.
7. The warning of [Modifications to the Expression Language](#modifications-to-the-expression-language) for an
   optional-typed expression that reads a conditional Step's `Steps.*` symbol, an `Output` or `RawOutput` symbol of a
   Step whose *onFailure* is `CONTINUE`, or a `while` loop's `LAST` output (RFC 0013), where EXPR discards `null`.
8. The Step dependency graph is acyclic, as today.
9. *jobOutputDefinitions*: 1 to 50 elements, or 1 to 200 with `FEATURE_BUNDLE_1`, while the 1 MiB total of job output
    values is checked when they are evaluated ([Job outputs](#job-outputs) item 7); names are unique `<Identifier>`s;
    types and constraint properties as for *outputVariables*; each *value* type-checks against its type, made
    optional, and references only the symbols [`<JobOutputDefinition>`](#joboutputdefinition) allows; in particular, it
    may read the `Steps.*` symbols of any Step except a loop's body Step (see
    [RFC 0013 §`Steps.*` in and around a loop](0013-step-loops.md#steps-in-and-around-a-loop)), and reads values whose
    type is or contains `path` only through `RawOutput` and `TaskRawParam`; and a *value* with no `{{ }}` converts to
    its type and satisfies its constraint properties ([`<JobOutputDefinition>`](#joboutputdefinition) item 5).
10. Template validation reports an error that it can compute in a Step's materialization expressions, such as, with
    `FEATURE_BUNDLE_1`, a *timeout* of `"{{1 - 1}}"`, whatever the Step's *enableIf*, a Step Environment's *enableIf*,
    and for a body Step the loop's *enableIf* and *while*. So that *timeout* is an error at template validation in a
    Step whose *enableIf* is `"Param.Run"`, in a body Step of a loop with a *while*, and in a Step Environment whose
    *enableIf* may be `false`. At template validation none of those fields is counted among what such a check depends
    on, since the value is wrong wherever it is evaluated. That is in place of RFC 0010's Template Schemas §7.4 sentence
    that what a check depends on includes what decides whether it applies, and an exception to its §7.6 rule 6, which
    would otherwise forbid reporting an error that some input the Job could be created with avoids: Job Parameter
    values, or attached Environment Templates through `Job.EnvNames`, that skip the Step, disable the Step Environment,
    or run no iteration of the loop. Where only values that Steps report decide that, rule 6 does not forbid the report
    (Open Question 16). From Job creation on, the Step's *enableIf* decides whether its fields are evaluated at all
    ([How a Step is bound](#how-a-step-is-bound) item 1). The exception to rule 6 does not cover the checks that
    [`<Environment>`](#environment) item 3 lists as depending on whether the Step runs or on which Environments its
    Sessions enter (its "Before Job creation" bullet), such as constraints 5 to 7, which include an `environment:` entry
    value or a non-literal `default` that fails to resolve or convert, and the Environments' host requirements resolved
    for the Step: before Job creation they are made only for a Step known to be enabled, except an error in them that
    holds whatever the Environment's values, which RFC 0010's Template Schemas §7.6 rule 6 decides whatever any
    *enableIf*. Nor does it cover a value that Job creation may not evaluate, such as an `environment:` entry value in a
    Step not known to be enabled, which [`<Environment>`](#environment) item 3 says how to check before Job creation. An
    *anyOf* or *allOf* of the Step's own *hostRequirements* that resolves to no values is an error in the Step's own
    field, and is reported whatever any *enableIf*; a conflict in the Step's combined host requirements is excepted.
    This does not change which fields are evaluated at run time: a skipped Step's fields are not, apart from the
    evaluation once for the Job of a Step Environment's *enableIf* ([`<Environment>`](#environment) items 3 and 4), nor
    are a disabled Step Environment's TEMPLATE-scope format strings ([How a Step is bound](#how-a-step-is-bound) item 1
    and [`<Environment>`](#environment) item 4).
11. A Step's *onFailure* is `FAIL` or `CONTINUE`. A `<StepLoop>` has no *onFailure* (RFC 0013).

**At step input binding** (by the scheduler, group by group as each group's inputs become concrete, and before any Task
of the Step runs): *enableIf* evaluates to `true` or `false`, not `null`; then, once it is `true`, the Step's
Environment selection passes RFC 0010's checks for the Step, and every other materialization expression evaluates,
except a disabled Step Environment's TEMPLATE-scope format strings ([`<Environment>`](#environment) item 4); the Step's
combined host requirements pass RFC 0010's checks (its Template Schemas §3.3.3) once its host selection group is
evaluated, and a check over its set of Environments, such as the `WRAP_ACTIONS` single-layer rule, holds, checked when
[`<Environment>`](#environment) item 6 says; ranges are valid (a range string may not be empty; a list may be); the Task
count is within the scheduler's per-Step and per-Job Task limits; and with `TASK_DEPENDENCIES`, the Task graph is
acyclic and its indices are in range. The first failure fails the Step at once. In a Step outside a loop's body whose
*enableIf* is absent or decided `true` at Job creation, a group whose inputs are concrete then is checked then, and a
failure fails Job creation.

**At job output evaluation** (by the scheduler, as each job output's inputs become concrete): the *value* evaluates,
converts to the declared type and satisfies its constraint properties, and the total of the Job's output values stays
within the size limit of [Job outputs](#job-outputs) item 7; a failure fails the Job, or Job creation if the output is
evaluated then.

## Prior Art

Comparable workflow systems split into two families. **Fixed graph, late-bound width** systems (Argo Workflows,
Apache Airflow, GitHub Actions, Tekton, AWS Step Functions, CWL) fix the set of units when a run is created, and let
only the number of instances of a fanned-out unit, and whether a unit is skipped, depend on run-time data. **Graph
re-evaluation** systems (Snakemake checkpoints, HTCondor DAGMan `SUBDAG EXTERNAL`, Slurm self-submission, Nextflow
streaming) let running work generate new structure, at the cost of static validation and of any view of total work
before the run. CONTROL_FLOW is in the first family, which is the line discussion #22 drew for OpenJD.

| System | Outputs declared and typed | Emitted through | Referenced as | Fan-out from data | Dependents of a skipped unit | Fan-in |
|---|---|---|---|---|---|---|
| Argo Workflows | `outputs.parameters`, strings | file (`valueFrom.path`) or stdout (`result`) | `{{tasks.A.outputs.parameters.p}}` | `withParam` over a JSON array | run; outputs resolve to `""` | looped outputs as a JSON array |
| Apache Airflow | implicit return value, untyped | return value → XCom | `XComArg` argument | `.expand()`, `max_map_length` 1024 fails the producer | skip cascades; joins need trigger rules | lazy sequence of results |
| GitHub Actions | `jobs.<id>.outputs`, strings | file `$GITHUB_OUTPUT` (stdout `::set-output` deprecated) | `${{ needs.A.outputs.x }}`, needs a `needs` edge | `matrix` from `fromJSON(...)`, max 256 | skip cascades unless `always()` | none; outputs collide |
| Tekton | `results[]` typed `string`/`array`/`object` | file `$(results.r.path)` | `$(tasks.A.results.r)` | `matrix` over array results, max 256 | ordering dependents run; result consumers skip | `results.r[*]` array |
| AWS Step Functions | none; JSON state | task result JSON | JSONPath / JSONata | `Map` over an array or S3 | n/a (branching is a transition) | ordered array |
| CWL | typed, including optional `T?`, arrays, records | `outputBinding` glob or `cwl.output.json` | `source: stepA/out` | `scatter` over array inputs | outputs are `null` | arrays; `pickValue` for conditional sources |
| Snakemake | file patterns | files | input patterns | `checkpoint` re-evaluates the DAG | n/a | aggregation rule |
| Slurm | none | files | convention | `--array` fixed at submission | n/a | `afterok:<array>`; `aftercorr` is per-element |
| HTCondor DAGMan | none | files, exit codes | `VARS` macros | `SUBDAG EXTERNAL` generated at run time | `PRE_SKIP` | `PARENT ... CHILD` |

What this RFC takes from them:

* **Typed outputs** (Tekton, CWL). Declared types let a validator check every reference, every range built from it,
  and every condition before the run. Systems with string outputs (Argo, GitHub Actions) find those errors at run
  time.
* **An explicit edge to read outputs** (GitHub Actions `needs`, Argo `dependencies`). Airflow, Tekton, and CWL derive
  edges from references instead; OpenJD already has explicit `dependencies`.
* **`null` for a skipped unit's outputs** (CWL). CWL's `pickValue` is the explicit answer to "which of these
  possibly-skipped producers supplies the value"; in EXPR the `or` operator and conditional expressions do the same.
  The surveyed alternatives each have a pitfall: Airflow and GitHub Actions cascade skips and need special trigger
  rules at joins, Argo and GitHub Actions turn missing outputs into an empty string, and Tekton skips consumers of a
  skipped task along an edge that is implicit in its expressions.
* **Ordered lists for fan-in** (Step Functions `Map`, Tekton `[*]`, Argo loop outputs, CWL scatter), with a defined
  flattening of multi-dimensional fan-outs (CWL's `flat_crossproduct`).
* **A producer-side switch to continue after failures** (Metaflow `@catch`, GitHub Actions `continue-on-error`, Argo
  `continueOn`), for `onFailure: CONTINUE`. Like Metaflow, it applies after the retries are exhausted. Like GitHub
  Actions, where a failed step's `outcome` is `failure` and its `conclusion` is `success`, the Step succeeds while a
  scheduler shows its failed Tasks. Argo and Airflow also let a consumer choose which of a producer's results it
  accepts, on the dependency edge; see [Design Choice 14](#14-a-step-may-continue-after-its-tasks-fail) for why this
  RFC doesn't.
* **Workflow-level outputs as expressions over step outputs** (GitHub Actions reusable workflows'
  `on.workflow_call.outputs.<name>.value`, Tekton Pipeline `results`, CWL workflow `outputs` with `outputSource`, Argo
  workflow `outputs`), for job outputs.
What this RFC does differently:

* **An empty fan-out succeeds** rather than being skipped (Airflow, Argo, Tekton) or failing (GitHub Actions), so a
  computed parameter space never makes a Step's outputs optional (see
  [Design Choices](#6-an-empty-computed-parameter-space-is-a-zero-task-success)).
* **A caught failure is a typed value.** Metaflow records a caught exception in an artifact of the failed task, and
  keeps the values the task set before it raised. Here the failure is a `bool` per Task in `TaskFailed`, aligned with
  the Step's Task parameters, and the Step's outputs are `null` if any Task failed finally, so a consumer never reads a
  list with values missing.

The emission channel, limits on output values, path reverse mapping, re-runs, and the precedents for Task
metrics are discussed in [RFC 0012 §Prior Art](0012-step-output-variables.md#prior-art).

The full survey, with per-system notes and references, is in
[02-external-prior-art.md](../docs/control-flow-investigation/02-external-prior-art.md).

Within OpenJD, the draft `SERVICE` RFC (0009, discussion #145) is the closest precedent for a late-bound symbol scope
(`Service.*`, `unresolved` until a later stage), and RFC 0008's `WrappedStep` root is the precedent for naming a Step
other than the current one without overloading `Step`.

## Implementation Impact

- **Python (openjd-model)**: New schema fields (`enableIf` on Steps, an expression field parsed and type-checked as RFC
  0010's *enableIf* fields are, and `jobOutputDefinitions`) gated on the extension; `Steps.*` in a Step Environment's
  *enableIf*, RFC 0010's per-Step Environment work made at the times [`<Environment>`](#environment) items 3 to 6 give;
  and the `Steps` symbol family in the template-validation symbol table with types derived from the producer. The
  validation rules are graph checks over existing data (direct dependency, identifier names, field scopes) plus the
  format-string warning. Job creation must stop treating every TEMPLATE-scope field as resolvable at creation: it
  evaluates each Step's groups whose inputs are concrete, reports for each other Step its groups and the `Steps.*`
  inputs each waits for, and exposes a function that advances one Step's binding given the `Steps.*` values that are now
  concrete, evaluating every group that has become evaluable and failing at the first error, which schedulers and the
  CLI call each time a `Steps.*` symbol becomes concrete: when a producer succeeds or is skipped, or when its Tasks
  become known. The parameter-space iterator already defines the order reductions need. Job outputs add the
  `jobOutputDefinitions` schema and a function that evaluates one job output given the concrete `Steps.*` values it
  reads, used in the same way. The `Raw` symbols are typed like the others, and `PATH` values of `Steps.*.Output` and
  `TaskParam` are passed to the session marked as paths, so that it maps them forward in host-scope format strings as it
  does `PATH` job parameters. The *onFailure* field adds a `TaskFailed` symbol, typed from the producer, and makes a
  `CONTINUE` Step's `Output` and `RawOutput` optional.
- **Rust (openjd-rs)**: The same model changes, with the existing rules that change under the extension as
  [Backward compatibility](#backward-compatibility) lists them. For example, the 1024-element cap that
  `crates/openjd-model/src/job/create_job/ranges.rs` applies to computed list ranges (`max_task_param_range_len`)
  applies only to YAML list literals, with scheduler-supplied per-Step and per-Job Task limits taking its place.
- **CLI (`openjd run`)**: Runs Steps in dependency order already. After each Step finishes, and after a pending Step's
  Tasks become known, it advances the binding of every pending Step that reads it, so a Step whose evaluation fails,
  fails then. It prints each job output as soon as it is evaluated. When it runs only some Steps (`--step`), a job
  output that reads a Step it doesn't run is reported as not evaluated. `openjd summary` reports, for a Step that would
  need binding, whether its Tasks and its host requirements are known at Job creation, with the Task count when they
  are, and the outputs each waits for when they are not. `openjd run` makes each Step's Environment selection when
  [`<Environment>`](#environment) item 3 says. It has no retries, so a Task's first failure is final: under `onFailure:
  CONTINUE` it records the failed Task, runs the Step's remaining Tasks in other Sessions, ends the Step succeeded with
  failed Tasks, and, if the Job succeeds ([Job success](#job-success)), exits with status 0. When it runs only some of a
  `CONTINUE` Step's Tasks (`--tasks`, `--maximum-tasks`), that Step is incomplete, so a Step that reads its
  `TaskFailed` is blocked, as one that reads its outputs is.
- **Schedulers**: The largest work: evaluating job outputs as their inputs complete and returning them to callers, the
  `PENDING_INPUTS` and `SKIPPED` states, advancing binding group by group as `Steps.*` symbols become concrete, and
  displaying pending Steps with what is known of them. RFC 0012 adds storing and displaying output values and the re-run
  rule (see [RFC 0012 §Implementation Impact](0012-step-output-variables.md#implementation-impact)). A scheduler that
  creates every Task at submission today must either defer creating a pending Step's Tasks or support adding them later.
  RFC 0010's per-Step Environment work, which decides Session sharing and a Step's Environments' host requirements, is
  done when [`<Environment>`](#environment) item 3 says, which can be at step input binding or within a loop's
  iteration. For *onFailure*, a scheduler decides when a Task's failure is final, which depends on its own retry policy,
  keeps a `CONTINUE` Step running until each Task has succeeded or failed finally, tracks whether a caught failure has
  been consumed, re-evaluates job outputs after a caught retry succeeds, and shows a succeeded Step or Job that has
  failed Tasks.

No part of the design is harder in one language than another: the evaluation is EXPR, and the graph checks are the
ones implementations already run on Step dependencies. Output values are small by design, and a
reduction is evaluated once per consumer, when a group that reads it is evaluated or at Task start.

## Rejected Ideas

### Tasks that write job outputs directly

A directive such as `openjd_job_output:` from any Task. Rejected because a Job usually has many Tasks, so the value
would need a rule for which Task wins, and because a second directive would duplicate `openjd_output_var:`. A job
output that one Task computes is an output variable of its Step read by the job output's *value*.

### Recording an errored job output and continuing

Marking a job output that fails to evaluate as errored and letting the Job run on. Rejected in favor of failing the
Job: the Job can no longer report what it declared, and finding that out at the end wastes the rest of its run.

### `Step.<StepName>.<VarName>`

Proposed in #111. Rejected because `Step` already means the current Step, a Step named `Name` would be unreachable,
and every future `Step.<Property>` would be a breaking change (see
[Design Choices](#2-a-new-steps-root-with-output-and-taskparam-levels)).

### Transitive access to outputs

Letting any downstream Step read `Steps.P.*` saves a `dependsOn` line in long chains but hides data flow from readers
and tools. Rejected in favor of direct dependents only.

### References that create dependency edges

Airflow, Tekton, and CWL infer an edge from a data reference. OpenJD Steps declare their edges, and having two
sources of edges would make it harder to read a template's structure. A reference without an edge is an error that
names the fix.

### Skipping the consumers of a skipped Step (Tekton's rule)

Rejected because enablement would flow along an edge that exists only in expression text, and because the explicit
form is one line (see [Design Choices](#5-a-skipped-step-satisfies-ordering-and-yields-null-data)).

### Choosing on each dependency whether a failure satisfies it

Argo's `depends: "A.Failed"` and its other results, and Airflow's trigger rules, let each consumer say which results of
a producer it accepts. Rejected in favor of *onFailure* on the producer, because the producer's state and the types of
its symbols would otherwise differ from one consumer to the next, and job outputs have no edge to put it on (see
[Design Choice 14](#14-a-step-may-continue-after-its-tasks-fail)). A consumer selects on a failure with an *enableIf*
over `TaskFailed`.

### Outputs of the succeeded Tasks only

Giving a `CONTINUE` Step's outputs as lists over the Tasks that succeeded. Rejected because element `i` of an output
would then belong to a different Task than element `i` of `TaskParam`, silently, in the most common reduction pattern
(see [Reductions](#reductions)).

### Treating an empty computed parameter space as skipped

Rejected because every Step with a computed parameter space would then have optional outputs (see
[Design Choices](#6-an-empty-computed-parameter-space-is-a-zero-task-success)).

### Declared reductions

`reduce: MAX | MIN | SUM | LIST` on each output was implied by #111, to reduce across a producer's Tasks. Rejected
because the full list plus EXPR functions does everything a declared reduction does, lets consumers reduce
differently, and keeps the correlation between results and configurations that the sweep needs. The same reasoning
applies to reducing the values one Task reports: `collect` keeps them (`APPEND`) or picks the last (`LAST`), and never
sums or averages them.

### An outputs-only extension first

folouiseAWS's two-part plan, which would also have been the natural home for Task metrics. Rejected as a split of the
specification, though not of implementation work (see
[Design Choices](#1-variable-data-flow-is-part-of-control_flow-not-a-standalone-extension)).

### Task-task dependencies inside CONTROL_FLOW

Rejected in favor of a separate `TASK_DEPENDENCIES` extension that composes with this one (see
[Design Choices](#8-task-task-dependencies-are-a-separate-extension)).

### Tasks that add Steps to a running Job

Houdini PDG-style dynamic work (U15) needs the step graph itself to change. Every surveyed system that allows this
loses static validation and the view of total work at the dynamic boundary. Discussion #22 pointed that use case at a
separate mechanism, standalone StepTemplates submitted into a running Job, which this RFC neither replaces nor
precludes. A loop (U17, [RFC 0013](0013-step-loops.md)) is different: the step graph, the loop's body included, stays
fixed, and only the number of times the body runs is late-bound, within a declared bound.

## Open Questions

These are to be raised on discussion #111 before this RFC leaves draft. Each has the answer this draft adopts. The
reasoning is in [04-design-space.md §6](../docs/control-flow-investigation/04-design-space.md#6-open-questions-for-the-discussion-thread),
and for progressive binding in [§10](../docs/control-flow-investigation/04-design-space.md#10-addendum-progressive-step-input-binding). The questions about output variables
are in [RFC 0012 §Open Questions](0012-step-output-variables.md#open-questions).

1. **Namespace.** `Steps.<Name>.Output.<Var>` and `Steps.<Name>.TaskParam.<Param>`, their unmapped forms
   `RawOutput` and `TaskRawParam`, and `Steps.<Name>.TaskFailed`, with referenced Steps required to
   have `<Identifier>` names. Alternative: drop `.Output` and reserve a short list of property names.
2. **Direct dependents only.** Adopted.
3. **Output shape.** Scalar for a producer without `parameterSpace`, a list in iteration order otherwise; reductions
   are ordinary EXPR.
4. **Correlating a reduced value with its Task.** `Steps.*.TaskParam` lists now, and a separate RFC 0006 addendum for
   `argmin`/`argmax`, or a list `index`, or `zip`. Which is preferred? Metaflow's nested foreach is another use:
   compiled to one Step over flattened (outer, inner) pairs, its join must regroup each outer item's inner results,
   which works today with comprehensions over `TaskParam`, and would read more simply with `zip`.
5. **Fields that may reference outputs.** The materialization expressions plus host-scope script fields, and job
   output *value*s, which may read any Step except a loop's body Step; not `combination`, other job-level fields, or
   Environment Templates. With RFC 0013, a loop's *enableIf*, *parameterSpace*, *initial*, *while*, *until*, *next*,
   and loop output *value*s also read `Steps.*` (see
   [RFC 0013 §`Steps.*` in and around a loop](0013-step-loops.md#steps-in-and-around-a-loop)).
6. **Range length.** This draft lifts the 1024-element cap for ranges given as format strings in `CONTROL_FLOW`
   templates, in favor of the scheduler's per-Step and per-Job Task limits, as `<IntRangeExpr>` already does. Should the
   relaxation apply only to ranges that read `Steps.*`? Metaflow flows compiled to OpenJD Jobs are one use: every range
   they need reads `Steps.*`, such as `range(Steps.start.Output.Splits)` and flattened nested-foreach pairs, which reach
   10,000 Tasks for two nested foreach steps at Metaflow's default limit of 100 splits each. Either answer to this
   question keeps the relaxation for them.
7. **Empty parameter spaces.** A zero-Task success; range strings still can't be empty. Separately from this RFC,
   the specification and implementations disagree on a descending range such as `1-0`: §3.4.1.1.1 defines it as
   `[1]`, and openjd-rs rejects it. That should be settled on its own.
8. **`enableIf`.** `SKIPPED` satisfies `dependsOn` once the skipped Step's own dependencies are satisfied; a skipped
   Step's symbols are `null` and typed `T?`; decided before step `let` and every other materialization group; RFC
   0010's field, put on Steps and loops (see Open Question 13); shipped in `CONTROL_FLOW`. Is a warning
   enough where EXPR silently discards a conditional Step's `null`, or should it be an error? Do issue #80 users need
   static `enableIf` sooner than `CONTROL_FLOW` can ship?
9. **`TASK_DEPENDENCIES` beside, not inside.** Adopted.
10. **Standalone StepTemplates (#22).** Not replaced by this RFC. May a Step appended to a running Job reference
    `Steps.*`?
11. **Job outputs.** Evaluated as soon as their inputs are known; a failure fails the Job; up to 50 per Job, or 200 with
    `FEATURE_BUNDLE_1`, and at least 1 MiB of their values accepted ([Job outputs](#job-outputs) item 7); not symbols in
    the template. Should a later Job be able to take an earlier Job's outputs as parameters, and if so is that a
    scheduler feature or part of OpenJD? Metaflow's `resume`, which runs a flow again from a failed step and reuses the
    earlier run's results for the steps before it, is a second use.
12. **Progressive binding.** A pending Step's groups are evaluated as their inputs arrive, with *enableIf* first;
    "Tasks known" and "host requirements known" are facts, not states; the first error fails the Step at once;
    dispatch waits for every group. Evaluating early is a SHOULD after Job creation. Should it be a MUST, so that
    every scheduler reports an error at the same moment, and should a scheduler also report when a Step's Task graph
    is known?
13. **The name and form of `enableIf`, with RFC 0010.** Decided by Mark Wiebe on 2026-11-12, together with RFC 0010's
    question of the name ([RFC 0010 §The name `enableIf`](0010-environment-parameters.md#the-name-enableif)): the field
    keeps the name `enableIf`, and on Steps and loops it is an expression field, as on Environments and `environment:`
    entries, so that one idea has one name and one form across the specification. The reasons, and the names other
    systems use, are in [Design Choice 12](#12-enableif-is-rfc-0010s-field-on-more-entities).
14. **When a Step's Environment selection is made.** It is made once the Step's *enableIf* is `true`, so for a Step
    decided after Job creation, and for every body Step of a loop, RFC 0010's errors are reported then rather than at
    Job creation (see [Design Choice 11](#11-an-environments-enableif-extends-rfc-0010s)). Should a scheduler instead
    make it at Job creation for every Step, as RFC 0010 alone does, including once for each body Step of a loop on
    behalf of all its instances, and report its errors even for a Step that may never run?
15. **A disabled Environment's fields.** Decided by this RFC: only a Step Environment's TEMPLATE-scope format strings
    are left unevaluated when its *enableIf* is `false` (see [`<Environment>`](#environment) item 4). The question was
    whether that should hold for every disabled Environment, so that one rule covers them all and listing `CONTROL_FLOW`
    would not change RFC 0010's rule. This RFC does not extend the exception, because its reason applies only to a Step
    Environment: its fields may read the `Steps.*` symbols that disabled it. Every other Environment's fields that are
    resolved at Job creation read only values known then, so this RFC keeps RFC 0010's rule for them: they are resolved
    and checked whether or not the Environment is disabled for any Step (RFC 0010's Template Schemas §3.2.2, the
    paragraph after item 6).
16. **Errors in values of fields that a run may not evaluate.** Answered by Mark Wiebe on 2026-11-13: template
    validation reports an error in a value that it can compute in a Step's materialization expressions, such as, with
    `FEATURE_BUNDLE_1`, a *timeout* of `"{{1 - 1}}"`, whether or not the Step is known to be enabled, and whether or not
    a Step Environment that holds it is (see [Validation](#validation) item 10 and [`<Environment>`](#environment) item
    4). Such an expression fails wherever it is evaluated, so reporting it early helps the author, especially in
    `openjd check`, and which such errors template validation reports does not depend on the Step's, its loop's, or a
    Step Environment's *enableIf*, or its loop's *while*. This does not cover the checks that
    [`<Environment>`](#environment) item 3 lists as depending on whether the Step runs or on which Environments its
    Sessions enter, such as constraints 5 to 7: before Job creation they are still made only for a Step known to be
    enabled. Nor does it cover a value that Job creation may not evaluate, which [`<Environment>`](#environment) item 3
    says how to check. The other choice was to keep the *enableIf* among what such a check depends on, as RFC 0010's
    Template Schemas §7.4 counts what decides whether a check applies, so that template validation would report the
    error only where no input the Job could be created with avoids it (its §7.6 rule 6). A skipped Step's fields, apart
    from the evaluation once for the Job of a Step Environment's *enableIf* ([`<Environment>`](#environment) item 4),
    and a disabled Step Environment's TEMPLATE-scope format strings are still not evaluated at run time ([How a Step is
    bound](#how-a-step-is-bound) item 1 and [`<Environment>`](#environment) item 4). For a loop, the same holds for the
    fields that its *enableIf*, *while*, and *until* guard ([RFC 0013 §Validation](0013-step-loops.md#validation)).
17. **Continuing after Task failures.** A Step with `onFailure: CONTINUE` catches its Tasks' final failures and ends
    `SUCCEEDED`; its outputs are `null` if any Task failed finally, and `TaskFailed` says which; a Job whose only
    failures were caught succeeds ([Design Choice 14](#14-a-step-may-continue-after-its-tasks-fail)). Should such a Job
    end `FAILED` once every Step has run instead, so that an operator scanning Job statuses sees it? Should the
    succeeded Tasks' values be visible to consumers now, as full lists with a default that each output declares, rather
    than later?

## Future Work

Each of these was deferred from this draft and can be added later without breaking templates written against it.
Each has a **TODO** block at the place in the specification it would change. The deferred parts of output variables
are listed in [RFC 0012 §Future Work](0012-step-output-variables.md#future-work).

| Deferred | Why it can wait |
|---|---|
| Partial reductions | Iteration order is ill-defined for an incomplete set. |
| A default for a failed Task's outputs under `onFailure: CONTINUE`, giving full lists | `null` outputs and `TaskFailed` cover the known cases except a sweep that reduces its successful Tasks' values, which meanwhile can have each Task write its value to a file that a later Step reads; a producer-declared default is deferred in RFC 0012 (see this RFC's Open Question 17). |
| *onFailure* on a loop | A loop's failures are mostly failures of its own expressions; a body Step may have *onFailure*. |
| Shaped views of collected values (factor shape and coordinates, nested or labeled arrays) | The flat lists are row-major over the combination's top-level factors, so a shaped view is an addition beside them. |
| `enableIf` on individual host requirements | Computed amounts and attribute lists cover U7. |
| `Steps.*` in an `environment:` entry's values and *enableIf* | A Step Environment's *enableIf* and fields can already read `Steps.*`; letting an entry read it would make a Step's Environment selection run-time data, which could differ between loop iterations and could not be checked before submission ([`<Environment>`](#environment)). |
| `argmin`/`argmax`, list `index`, `zip`/`enumerate` | Comprehensions work; belongs to RFC 0006. |
| Task-task dependencies | A separate `TASK_DEPENDENCIES` RFC, from #82. |
| Passing one Job's outputs to another Job's parameters | Job outputs share the parameter type vocabulary for this; a chaining mechanism is a separate design (Open Question 11). |
| Standalone StepTemplates appended to a running Job (#22) | A different mechanism, for a separate RFC. |

## Copyright

This document is placed in the public domain or under the CC0-1.0-Universal license, whichever is more permissive.
