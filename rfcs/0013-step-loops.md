* Feature Name: step_loops
* Author(s): Mark Wiebe <[mwiebe](https://github.com/mwiebe)>
* RFC Tracking Issue: (pending). The numbers `0011`, `0012`, and `0013` are placeholders assigned before tracking
  issues exist, and may change when they are created.
* Start Date: 2026-10-20
* Specification Version: 2023-09 extension CONTROL_FLOW
* Accepted On: (pending)
* Part of: the `CONTROL_FLOW` extension, which this RFC defines together with
  [RFC 0011, Control Flow](0011-control-flow.md) and [RFC 0012, Step Output Variables](0012-step-output-variables.md).
  A template that lists `CONTROL_FLOW` gets all three.
* Depends On:
  * RFC 0011, Control Flow, for the `Steps.*` scope, step input binding, `enableIf`, and the Step states
  * RFC 0012, Step Output Variables, for the output variable types, collect modes, and the re-run rule
  * RFC 0010, Environment Parameters (`ENV_PARAMS`)
    (https://github.com/OpenJobDescription/openjd-specifications/issues/209), which `CONTROL_FLOW` requires (see
    [RFC 0011 Design Choice 13](0011-control-flow.md#13-control_flow-requires-env_params)), for expression fields (its
    Template Schemas §7.6), the form of a loop's *enableIf*, *while*, and *until*, and for the parts that apply its
    Environment rules to body Step instances, as [RFC 0011 §`<Environment>`](0011-control-flow.md#environment) extends
    them
* Related:
  * Use case U17 of [RFC 0011 §Use cases](0011-control-flow.md#use-cases), which this RFC covers
  * Discussion #22, immutability vs. dynamic adjustments
    (https://github.com/OpenJobDescription/openjd-specifications/discussions/22)

> **Draft status.** This is the first draft. It replaces the single-Step loop sketch that was in RFC 0011's Future
> Work. [Open Questions](#open-questions) lists the decisions to confirm before it leaves draft.

## Summary

Some Jobs need to repeat part of their work until a condition holds: re-render the frames a quality check rejected,
with more samples, until the check passes; step a solver until it converges; list a bucket one page at a time until
the listing runs out. The work repeated is often more than one Step, and how many times it runs is not known when
the Job is submitted. Today a template can only unroll such a loop into a fixed number of copies of its Steps,
chained with `enableIf`.

This RFC adds **loops** to `CONTROL_FLOW`. A loop is an entry of the Job Template's `steps` list that contains a
group of ordinary Steps, its **body**, instead of a script. The body runs once per **iteration**, and iterations run
one after another, each starting only when the one before it has finished. State passes from one iteration to the
next only through typed **loop variables**: each has an `initial` value and a `next` expression that reads the
outputs of the iteration that just finished. The body's Steps read the current values as `Loop.<Name>`. A `while` or
`until` condition decides whether another iteration runs, and a required `maxIterations` bounds the loop; reaching
it fails the loop. Steps after the loop read the loop's own declared outputs, each evaluated after every iteration
and kept as the last iteration's value (`collect: LAST`) or a list with one value per iteration (`collect: APPEND`).
A loop may also have a `parameterSpace`, as a Step does. It then runs one **strand** per combination of its
parameters. Each strand is a loop of its own, with its own iterations, loop variables, and condition, and reads its
parameter values as `Loop.Param.<Name>`; no strand waits for another. The loop's outputs become lists over the strands,
as a multi-Task Step's outputs are lists over its Tasks. The template's Steps, the loop's body included, stay fixed
and are validated before submission. Only the number of iterations, and of strands, is late-bound, as a Task count is
under RFC 0011.

## Overview

### What this RFC adds

* **Loops in the step list.** A `<StepLoop>` entry, beside `<StepTemplate>` entries, with a name, `dependencies`,
  an optional `enableIf`, a `loop` definition, and `outputVariables`: [`<StepLoop>`](#steploop).
* **Loop variables.** Typed values that each iteration starts with, set by `initial` before the first iteration and
  by `next` after each one: [`<LoopVariableDefinition>`](#loopvariabledefinition).
* **Conditions and a bound.** Exactly one of `while` and `until`, each an expression of type `bool` written without
  `{{ }}`, as `enableIf` is, and a required `maxIterations`: [`<LoopDefinition>`](#loopdefinition).
* **The `Loop.*` scope.** `Loop.<VarName>`, `RawLoop.<VarName>`, and `Loop.Iteration`, available in the body's
  Steps and in the loop's own expressions: [The `Loop.*` scope](#the-loop-scope).
* **Loop outputs.** Values that Steps after the loop and job outputs read as `Steps.<LoopName>.Output.<VarName>`:
  [`<LoopOutputVariableDefinition>`](#loopoutputvariabledefinition) and [Loop outputs](#loop-outputs).
* **Strands.** An optional `parameterSpace` on a loop, one independent strand per combination, read as
  `Loop.Param.<Name>` and `RawLoop.Param.<Name>`, with loop outputs collected over the strands: [Strands](#strands).
* **Running a loop.** Iterations, body Step instances, the iteration boundary, failure, Sessions, re-runs, and
  limits: [Running a loop](#running-a-loop).

### A loop at a glance

```yaml
parameterDefinitions:
  - name: Target
    type: FLOAT
steps:
  - name: Setup
    outputVariables:
      - name: Baseline
        type: FLOAT
    # ...
  - name: Refine                  # a loop: it has `loop`, and no `script`
    dependencies:
      - dependsOn: Setup
    loop:
      variables:                  # loop-carried state, shared by every Step in the body
        - name: Pass
          type: INT
          initial: "{{1}}"
          next: "{{Loop.Pass + 1}}"
        - name: Quality
          type: FLOAT
          initial: "{{Steps.Setup.Output.Baseline}}"
          next: "{{Steps.Check.Output.Score}}"
      until: "Steps.Check.Output.Score >= Param.Target"   # or `while:`; exactly one, no {{ }}
      maxIterations: 10
      steps:
        - name: Render
          # ... may read Loop.Pass, Loop.Quality, Loop.Iteration, and Steps.Setup.*
        - name: Check
          dependencies:
            - dependsOn: Render
          outputVariables:
            - name: Score
              type: FLOAT
          # ...
    outputVariables:              # the loop's own outputs, read by the Steps after the loop
      - name: FinalScore
        type: FLOAT
        collect: LAST             # the final iteration's value
        value: "{{Steps.Check.Output.Score}}"
      - name: Passes
        type: INT
        collect: LAST
        value: "{{Loop.Pass}}"
  - name: Publish
    dependencies:
      - dependsOn: Refine
    # ... reads Steps.Refine.Output.FinalScore
```

### Key concepts

**A loop is a node of the step graph.** `Refine` has a name, dependencies, an optional `enableIf`, and the states of
a Step, and the Steps after it depend on it as a whole. It has no Tasks of its own: its work is the Tasks of its
body's Steps.

**An iteration instantiates the whole body.** Each iteration creates one **instance** of every body Step, with its
own Tasks, states, and outputs, and runs the body as a small step graph. Iteration `N + 1` starts only after every
body Step instance of iteration `N` has succeeded or been skipped. Iterations never overlap.

**The back edge is `next`, not `dependsOn`.** The step graph, the body included, has no cycle. The "circular"
dependency of a loop is the evaluation of `next`, `until`, and `while` at the **iteration boundary**, between two
iterations, where expressions read the outputs of the iteration that just finished and produce the values the next
one starts with.

**State flows only through loop variables.** A body Step reads the loop variables, its own dependencies within the
same iteration, and the Steps the loop depends on. It never reads an earlier iteration's Steps. Whatever one
iteration hands to the next is declared, typed, and visible as a loop variable.

**Fixed graph, late-bound count.** The template's Steps, including the body's, are fixed and validated before
submission, as RFC 0011 requires. What is known only at run time is the number of iterations, within the declared
bound, and through each iteration's body Steps, the Task counts RFC 0011 already late-binds.

**A loop with a parameter space runs strands.** A loop that has a `parameterSpace` runs one **strand** per
combination, as a Step runs one Task per combination. Each strand is the loop above, run on its own: its iterations
follow one another, but nothing in one strand waits for another, so one item can stop after one iteration while
another goes on. Steps after the loop read each output as a list over the strands.

### Evaluation stages

A loop adds two evaluation stages to those of
[RFC 0011 §Evaluation stages](0011-control-flow.md#evaluation-stages), both after the loop is bound. A loop with a
`parameterSpace` evaluates it with its other groups, at Job creation or step input binding, after *maxIterations*
and before the *initial*s, and then runs the last three stages once per strand:

```
  Step Input Binding        Iteration Start            Body Step binding and         Iteration Boundary
  (of the loop)             (iteration N)              Task Execution (iteration N)  (after iteration N)
  ──────────────────        ──────────────────         ──────────────────────────    ────────────────────────────
  enableIf, then            Loop.* CONCRETE for N;     as RFC 0011, per body Step    loop outputs for N,
  maxIterations, then       a fresh instance of        instance, with Loop.*         then until, then next
  parameterSpace (if any),  every body Step;           concrete                      (all read N's values), then
  then every initial and    groups whose inputs are                                  while (reads N + 1's values),
  the first while           concrete are evaluated                                   then the bound
```

### Loop states

A loop has the Step states of [RFC 0011 §Step states](0011-control-flow.md#step-states):

```
                 job creation
                       │
      ┌────────────────┼──────────────────────┐
      ▼                ▼                      ▼
   SKIPPED      PENDING_INPUTS ──bound──► READY ──► RUNNING ──loop ends──┬──every minLength holds──► SUCCEEDED
                       │                    │         │      ▲           │
                       │                    │   fails │      │ (1)       ├──a minLength violated──► FAILED
                       │                    │         ▼      │           │
                       │                    │        FAILED ─┘           │
                       │                    └── first while false ───────┘
                       │                        (zero iterations)
                       ├──enableIf false──► SKIPPED
                       ├──a group fails ──► FAILED, at once
                       └──a dependency FAILED ──► (blocked; never runs)

  (1) every failed body Step instance of the iteration in progress has succeeded after a retry or requeue of its
      Tasks
```

A loop is `RUNNING` while its iterations run. When *until* or *while* ends it, or its first *while* is `false`, the
`minLength` of each `APPEND` loop output is checked: the loop is `SUCCEEDED` if every one holds and `FAILED` if one does
not. Edge (1) is the recovery from the one recoverable failure, a failure of the Tasks of a body Step instance of the
iteration in progress; [Failure](#failure) says what fails a loop and which failures are final. A failed Task of a body
Step whose *onFailure* is `CONTINUE` fails neither its instance nor the loop. A loop with strands is `RUNNING` while any
strand runs and none has failed, ends when every strand has ended, and is `FAILED` while any strand has a failed body
Step instance, even while its other strands go on iterating ([Strands](#strands)); edge (1) waits for every such
strand. A loop with zero strands, or whose every strand has zero iterations, takes the zero-iterations edge from
`READY`, a loop with zero strands with *until* as with *while*.

## Basic Examples

These examples use the conventions of [RFC 0011 §Basic Examples](0011-control-flow.md#basic-examples). Application
command lines and Python modules (`render`, `qc`, `solver`, `pipeline`) are illustrative.

| Example | Body | Condition | Carried state | Loop outputs | After the loop |
|---|---|---|---|---|---|
| [Render, check, and re-render until clean](#render-check-and-re-render-until-clean) | Two Steps, one a fan-out | `until` | `INT`, `LIST[INT]` | `LAST`, `APPEND` | A Step and job outputs |
| [Iterative solver](#iterative-solver) | One Step | `until` | `FLOAT` | `LAST`, `APPEND` | Job outputs |
| [Paginated listing, then fan out](#paginated-listing-then-fan-out) | One Step | `while` | `STRING` | `APPEND` (`LIST[PATH]`, `LIST[INT]`) | A fan-out Step and a job output |
| [Refine each shot until clean](#refine-each-shot-until-clean) | Two Steps, one a fan-out, one strand per shot | `until` | `INT`, `LIST[INT]` | `LAST` and `APPEND`, as lists over the shots | A fan-out Step over the shots and a job output |

### Render, check, and re-render until clean

A render is checked for noise, and the frames that fail are rendered again with twice the samples until none fails.
The body has two Steps, the first of which fans out over the frames still to do. This is the case that the loop
sketch in earlier drafts of RFC 0011 did not cover.

```yaml
specificationVersion: jobtemplate-2023-09
extensions: [EXPR, ENV_PARAMS, CONTROL_FLOW, FEATURE_BUNDLE_1]
name: "Render {{path(RawParam.SceneFile).stem}} until clean"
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
  - name: OutputVideo
    type: PATH
    objectType: FILE
    dataFlow: OUT
    default: "out/beauty.mp4"
  - name: StartSamples
    type: INT
    default: 64
    minValue: 1
  - name: NoiseThreshold
    type: FLOAT
    default: 0.02
  - name: MaxPasses
    type: INT
    default: 6
    minValue: 1
    maxValue: 20
jobOutputDefinitions:
  - name: Passes
    type: INT
    value: "{{len(Steps.Refine.Output.NoisyFrameCounts)}}"
  - name: FinalSamples
    type: INT
    value: "{{Steps.Refine.Output.FinalSamples}}"
steps:
  - name: Refine
    loop:
      variables:
        - name: Samples
          type: INT
          initial: "{{Param.StartSamples}}"
          next: "{{Loop.Samples * 2}}"
        - name: Frames
          type: LIST[INT]
          minLength: 1
          initial: "{{list(Param.Frames)}}"
          next: "{{Steps.CheckPass.Output.NoisyFrames}}"
      until: "len(Steps.CheckPass.Output.NoisyFrames) == 0"
      maxIterations: "{{Param.MaxPasses}}"
      steps:
        - name: RenderPass
          parameterSpace:
            taskParameterDefinitions:
              - name: Frame
                type: INT
                range: "{{Loop.Frames}}"
          bash:
            script: |
              render --scene {{repr_sh(Param.SceneFile)}} --frame {{Task.Param.Frame}} \
                     --samples {{Loop.Samples}} \
                     --out {{repr_sh(Param.OutputPattern.with_number(Task.Param.Frame))}}

        - name: CheckPass
          dependencies:
            - dependsOn: RenderPass
          outputVariables:
            - name: NoisyFrames
              type: LIST[INT]
            - name: MeanNoise
              type: FLOAT
              minValue: 0
          python:
            script: |
              import json
              from qc import check_frames
              report = check_frames({{repr_py(Param.OutputPattern)}}, {{repr_py(Loop.Frames)}},
                                    threshold={{Param.NoiseThreshold}})
              print("openjd_output_var: NoisyFrames=" + json.dumps(report.noisy_frames))
              print(f"openjd_output_var: MeanNoise={report.mean_noise}")
    outputVariables:
      - name: FinalSamples
        type: INT
        collect: LAST
        value: "{{Loop.Samples}}"
      - name: NoisyFrameCounts
        type: LIST[INT]
        collect: APPEND
        value: "{{len(Steps.CheckPass.Output.NoisyFrames)}}"
      - name: MeanNoise
        type: LIST[FLOAT]
        collect: APPEND
        value: "{{Steps.CheckPass.Output.MeanNoise}}"

  - name: EncodeVideo
    dependencies:
      - dependsOn: Refine
    bash:
      script: |
        ffmpeg -nostdin -start_number {{min(Param.Frames)}} -i {{repr_sh(Param.OutputPattern)}} \
               -metadata comment={{repr_sh('max samples ' + string(Steps.Refine.Output.FinalSamples))}} \
               {{repr_sh(Param.OutputVideo)}}
```

* Iteration 0 renders every frame with `StartSamples`. Each later iteration renders only the frames that the
  iteration before it found noisy, because `Frames` is set from `NoisyFrames` at the boundary, and with twice the
  samples. `CheckPass` checks only the frames rendered in its own iteration.
* `until` is checked before `next`, so the loop ends while `Frames` still holds the last frames rendered.
  `minLength: 1` on `Frames` is never violated: `next` runs only when `NoisyFrames` is not empty.
* If frames are still noisy after `MaxPasses` iterations, `Refine` fails, and `EncodeVideo` never runs. A loop that
  should accept the result instead says so in its condition, for example
  `until: "len(Steps.CheckPass.Output.NoisyFrames) == 0 or Loop.Iteration + 1 >= Param.MaxPasses"`.
* `EncodeVideo` reads only `Refine`'s declared outputs. `FinalSamples` has type `int`, not `int?`, because an `until`
  loop runs at least once and `Refine` has no `enableIf`.
* `FinalSamples` is the value of `Loop.Samples` in the last iteration, the samples that iteration rendered with.

The scheduler's view of the Job over time:

```
Refine           READY ─► RUNNING ──────────────────────────────────────────────────► SUCCEEDED (3 iterations)
  [0] RenderPass   240 Tasks, Samples=64  ─► SUCCEEDED
  [0] CheckPass    ─► SUCCEEDED (NoisyFrames=[12, 97, 98])      boundary: Samples=128, Frames=[12, 97, 98]
  [1] RenderPass   3 Tasks, Samples=128   ─► SUCCEEDED
  [1] CheckPass    ─► SUCCEEDED (NoisyFrames=[97])              boundary: Samples=256, Frames=[97]
  [2] RenderPass   1 Task, Samples=256    ─► SUCCEEDED
  [2] CheckPass    ─► SUCCEEDED (NoisyFrames=[])                boundary: until is true
EncodeVideo      READY (gated on Refine) ──────────────────────────────────────────────────────────► RUNNING ─► ...
```

### Iterative solver

A solver steps a relaxation until its residual is below a tolerance. The body is one Step with one Task, and the
loop carries the residual and a damping factor that it halves whenever a step makes the residual worse. Bulk state,
the mesh being relaxed, stays in a file, and only control data flows through the loop.

```yaml
specificationVersion: jobtemplate-2023-09
extensions: [EXPR, ENV_PARAMS, CONTROL_FLOW, FEATURE_BUNDLE_1]
name: "Relax {{path(RawParam.Mesh).stem}}"
parameterDefinitions:
  - name: Mesh
    type: PATH
    objectType: FILE
    dataFlow: IN
  - name: WorkDir
    type: PATH
    objectType: DIRECTORY
    dataFlow: OUT
  - name: Tolerance
    type: FLOAT
    default: 0.000001
    minValue: 0
  - name: StartDamping
    type: FLOAT
    default: 0.8
jobOutputDefinitions:
  - name: Iterations
    type: INT
    value: "{{len(Steps.Relax.Output.ResidualHistory)}}"
  - name: FinalResidual
    type: FLOAT
    value: "{{Steps.Relax.Output.FinalResidual}}"
steps:
  - name: Prepare
    outputVariables:
      - name: Residual
        type: FLOAT
        minValue: 0
    python:
      script: |
        from solver import prepare
        residual = prepare({{repr_py(Param.Mesh)}}, state={{repr_py(Param.WorkDir / 'state.npz')}})
        print(f"openjd_output_var: Residual={residual}")

  - name: Relax
    dependencies:
      - dependsOn: Prepare
    loop:
      variables:
        - name: Residual
          type: FLOAT
          initial: "{{Steps.Prepare.Output.Residual}}"
          next: "{{min(Loop.Residual, Steps.RelaxStep.Output.Residual)}}"
        - name: Damping
          type: FLOAT
          minValue: 0.001       # the loop fails if the damping collapses
          initial: "{{Param.StartDamping}}"
          next: "{{Loop.Damping * 0.5 if Steps.RelaxStep.Output.Residual > Loop.Residual else Loop.Damping}}"
      until: "Steps.RelaxStep.Output.Residual < Param.Tolerance"
      maxIterations: 200
      steps:
        - name: RelaxStep
          outputVariables:
            - name: Residual
              type: FLOAT
              minValue: 0
          python:
            script: |
              from solver import relax_step
              # relax_step keeps the state file at its best so far, so a rejected step changes nothing.
              residual = relax_step({{repr_py(Param.WorkDir / 'state.npz')}}, damping={{Loop.Damping}},
                                    best={{Loop.Residual}})
              print(f"openjd_output_var: Residual={residual}")
    outputVariables:
      - name: FinalResidual
        type: FLOAT
        collect: LAST
        value: "{{Steps.RelaxStep.Output.Residual}}"
      - name: ResidualHistory
        type: LIST[FLOAT]
        collect: APPEND
        value: "{{Steps.RelaxStep.Output.Residual}}"
```

* Both `next` expressions read the values the iteration ran with: `Damping`'s `next` compares the new residual with
  `Loop.Residual` before `Residual`'s own `next` has replaced it.
* A loop whose body is one single-Task Step is the single-Step loop of earlier drafts. Its history is
  `ResidualHistory`, one element per iteration in order.
* The job outputs show the number of iterations and the final residual when the loop succeeds. If the residual is
  still above the tolerance after 200 iterations, or `Damping` falls below its `minValue`, the loop fails with a
  message that names the bound or the constraint.

### Paginated listing, then fan out

A bucket listing is read one page of up to 1,000 keys at a time, following S3's continuation token, and each page is
then processed by its own Task. This replaces the single `Discover` Task of
[RFC 0011 §S3 prefix fan-out with a manifest](0011-control-flow.md#s3-prefix-fan-out-with-a-manifest) when a prefix
holds more keys than one output value should, and it shows a `while` loop with a `STRING` loop variable.

```yaml
specificationVersion: jobtemplate-2023-09
extensions: [EXPR, ENV_PARAMS, CONTROL_FLOW, FEATURE_BUNDLE_1]
name: "Process s3://{{Param.Bucket}}/{{Param.Prefix}}"
parameterDefinitions:
  - name: Bucket
    type: STRING
  - name: Prefix
    type: STRING
  - name: WorkDir
    type: PATH
    objectType: DIRECTORY
    dataFlow: OUT
jobOutputDefinitions:
  - name: ObjectCount
    type: INT
    value: "{{sum(Steps.ListObjects.Output.PageSizes)}}"
steps:
  - name: ListObjects
    loop:
      variables:
        - name: Token
          type: STRING
          initial: "{{''}}"
          next: "{{Steps.ListPage.Output.NextToken}}"
      # The first request has no token, and the last page returns none.
      while: "Loop.Iteration == 0 or Loop.Token != ''"
      maxIterations: 1000
      steps:
        - name: ListPage
          outputVariables:
            - name: Manifest
              type: PATH
              objectType: FILE
            - name: Count
              type: INT
              minValue: 0
              maxValue: 1000
            - name: NextToken
              type: STRING
          python:
            script: |
              import boto3, json, os
              request = {"Bucket": {{repr_py(Param.Bucket)}}, "Prefix": {{repr_py(Param.Prefix)}}, "MaxKeys": 1000}
              token = {{repr_py(Loop.Token)}}
              if token:
                  request["ContinuationToken"] = token
              page = boto3.client("s3").list_objects_v2(**request)
              keys = [o["Key"] for o in page.get("Contents", [])]
              manifest = {{repr_py((Param.WorkDir / 'pages' / 'page_%04d.json').with_number(Loop.Iteration))}}
              os.makedirs(os.path.dirname(manifest), exist_ok=True)
              with open(manifest, "w", encoding="utf-8") as f:
                  json.dump(keys, f)
              print("openjd_output_var: Manifest=" + json.dumps(manifest))
              print(f"openjd_output_var: Count={len(keys)}")
              print("openjd_output_var: NextToken=" + json.dumps(page.get("NextContinuationToken", "")))
    outputVariables:
      - name: Manifests
        type: LIST[PATH]
        objectType: FILE
        collect: APPEND
        value: "{{Steps.ListPage.RawOutput.Manifest}}"
      - name: PageSizes
        type: LIST[INT]
        collect: APPEND
        value: "{{Steps.ListPage.Output.Count}}"

  - name: ProcessPage
    dependencies:
      - dependsOn: ListObjects
    parameterSpace:
      taskParameterDefinitions:
        - name: Manifest
          type: PATH
          range: "{{Steps.ListObjects.RawOutput.Manifests}}"
    python:
      script: |
        import json
        from pipeline import process_key
        with open({{repr_py(Task.Param.Manifest)}}, encoding="utf-8") as f:
            keys = json.load(f)
        for key in keys:
            process_key({{repr_py(Param.Bucket)}}, key)
```

* `while` is checked before each iteration, including the first, and reads only loop variables, `Loop.Iteration`,
  and the Steps the loop depends on. `Loop.Iteration == 0` lets the first request run with no token. At each
  boundary `next` sets `Token` from the page just listed, and `while` then reads the new value.
* `Manifests` collects one `PATH` per iteration. A loop output's *value* is evaluated by the scheduler, so it reads
  the stored, submission-context form, `RawOutput`, as a job output does. `ProcessPage` builds its `PATH` Task
  parameter from the same form, and each Task receives its manifest's path mapped for its own worker.
* `ProcessPage` has one Task per page, so a prefix with 3,500 keys runs four `ListPage` instances and four
  `ProcessPage` Tasks. An empty prefix runs one `ListPage` instance, which reports `Count` 0, and one `ProcessPage`
  Task over an empty manifest.
* The scheduler shows each iteration's `ListPage` instance with its outputs as the loop runs, and `ProcessPage`'s Task
  count becomes known when the loop succeeds.

### Refine each shot until clean

The first example's loop, once per shot: each shot renders and checks its frames, and re-renders its noisy frames with
twice the samples until it is clean. A loop with a `parameterSpace` gives each shot a **strand** of its own, so a shot
that is clean after one pass stops there while a noisier one goes on, and no shot waits for another.

```yaml
specificationVersion: jobtemplate-2023-09
extensions: [EXPR, ENV_PARAMS, CONTROL_FLOW, FEATURE_BUNDLE_1]
name: "Refine {{len(Param.Shots)}} shots"
parameterDefinitions:
  - name: Shots
    type: LIST[STRING]
    default: [sh010, sh020, sh030]
  - name: Frames
    type: RANGE_EXPR
    default: "1-48"
  - name: StartSamples
    type: INT
    default: 64
  - name: NoiseThreshold
    type: FLOAT
    default: 0.02
jobOutputDefinitions:
  - name: PassesPerShot
    type: LIST[INT]
    value: "{{[len(counts) for counts in Steps.Refine.Output.NoisyFrameCounts]}}"
steps:
  - name: Refine
    parameterSpace:                 # one strand per shot
      taskParameterDefinitions:
        - name: Shot
          type: STRING
          range: "{{Param.Shots}}"
    loop:
      variables:
        - name: Samples
          type: INT
          initial: "{{Param.StartSamples}}"
          next: "{{Loop.Samples * 2}}"
        - name: Frames
          type: LIST[INT]
          minLength: 1
          initial: "{{list(Param.Frames)}}"
          next: "{{Steps.CheckPass.Output.NoisyFrames}}"
      until: "len(Steps.CheckPass.Output.NoisyFrames) == 0"
      maxIterations: 6
      steps:
        - name: RenderPass
          parameterSpace:
            taskParameterDefinitions:
              - name: Frame
                type: INT
                range: "{{Loop.Frames}}"
          bash:
            script: |
              render --shot {{repr_sh(Loop.Param.Shot)}} --frame {{Task.Param.Frame}} --samples {{Loop.Samples}}

        - name: CheckPass
          dependencies:
            - dependsOn: RenderPass
          outputVariables:
            - name: NoisyFrames
              type: LIST[INT]
          python:
            script: |
              import json
              from qc import check_shot
              noisy = check_shot({{repr_py(Loop.Param.Shot)}}, {{repr_py(Loop.Frames)}},
                                 threshold={{Param.NoiseThreshold}})
              print("openjd_output_var: NoisyFrames=" + json.dumps(noisy))
    outputVariables:
      - name: FinalSamples
        type: INT
        collect: LAST
        value: "{{Loop.Samples}}"
      - name: NoisyFrameCounts
        type: LIST[INT]
        collect: APPEND
        value: "{{len(Steps.CheckPass.Output.NoisyFrames)}}"

  - name: Encode
    dependencies:
      - dependsOn: Refine
    parameterSpace:
      taskParameterDefinitions:
        - name: Shot
          type: STRING
          range: "{{Steps.Refine.TaskParam.Shot}}"
    bash:
      script: |
        encode --shot {{repr_sh(Task.Param.Shot)}}
```

* `Refine` has one strand per shot, in `Param.Shots` order. Each strand has its own `Loop.Iteration`, its own
  `Samples` and `Frames`, and its own `until`; `Loop.Param.Shot` tells its body Steps which shot it is.
* Each loop output is a list with one element per strand: `FinalSamples` is a `list[int]` such as `[64, 256, 128]`, and
  `NoisyFrameCounts` a `list[list[int]]` such as `[[0], [3, 1, 0], [2, 0]]`, whose inner lists have one element per
  iteration of their strand. The job output gives the passes per shot, `[1, 3, 2]`.
* `Encode` fans out over `Steps.Refine.TaskParam.Shot`, the strands' parameter values. They are known at Job creation
  here, because they read only `Param.Shots`, so `Encode`'s Tasks are known before `Refine` starts, though `Encode`
  waits for the whole loop.
* If one shot is still noisy after 6 passes, `Refine` fails, and no strand starts another iteration.
* `FinalSamples` is a `LAST` output, which a loop with strands may have only with `until` (see
  [`<LoopOutputVariableDefinition>`](#loopoutputvariabledefinition)).

The scheduler's view, with three shots:

```
Refine             READY ─► RUNNING (3 strands) ─────────────────────────────────────────────► SUCCEEDED
  [Shot=sh010] [0] RenderPass, CheckPass ─► SUCCEEDED (NoisyFrames=[])           strand ends after 1 iteration
  [Shot=sh020] [0] ─► SUCCEEDED ([4, 9, 31]) ─► [1] ─► SUCCEEDED ([9]) ─► [2] ─► SUCCEEDED ([])
  [Shot=sh030] [0] ─► SUCCEEDED ([2, 40]) ─► [1] ─► SUCCEEDED ([])
Encode             3 Tasks known at Job creation; READY once Refine succeeds
```

Without a `parameterSpace` on the loop, the same work is a loop whose body fans out over every shot's noisy frames, with
a condition over all the shots, so every shot's pass waits for the slowest shot's (see [Design Choice
13](#13-a-loop-with-a-parameterspace-runs-one-strand-per-combination)).

## Motivation

[RFC 0011](0011-control-flow.md) makes a Job's width depend on data produced while it runs: how many Tasks a Step
has, and whether it runs. It keeps the step graph fixed, so it can't express work whose amount depends on its own
results: work that runs, looks at what it produced, and decides whether to run again. RFC 0011 lists this as use
case U17. An early sketch covered it with a single Step whose Tasks ran one after another, each one's parameters
computed from the Task before it, and noted what that sketch could not do: repeat a group of Steps, such as render,
check, and re-render until clean.

The requirement that motivates this RFC is that group. Users need a set of Steps, each with its own parameter space,
host requirements, and environments, repeated as a unit until a condition holds, with what each repetition learns
passed to the next. The cases:

* **Render, check, re-render.** A render Step fans out over frames, a check Step finds the bad ones, and the frames
  that failed are rendered again with different settings until the check passes. The render and the check need
  different hosts, so they can't be one Step.
* **Converge.** A solver, an optimizer, or a training loop steps until a residual, a loss, or a validation score is
  good enough, and adapts a step size or learning rate from one iteration to the next. Some bodies are one Step;
  others alternate a simulation Step and an analysis Step.
* **Paginate.** An API that returns results a page at a time, with a continuation token, is read until the token runs
  out. One Step per page keeps each output value small.
* **Refine adaptively.** A coarse pass, an error estimate, and a refined pass over the regions with the largest
  error, repeated until the estimate is below a threshold.
* **Repeat per item.** Each of a set of items, such as the shots of a sequence or the agents of a workflow that runs
  several in parallel, repeats its own work until its own condition holds, and the items shouldn't wait for each
  other. Metaflow's recursive step inside a `foreach` is this case.

### Workarounds in use today

* **Unrolling.** The template repeats the body a fixed number of times, as `Render1`, `Check1`, `Render2`,
  `Check2`, and so on, each copy disabled by `enableIf` once an earlier check passes. It works under RFC 0011 but
  makes the template as long as the largest number of passes it allows, every copy's `Steps.*` symbols optional, and
  the history scattered over differently named Steps.
* **Resubmission.** The last Step of a Job submits the next Job. It isn't portable across schedulers, needs
  credentials in the Task, and splits one piece of work over several Jobs that nothing ties together.
* **A loop inside one Task.** One long Task runs every pass itself. It can't fan a pass out over many hosts, can't
  use different hosts for different Steps of the body, and a scheduler sees one opaque Task.

### Why a group of Steps

A loop over one Step can't use different hosts or environments for different parts of the body, and can't fan out
inside the body, which the render, check, re-render case needs. A loop whose body is a group of Steps covers the
one-Step case as a body of one Step, so one construct serves both. Because the body is made of ordinary Step
templates, everything RFC 0011 and RFC 0012 define for a Step, such as parameter spaces computed at binding,
`enableIf`, outputs, chunking, and host requirements, works inside it without new rules.

### Backward compatibility

A loop is available only in a template that lists `CONTROL_FLOW`, which already requires a scheduler that implements
it to reject what it doesn't understand (see
[RFC 0011 §Backward compatibility](0011-control-flow.md#backward-compatibility)). Nothing in a template without a
`<StepLoop>` entry changes meaning.

## Technical Requirements

The requirements of [RFC 0011 §Technical Requirements](0011-control-flow.md#technical-requirements) apply. For loops
they mean:

1. **Fixed step graph (RFC 0011 item 3).** The body's Steps, their names, their dependencies, and their output types
   are in the template and validated before submission. The number of iterations is late-bound, as a Task count is.
2. **Bounded (RFC 0011 item 7).** Every loop declares a maximum number of iterations, within a limit of this
   specification, so its number of iterations, or of each strand's, is bounded when the Job is created. Its number of
   strands and its Task counts are bounded only by scheduler limits, as a Step's Task count is ([Limits](#limits)
   items 2 and 6).
3. **Fail fast and at the cause (RFC 0011 items 4 and 5).** Every reference in a loop and its body is checked at
   template validation, and an error in a loop's own expressions fails the loop when it is evaluated, naming the
   expression.
4. **Deterministic (RFC 0011 item 6).** What an iteration sees does not depend on scheduling. Iterations run in order,
   never overlap, and read only declared state. With strands this holds within each strand: a strand reads nothing of
   another, so the order in which strands progress changes when results arrive, not what they are, except which
   failure is reported when a limit or a final failure ends the loop. Under *onFailure*
   `CONTINUE` on a body Step or on a Step the loop depends on, that Step's `TaskFailed`, and so the number of
   iterations, can depend on the scheduler's retries (RFC 0011 Technical Requirement 6).
5. **Visible.** A scheduler can show each iteration, its Steps, its Tasks, and the values it ran with, and a reader can
   see from the template exactly what one iteration passes to the next.

## Design Choices

### 1. A loop is a Step-list entry that contains a sub-graph of Steps

The loop is one entry in `steps`, with the Steps it repeats nested under it. Which Steps repeat, where the loop
begins and ends, and what crosses its boundary are all visible in the template's structure. The rest of the step
graph treats the loop as one node, so the rule of the base specification that Step dependencies form an acyclic graph
holds unchanged, at the top level and inside the body, and a scheduler that orders Steps by their dependencies needs
no notion of a back edge.

The alternatives are in [Rejected Ideas](#rejected-ideas): cyclic `dependsOn` edges between Steps, the single-Step
loop of RFC 0011's earlier sketch, Tasks that add Steps, and unbounded loops.

### 2. The back edge is the loop variables' `next`

The "circular dependency" that a loop needs, a later iteration depending on an earlier one, is the evaluation of
`next`, `until`, and `while` at the iteration boundary. Those expressions read the outputs of the iteration that
just finished and produce the values the next one starts with. Making it an expression rather than an edge:

* **States the data that crosses.** A reader sees every value that one iteration passes to the next, with its type
  and constraints, in `variables`. A cyclic edge would let any Step of iteration `N + 1` read anything of iteration
  `N`, and leave the reader to find out what matters.
* **Keeps `Loop.*` concrete for an iteration.** Every body Step reads the same values for the whole iteration, so
  its parameter space, host requirements, and Step Environments can be bound when the iteration starts, as RFC 0011's
  progressive binding wants.
* **Uses the existing evaluator.** `next` is an EXPR expression over RFC 0011's `Steps.*` symbols, evaluated as a
  materialization expression is, by the scheduler, under EXPR's limits.

All `next` expressions read the values of the iteration that just finished, never each other's new values, so their
order in `variables` doesn't matter and a swap (`next: "{{Loop.B}}"` and `next: "{{Loop.A}}"`) works.

### 3. Iterations run one after another and instantiate the whole body

Each iteration creates a fresh instance of every body Step. An instance is an ordinary Step for every rule of
RFC 0011 and RFC 0012: it has its own states, its own binding, its own Tasks, and its own outputs. Iteration `N + 1`
starts only after every instance of iteration `N` has succeeded or been skipped and the loop has decided to go on.

Overlapping iterations, for example starting iteration `N + 1`'s render while iteration `N`'s check still runs, would
need the next iteration's inputs before the current one has produced them. Pipelining of that kind is a different
construct, and the dependent half of it is already `TASK_DEPENDENCIES`. A loop that wants parallelism puts it inside
the body, where any Step can fan out.

In a loop with a `parameterSpace`, this holds within each strand; the strands run independently of each other (see
[Design Choice 13](#13-a-loop-with-a-parameterspace-runs-one-strand-per-combination)).

Instantiating the body afresh, rather than appending Tasks to the same Steps, keeps each iteration's outputs and
states separate, so `Steps.CheckPass.Output.NoisyFrames` always means this iteration's check, a scheduler can show
iterations side by side, and RFC 0011's rule that a producer's outputs are never partial (complete only when every
Task has succeeded, or `null` if a Task failed finally under *onFailure* `CONTINUE`) needs no exception.

### 4. Exactly one of `while` and `until`

A loop declares either `while`, checked before each iteration including the first, or `until`, checked after each
iteration. `until` can read the iteration's body Steps directly, and its loop always runs at least once, so its
`LAST` outputs are never `null`. `while` reads only loop variables and the loop's dependencies, so it can be checked
before any body runs, and its loop may run zero times.

A loop must have one. A loop with neither would run until `maxIterations`, and because reaching the bound fails the
loop (see [Design Choice 5](#5-maxiterations-is-required-and-reaching-it-fails-the-loop)), it would always fail; if
instead reaching the bound succeeded for such a loop, a forgotten condition would silently run every loop to its
bound. A fixed number of iterations is written with a condition: `while: "Loop.Iteration < Param.Passes"`. A loop
with both would need an order between them and an answer to which one's zero-iteration rule applies, for no case
that one condition plus `and` can't express.

**The form.** `while` and `until` are expression fields of type `bool` (RFC 0010's Template Schemas §7.6), written
without `{{ }}`, as a loop's *enableIf* and every other *enableIf* are ([RFC 0011 Design Choice
12](0011-control-flow.md#12-enableif-is-rfc-0010s-field-on-more-entities)). Mark Wiebe decided this on 2026-11-12 (Open
Question 9). Each holds one condition and interpolates nothing, so RFC 0011's reasons for *enableIf* apply to them
unchanged: the braces admit errors that exist only because of them, and a format string's implicit conversions would
turn a `string` result such as `'yes'` into `true`. Under an expression field a condition over a string is written as a
comparison, as in the paginated listing's `Loop.Token != ''`, and every condition in a template has one form. A loop's
*maxIterations*, its variables' *initial* and *next*, and its outputs' *value* stay format strings: each computes a
value of a given type, `int` for *maxIterations* and the declared type for the others, rather than deciding a condition,
and is converted to that type, as a job output's *value* is.

### 5. `maxIterations` is required, and reaching it fails the loop

Whether a loop terminates can't be checked statically, so every loop declares a bound, at most 1,000, that is known
when the Job is created (see [Limits](#limits)). This is how a loop meets
[RFC 0011 Technical Requirement 7](0011-control-flow.md#technical-requirements): the work of a Job with loops is
bounded at Job creation, and a scheduler can show the bound. In a loop with a `parameterSpace` the bound applies to
each strand, and the loop's total is the number of strands times the bound, known once its strands are, as a Step's
Task count is known once its parameter space is (see [Design Choice
13](#13-a-loop-with-a-parameterspace-runs-one-strand-per-combination)).

A loop that would start iteration `maxIterations` fails. The alternative, ending the loop quietly with the last
iteration's values, would hand the Steps after the loop a result that its own condition says isn't done, such as a
render that is still noisy or a solver that hasn't converged, as if it were. The condition is where an author says
what "done" means. A loop that should accept its result after a number of tries says so there, as in the first
example, and then the bound is a safety net that a correct template never reaches. Earlier drafts of RFC 0011
sketched the same rule for loop Steps.

### 6. Body Steps read the loop, their dependencies in the body, and the loop's dependencies

A body Step may read `Loop.*`, the `Steps.*` symbols of body Steps it lists in its own `dependencies` (the instances of
the same iteration), and the `Steps.*` symbols of the Steps the loop depends on. It may not read any other Step, nor
an earlier iteration's instances.

* **The loop's dependencies stand in for the body's.** A body Step's `dependencies` name only Steps in the same body,
  because a body Step can't start before its loop does, and its loop starts only after its own dependencies are
  satisfied. Requiring each body Step that reads `Steps.Setup.*` to name the loop's dependency again would be an
  edge that never changes scheduling. RFC 0011's rule that a Step reads only its direct dependencies is kept in
  spirit: the edge that orders the read is on the loop, one level up, where a reader looks for it.
* **No reads of earlier iterations.** A body that could read `Steps.CheckPass` of iteration `N - 1` would have a
  second, undeclared channel between iterations, and which iteration a reference meant would depend on context. State
  that must cross goes through a loop variable, where it is declared and typed.

The loop's own boundary expressions, `next`, `until`, and the loop outputs' *value*, may read any body Step of the
iteration that just finished, not only the ones without dependents, because the boundary waits for the whole body.

### 7. Steps after a loop read only its declared outputs

A Step after the loop reads `Steps.<LoopName>.Output.<VarName>`, and never a body Step. A body Step has one instance
per iteration, so `Steps.CheckPass.Output.Score` outside the loop would have no single meaning: the last iteration's,
a list over every iteration, or whichever iteration ran it last. Loop outputs make the choice explicit, with a type
and a collect mode, and leave the body's Steps free to change without breaking the Steps after it. Job outputs follow
the same rule. This is the same choice RFC 0011 makes for Step outputs in general, a declared interface rather than
access to internals, applied to the loop as a producer.

### 8. Loop outputs are evaluated after each iteration and collected as `LAST` or `APPEND`

A loop output has a *value* expression, evaluated at each iteration boundary, and a `collect` mode from RFC 0012 that
says how the values combine: `LAST` keeps the final iteration's value, and `APPEND` keeps one value per iteration, in
order. Evaluating the value every iteration, rather than once at the end, lets a scheduler show the history as the
loop runs, checks each value against the output's constraints where it is produced, and keeps `APPEND`'s list in
iteration order, which a final evaluation could not reconstruct.

`collect` is required, and `ONCE` is not allowed. Under RFC 0012, `ONCE` means exactly one report; for a loop that
would mean "exactly one iteration produces a value", which is rarely what an author wants and leaves open what a
second iteration does. Requiring `LAST` or `APPEND` makes a reader see at once whether a value is the final one or a
history.

A loop with zero iterations, which only a `while` loop can have, gives `null` for a `LAST` output and `[]` for an
`APPEND` output, as RFC 0011 gives `null` for a skipped Step and `[]` for an empty fan-out. Its `LAST` outputs are
therefore typed `T?`, and an `until` loop's `T`. A loop with a `parameterSpace` collects each output over its strands,
so a zero-iteration strand's `null` would be a list element, which EXPR forbids; such a loop may have `LAST` outputs
only with `until` (see [Design Choice 13](#13-a-loop-with-a-parameterspace-runs-one-strand-per-combination)).

### 9. `Loop.Iteration` counts from 0

`Loop.Iteration` is the index of the current iteration, starting at 0. Expression lists, `range`, and the lists of
RFC 0011 are indexed from 0, and element `i` of an `APPEND` loop output belongs to iteration `i`, as element `i` of a
multi-Task producer's output belongs to its `i`-th Task. In a loop with a `parameterSpace`, each strand counts its
own iterations from 0, and element `j` of the `i`-th inner list of an `APPEND` output belongs to iteration `j` of
strand `i`. A 1-based counter reads better in a file name or a log
(`pass 1`) and is one loop variable away, as in the example in [A loop at a glance](#a-loop-at-a-glance), or
`Loop.Iteration + 1` in place.

### 10. Step names are unique across the whole template

Every Step of the template, at the top level or in a loop's body, and every loop, has a name that differs from all
the others. `Steps.<Name>` then always names one Step, a log or an error message names a Step unambiguously, and a
scheduler can key its records by name. Scoping body Step names to their loop would let two loops each have a
`Render`, at the cost of a rule for what `Steps.Render` means in a loop's expressions versus outside it, and of
qualified names everywhere else. An author who wants the same body in two loops can prefix the names.

### 11. A separate `<StepLoop>` element

The `steps` list accepts two kinds of entry: a `<StepTemplate>`, as today, and a `<StepLoop>`, recognized by its
`loop` property. A loop could instead be a `<StepTemplate>` with an optional `loop` field that excludes `script`
and the other fields that only a Step with Tasks has. A separate element:

* **Validates simply.** In JSON Schema, a `<StepLoop>` is an object with a required `loop` and no other properties
  than its own, and a `<StepTemplate>` is unchanged apart from not allowing `loop`. A `loop` field on
  `<StepTemplate>` would need a list of properties that it excludes, kept up to date as later extensions add
  properties to Steps.
* **Reads as what it is.** A loop has no script, Tasks, host requirements, or Step Environments, and its
  `outputVariables` have a required *value* that a Step's do not. Separate elements document separate shapes.

The two share `name`, `description`, `enableIf`, `dependencies`, and `parameterSpace`, with the same schema (except
that a loop's *parameterSpace* has no `CHUNK[INT]` parameter), so a
tool that walks the step graph treats both alike. On a loop, `parameterSpace` gives strands rather than Tasks (see
[Design Choice 13](#13-a-loop-with-a-parameterspace-runs-one-strand-per-combination)).

### 12. Loops are part of `CONTROL_FLOW`

RFC 0011's sketch proposed a separate `STEP_LOOPS` extension. This RFC puts loops in `CONTROL_FLOW`, for the reasons
[RFC 0011 Design Choice 1](0011-control-flow.md#1-variable-data-flow-is-part-of-control_flow-not-a-standalone-extension)
gives for one extension: a loop needs every other part of `CONTROL_FLOW`, its body Steps are ordinary
`CONTROL_FLOW` Steps, and splitting the name would freeze one half. The cost is that a scheduler must implement loops
to advertise `CONTROL_FLOW`, which makes the extension larger still; [Open Questions](#open-questions) item 4 asks
whether that cost is worth a separate name.

### 13. A loop with a `parameterSpace` runs one strand per combination

"Refine each of 20 shots until clean" is 20 independent loops: each shot repeats its own work until its own condition
holds. A loop may have a `parameterSpace`, the same element a Step has, and then runs one **strand** per combination,
each a loop of its own with its own iterations, loop variables, condition, and bound, reading its parameters as
`Loop.Param.<Name>`. The choices:

* **Strands are independent.** No strand waits for another: strand 0 can end after one iteration while strand 1 is in
  its third. Metaflow's recursive step inside a `foreach` behaves this way, since each split recurses on its own and
  only the join after the loop waits for every split, and Metaflow's documentation gives parallel agents that each keep
  their own state as its example. A loop is still one node of the step graph, and the Steps after it wait for every
  strand, as they wait for every Task of a Step.
* **Outputs are lists over strands.** A loop output collects over the strands in parameter-space iteration order, as a
  multi-Task Step's outputs collect over its Tasks ([RFC 0011 Design Choice
  4](0011-control-flow.md#4-output-shape-is-determined-by-the-template) and
  [§Reductions](0011-control-flow.md#reductions)), so a `LAST` output of type `T` is a `list[T]`, an `APPEND` output a
  ragged `list[list[E]]`, and `Steps.<Loop>.TaskParam.*` gives the strands' parameter values, aligned with the outputs.
  A consumer writes what it writes for a multi-Task Step. `TaskParam` names a value that is not a Task's; a second name
  for the same idea, such as `StrandParam`, would make a reader learn two.
* **Two typing bans keep the lists valid.** A `LIST[LIST[INT]]` loop output would need a third level of list nesting,
  which EXPR doesn't have, as for a multi-Task Step's outputs ([RFC 0012
  §`<OutputVariableDefinition>`](0012-step-output-variables.md#outputvariabledefinition)). A `LAST` output of a `while`
  loop would need a `null` element for a strand that ran zero iterations, and a list can't hold `null`. Typing the whole
  output `list[T]?`, `null` when any strand ran zero iterations, would lose every strand's value because one had nothing
  to do; the ban is found by `openjd check`. A `while` loop with strands uses an `APPEND` output instead. The second
  ban can be relaxed later, with a `default` for a zero-iteration strand, and the first with a third level of list
  nesting in EXPR, without breaking a template.
* **A failure in one strand fails the loop.** The loop is one node, so its dependents wait for every strand, and a
  failed strand blocks them. A recoverable failure, a failed Task of a strand's iteration in progress, stops that strand
  and makes the loop `FAILED`, but the other strands go on iterating, because a retry may succeed and holding them would
  turn one flaky Task into a barrier for all. A scheduler MAY hold them instead (Open Question 11). A final failure
  stops every strand from starting another iteration, since the loop can no longer succeed.
* **The bound applies per strand.** *maxIterations* is still one value known at Job creation, and bounds each strand.
  The number of strands is a computed parameter space, bounded only by a scheduler's limit, as a Step's Task count is
  ([RFC 0011 Technical Requirement 7](0011-control-flow.md#technical-requirements)). A required `maxStrands`, read only
  from `Param.*`, would restore a Job-creation bound on the loop's total, at the cost of a field no Step has for its
  Tasks; it can be added later.
* **Loops still don't nest.** A strand has the loop's body, which may not contain a loop.

The alternatives:

* **A body that fans out over the items, with a condition over all of them.** This needs no new construct. A loop
  variable holds the items still running, the body fans out over it, `next` keeps the items whose Task asked for
  another iteration, and `until` stops when none did:

  ```yaml
  - name: ActLoop
    dependencies:
      - dependsOn: Start
    loop:
      variables:
        - name: Active
          type: LIST[INT]
          initial: "{{[i for i in range(Steps.Start.Output.Items)]}}"
          next: "{{[Steps.Act.TaskParam.I[t] for t in range(len(Steps.Act.Output.Again)) if Steps.Act.Output.Again[t]]}}"
      until: "not any(Steps.Act.Output.Again)"
      maxIterations: 100
      steps:
        - name: Act
          parameterSpace:
            taskParameterDefinitions:
              - name: I
                type: INT
                range: "{{Loop.Active}}"
          outputVariables:
            - name: Again
              type: BOOL
          # ...
    outputVariables:
      - name: ActiveHistory
        type: LIST[LIST[INT]]
        collect: APPEND
        value: "{{Loop.Active}}"
  ```

  It works, and gives each item its own number of iterations, but every item's iteration `N + 1` waits for every
  item's iteration `N`, so each iteration takes as long as its slowest item, and per-item state has to be carried as
  lists indexed by item, which a loop variable can hold only while each item's state is a scalar or a `LIST[INT]`. It
  creates one body Step instance per iteration, where strands create one per strand per iteration, so it remains the
  pattern for a scheduler that wants fewer instances (Open Question 10).
* **An outer loop over the items, with an inner loop per item.** This needs nested loops (Open Question 1), and the
  outer loop's iterations run one after another, so the items would too.
* **A Task that depends on the previous Task of its own Step**, with `TASK_DEPENDENCIES`. A Step's Tasks are fixed
  before any of them runs ([RFC 0011 §Step input binding](0011-control-flow.md#step-input-binding)), so such a chain
  can't stop early, and a Task can't read another Task's outputs, so it can't pass state. It is an ordering feature of
  `TASK_DEPENDENCIES`.
* **A per-item group of Steps**, a new step-list entry with a `parameterSpace` whose body may contain loops, run once
  per combination. It covers more, such as a Step after the loop that runs for each item as soon as that item's loop
  ends, but it is a second kind of container beside `<StepLoop>`, with its own scope and output rules. A loop with
  strands is the case of it whose body is one loop, so it can be added later.

### 14. Design tenets

* **Portable.** A loop is defined in terms of Steps, which every scheduler already runs, plus two evaluation stages,
  iteration start and the iteration boundary.
  A scheduler can implement it by creating each iteration's Steps when the iteration starts. The tension is the
  added work for schedulers whose Jobs have a fixed set of Steps once created.
* **Expressive.** One construct covers loops of one Step and of many, `while` and `until`, carried state of any output
  type, histories, and, with a `parameterSpace`, a loop per item. The fixed graph rules out loops that change their body
  or nest, which are Future Work.
* **Human readable and writable.** The body is written as ordinary Steps, and what crosses an iteration is listed in
  `variables`. The tensions: a `while` loop that must run at least once needs `Loop.Iteration == 0 or ...`, and a
  1-based counter needs a variable.
* **Tooling parseable.** The loop, its body, its state, its bound, and its outputs are declared and checked before
  submission, and the bound is known at Job creation. The tension is that a Job's total Task count is not known until
  its loops end, and a loop's number of strands not until its `parameterSpace` is evaluated, which RFC 0011 already
  accepts for computed parameter spaces; a scheduler reports each iteration as it runs.

## Specification

Every field, symbol, and behavior in this section is part of the `CONTROL_FLOW` extension (see
[RFC 0011 §Extension name and dependencies](0011-control-flow.md#extension-name-and-dependencies)), and is
available only in a Job Template whose `extensions` list includes `CONTROL_FLOW`.

### Terminology

The terms of [RFC 0011 §Terminology](0011-control-flow.md#terminology) and
[RFC 0012 §Terminology](0012-step-output-variables.md#terminology) apply. This RFC adds:

| Term | Definition |
|------|------------|
| **Loop** | An entry of the Job Template's `steps` list that is a `<StepLoop>`. It is a node of the step graph, with a name, dependencies, an optional `enableIf`, and the states of a Step, and has no Tasks of its own. |
| **Body** | The Steps listed in a loop's `loop.steps`. Each is a **body Step**. |
| **Top-level Step** | A Step or loop listed directly in the Job Template's `steps`, not in a body. |
| **Iteration** | One run of a loop's body. Iterations are numbered from 0 in the order they run, within each strand. |
| **Strand** | One run of a loop for one combination of its `parameterSpace`, with its own iterations, loop variables, condition, and bound. A loop without a `parameterSpace` has one strand, which this RFC calls the loop. Strands are numbered by their position in the parameter space's iteration order. |
| **Loop parameter** | A Task parameter definition of a loop's `parameterSpace`, read in a strand as `Loop.Param.<Name>`. |
| **Body Step instance** | The Step that a body Step becomes in one iteration, with its own states, binding, Tasks, and outputs. It is identified by its loop, its strand, its iteration index, and its body Step's name, written `<LoopName>[<Iteration>].<BodyStepName>` in this RFC, or `<LoopName>[<Param>=<Value>, ...][<Iteration>].<BodyStepName>` in a loop with a `parameterSpace`, where a strand is keyed by its index and the parameter form is for display, since two strands may have equal values. Its `Step.Name` is the body Step's `name`, the same in every strand and iteration. |
| **Loop variable** | A typed value declared in a loop's `variables`, set by `initial` before the first iteration and by `next` at each iteration boundary, and read as `Loop.<Name>`. |
| **Loop output** | A typed value declared in a loop's `outputVariables`, evaluated at each iteration boundary, collected by `LAST` or `APPEND`, and read after the loop as `Steps.<LoopName>.Output.<Name>`. |
| **Iteration start** | The evaluation stage at which a loop creates an instance of every body Step for an iteration of a strand and evaluates each instance's groups whose inputs are concrete. |
| **Iteration boundary** | The evaluation stage after every body Step instance of an iteration of a strand has succeeded or been skipped, at which the loop outputs, `until`, `next`, `while`, and the bound are evaluated for that strand. |

### Schema modifications

> Changes to [the template schema](https://github.com/OpenJobDescription/openjd-specifications/wiki/2023-09-Template-Schemas).

#### Job Template

> A modification to [`1.1. Job Template`](https://github.com/OpenJobDescription/openjd-specifications/wiki/2023-09-Template-Schemas#11-job-template)

```diff
- steps: [<StepTemplate>, ...]
+ steps: [ <StepTemplate> | <StepLoop>, ... ]
```

Changed semantics of *steps*: with `CONTROL_FLOW`, an element that has a `loop` property is a
[`<StepLoop>`](#steploop), and every other element is a `<StepTemplate>`. Constraints:

1. The names of all Steps of the template, top-level Steps, loops, and the body Steps of every loop, are distinct.
   This replaces the rule of §3, item 1, that each Step's name differs from those of the other Steps.
2. A top-level Step's `dependencies` name only top-level Steps.

In these constraints and the others of this RFC on `dependencies`, an entry is one that names a Step. An `environment:`
entry (RFC 0010) names an Environment instead, and these constraints don't apply to it.

#### `<StepLoop>`

A `<StepLoop>` is the object:

```yaml
name: <StepName>
description: <Description> # @optional
enableIf: <Expression> # @optional @expr bool
dependencies: [ <StepDependency>, ... ] # @optional
parameterSpace: <StepParameterSpaceDefinition> # @optional
loop: <LoopDefinition>
outputVariables: [ <LoopOutputVariableDefinition>, ... ] # @optional
```

Where:

1. *name* — The loop's name, by which other Steps depend on it and read its outputs as `Steps.<name>.*`. A
   `<StepName>`, unique among all Steps of the template.
2. *description* — As on `<StepTemplate>`.
3. *enableIf* — Whether the loop runs. It is the same field as a `<StepTemplate>`'s *enableIf*, RFC 0010's expression
   field of type `bool`, with the same form, meaning, scope, and constraints (see [RFC 0011
   §`<StepTemplate>`](0011-control-flow.md#steptemplate) and [RFC 0011 Design Choice
   12](0011-control-flow.md#12-enableif-is-rfc-0010s-field-on-more-entities)), where `Step.Name` is the loop's name. It
   is evaluated as a Step's is, at Job creation if its inputs are concrete then and otherwise at step input binding
   (see [Loop binding](#loop-binding)). If it is `false`, the loop is `SKIPPED`: no iteration runs, none of its other
   fields is evaluated, and its `Steps.<name>.*` symbols are `null`.
4. *dependencies* — The top-level Steps the loop depends on. The loop's first iteration starts only when every one is
   satisfied, and the Steps listed here are those whose `Steps.*` symbols the loop's expressions and its body Steps
   may read (see [`Steps.*` in and around a loop](#steps-in-and-around-a-loop)). Constraints and satisfaction as for a
   `<StepTemplate>` (see [RFC 0011 §`<StepDependency>`](0011-control-flow.md#stepdependency)).
5. *parameterSpace* — The loop's strands: the loop runs one strand per combination of this space, as a Step runs one
   Task per combination of its own (see [Strands](#strands)). It is a `<StepParameterSpaceDefinition>`, as on a
   `<StepTemplate>` (Template Schemas §3.4), with the same constraints and the same rules for computed ranges, empty
   spaces, and range length ([RFC 0011 §Task parameter ranges](0011-control-flow.md#task-parameter-ranges)), except that
   a Task parameter of type `CHUNK[INT]` is an error: a strand runs no Action, so there is nothing to group into chunks.
   Its `range`s and their other format strings, but not its *combination*, may reference `Param.*` (except `PATH` and
   `LIST[PATH]` parameters), `RawParam.*`, `Job.Name`, `Job.EnvNames`, `Step.Name` (the loop's name), and the `Steps.*`
   symbols of the loop's dependencies (see [`Steps.*` in and around a loop](#steps-in-and-around-a-loop)). It may not
   reference `Loop.*`, `RawLoop.*`, the body's Steps, `Task.*`, `Session.*`, or names bound by `let`. As in a Step's, a
   `range` given as a list, or computed by a format string, may repeat a value (a range expression cannot, since its
   elements may not overlap). No other rule of the base specification or its extensions requires a Task parameter's
   values to be distinct, except RFC 0012's rule for the `CHUNK[INT]` parameter of a Step that declares
   *outputVariables* ([RFC 0012 §Chunked Steps](0012-step-output-variables.md#chunked-steps)), which a loop cannot have.
   Each repetition is its own combination, so `range: [1, 1, 2]` gives three strands, two of them with the value 1, each
   with its own iterations and its own element of each loop output and of `TaskParam`. Strands are identified by their
   position in parameter-space iteration order, not by their values (see [Terminology](#terminology)). Without a
   *parameterSpace*, the loop has one strand.
6. *loop* — The loop's variables, condition, bound, and body. See [`<LoopDefinition>`](#loopdefinition).
7. *outputVariables* — The loop's outputs. See
   [`<LoopOutputVariableDefinition>`](#loopoutputvariabledefinition). Constraints:
    1. Minimum number of elements: If provided, then this list must contain at least one element.
    2. Maximum number of elements: 32.
    3. No two elements in this list may have the same value for the `name` property.

A `<StepLoop>` has no other properties: in particular no `script`, `hostRequirements`,
`stepEnvironments`, `let`, or `onFailure` ([RFC 0011 Design Choice
14](0011-control-flow.md#14-a-step-may-continue-after-its-tasks-fail)); its body Steps may have `onFailure`. Its
`dependencies` may not have an `environment:` entry (RFC 0010): a loop has no Sessions, so it requests no Environment,
and it has no Environment selection (see [RFC 0011 §`<Environment>`](0011-control-flow.md#environment)). Its body Steps
may have `environment:` entries.

Where the base specification and RFC 0011 speak of a Step as a node of the step graph, by its name, its
`dependencies`, its *enableIf*, its state, or the `dependsOn` of another Step, a loop is a Step. It has no Tasks or
Sessions of its own, and has Task parameters only in its *parameterSpace*, where each combination is a strand.

##### `<LoopDefinition>`

A `<LoopDefinition>` is the object:

```yaml
variables: [ <LoopVariableDefinition>, ... ] # @optional
while: <Expression> # @optional @expr bool
until: <Expression> # @optional @expr bool
maxIterations: <int> | <FormatString> # @fmtstring
steps: [ <StepTemplate>, ... ]
```

Where:

1. *variables* — The loop variables. See [`<LoopVariableDefinition>`](#loopvariabledefinition). Constraints:
    1. Minimum number of elements: If provided, then this list must contain at least one element.
    2. Maximum number of elements: 32.
    3. No two elements in this list may have the same value for the `name` property.
2. *while* — Whether to run another iteration, checked before each iteration, including the first. It is an expression
   field of type `bool` (RFC 0010's Template Schemas §7.6), as a loop's *enableIf* is, so it is written without `{{ }}`
   and a `null` result is an error. It may reference `Param.*` (except `PATH` and `LIST[PATH]` parameters),
   `RawParam.*`, `Job.Name`, `Job.EnvNames`, `Loop.*` and `RawLoop.*` (with values whose type is or contains `path` only
   through `RawLoop.*`), and the `Steps.*` symbols of the loop's dependencies (see [`Steps.*` in and around a
   loop](#steps-in-and-around-a-loop)). It may not reference the body's Steps, `Step.Name`, `Task.*`, `Session.*`, or
   names bound by `let`.
3. *until* — Whether to stop, checked after each iteration. An expression field of type `bool`, as *while* is. It may
   reference everything *while* may, and the `Steps.*` symbols of every body Step of the loop.
4. *maxIterations* — The most iterations the loop may run. Its target type is `int`. It may reference only `Param.*`
   (except `PATH` and `LIST[PATH]` parameters), `RawParam.*`, `Job.Name`, and `Job.EnvNames`, so it is known at Job
   creation. Its value must be from 1 to 1,000.
5. *steps* — The body: the Steps that run in each iteration. Constraints:
    1. Minimum number of elements: 1.
    2. Each element is a `<StepTemplate>`. A `<StepLoop>` in a body is an error: loops do not nest.
    3. Each body Step's `dependencies` name only Steps in the same body, and the body's dependency graph is acyclic.

Constraints:

1. Exactly one of *while* and *until* is present.
2. With *while*, the loop runs as long as *while* is `true` before an iteration. With *until*, the loop runs at least
   once and stops after the first iteration for which *until* is `true`. See
   [The iteration boundary](#the-iteration-boundary).

##### `<LoopVariableDefinition>`

A `<LoopVariableDefinition>` is the object:

```yaml
name: <Identifier>
type: <OutputVariableType>
initial: <FormatString> # @fmtstring
next: <FormatString> # @fmtstring
description: <Description> # @optional
# Constraint properties, @optional, as on <OutputVariableDefinition>.
```

Where:

1. *name* — The name by which the variable is read, as `Loop.<name>` and `RawLoop.<name>`. It may not be
   `Iteration` or `Param`, in any loop, so that `Loop.Param` always means a strand's parameters.
2. *type* — The variable's type, from the vocabulary of
   [RFC 0012 §`<OutputVariableDefinition>`](0012-step-output-variables.md#outputvariabledefinition), with the same
   mapping to expression types and the same constraint properties. `LIST[LIST[INT]]` is allowed.
3. *initial* — The value for iteration 0, as a format string whose target type is the expression type of *type*. A
   `null` result is an error. It may reference `Param.*` (except `PATH` and `LIST[PATH]` parameters), `RawParam.*`,
   `Job.Name`, `Job.EnvNames`, the `Steps.*` symbols of the loop's dependencies, and, in a loop with a
   *parameterSpace*, the strand's `Loop.Param.*` and `RawLoop.Param.*` (with a `PATH` parameter only through
   `RawLoop.Param.*`), so each strand can start from its own state. It may not reference `Loop.Iteration`, a loop
   variable through `Loop.*` or `RawLoop.*`, the body's Steps, `Step.Name`, `Task.*`, `Session.*`, or names bound by
   `let`.
4. *next* — The value for the following iteration, evaluated at each iteration boundary at which *until*, if
   present, did not end the loop, before *while* and the bound. So a `while` loop evaluates *next* at its final
   boundary too, and an error or constraint violation there fails the loop. Its target type and `null` rule are those
   of *initial*. It may reference everything *until* may.
5. *description* — For display only.
6. Constraint properties — Checked against every value the variable takes, from *initial* and from each *next*. A
   violation fails the loop.

A loop variable's value is converted to its type as a job output's value is (see
[RFC 0011 §`<JobOutputDefinition>`](0011-control-flow.md#joboutputdefinition) item 3), except that the target type is
not made optional, so a `null` result is an error. A `PATH` or `LIST[PATH]` variable's expressions read `PATH` values in
the submission path context, through `RawParam.*`, `RawOutput`, `TaskRawParam`, and `RawLoop.*`, so its value is in the
submission path context, and `Loop.<name>` maps it forward in the consuming Session.

##### `<LoopOutputVariableDefinition>`

A `<LoopOutputVariableDefinition>` is the object:

```yaml
name: <Identifier>
type: <OutputVariableType>
collect: <LoopOutputCollectMode>
value: <FormatString> # @fmtstring
description: <Description> # @optional
unit: <OutputVariableUnit> # @optional
# Constraint properties, @optional, as on <OutputVariableDefinition>.
```

```bnf
<LoopOutputCollectMode> ::= "LAST" | "APPEND"
```

Where:

1. *name* — The name by which the output is read, as `Steps.<LoopName>.Output.<name>`.
2. *type* — As on [RFC 0012 §`<OutputVariableDefinition>`](0012-step-output-variables.md#outputvariabledefinition),
   with the same mapping to expression types and constraint properties. `LIST[LIST[INT]]` is allowed.
3. *collect* — Required. How the values of the iterations become the output's value, which in a loop with a
   *parameterSpace* is one element of a list over the strands (see [Loop outputs](#loop-outputs) and
   [Strands](#strands)):
    * `LAST` — The value of the last iteration.
    * `APPEND` — The *type* must be a `LIST[...]` type. Each iteration supplies one element, and the value is the list
      of them in iteration order.
4. *value* — The iteration's value, as a format string evaluated at each iteration boundary. Its target type is the
   expression type of *type*, or under `APPEND` of its element type. A `null` result is an error. It may reference
   everything *until* may.
5. *description* and *unit* — For display, as on `<OutputVariableDefinition>`.
6. Constraint properties — Under `LAST`, checked against each iteration's value. Under `APPEND`, `item` constraints
   and `maxLength` are checked as each element is added, and `minLength` when *until* or *while* ends the loop, before
   it succeeds, including after zero iterations; `minLength` is not checked when the loop is skipped. A violation fails
   the loop. In a loop with a *parameterSpace*, every one of these applies to each strand's own value or list.

A `PATH` value, read through the `Raw` forms, is in the submission path context, as for a loop variable.

In a loop with a *parameterSpace*, a loop output may not have type `LIST[LIST[INT]]`, under either *collect* mode,
because collecting it over the strands would need a third level of list nesting; and if the loop has *while*, a loop
output may not have *collect* `LAST`, because a strand that runs zero iterations has no `LAST` value and a list can't
hold `null` (see [Design Choice 13](#13-a-loop-with-a-parameterspace-runs-one-strand-per-combination)).

#### Format strings

##### The `Loop.*` scope

> A modification to [`7.3.1. Value References`](https://github.com/OpenJobDescription/openjd-specifications/wiki/2023-09-Template-Schemas#731-value-references)

CONTROL_FLOW adds five value references for loops:

| Value | Type | Description |
|---|---|---|
| `Loop.<VarName>` | The expression type of the variable's *type* | The value of loop variable `<VarName>` for the current iteration. A `PATH` value has the consuming Session's path mapping rules applied. |
| `RawLoop.<VarName>` | As `Loop.<VarName>` | The same value with no path mapping applied: a `PATH` value in the submission path context. For other types, identical to `Loop.<VarName>`. |
| `Loop.Iteration` | `int` | The index of the current iteration, from 0. In a loop with a *parameterSpace*, of the current strand's iteration. |
| `Loop.Param.<ParamName>` | `int`, `float`, `string`, or `path`, for an `INT`, `FLOAT`, `STRING`, or `PATH` loop parameter | The value of loop parameter `<ParamName>` for the current strand. A `PATH` value has the consuming Session's path mapping rules applied. |
| `RawLoop.Param.<ParamName>` | As `Loop.Param.<ParamName>` | The same value with no path mapping applied. For other types, identical to `Loop.Param.<ParamName>`. |

In a loop with a *parameterSpace*, every `Loop.*` and `RawLoop.*` value is that of the strand the body Step instance or
the expression belongs to.

**Where available.** For loop `L`:

1. In a body Step of `L`, in the fields where [RFC 0011 §The `Steps.*` scope](0011-control-flow.md#the-steps-scope)
   *Where available* rule 3 allows `Steps.*`: its *enableIf*, *let*, *hostRequirements*, *parameterSpace* Task parameter
   `range`s and the other format strings of *parameterSpace* (not *combination*), *stepEnvironments* (any format string,
   and their *enableIf*), *script*, and, with `TASK_DEPENDENCIES`, the subspace ranges of its *dependencies*. There, the
   values are those of the iteration that the body Step instance belongs to.
2. In `L`'s *while*, where the values are those of the iteration about to start; and in `L`'s *until*, *next*, and
   loop output *value*s, where the values are those of the iteration that just finished. See
   [The iteration boundary](#the-iteration-boundary).
3. `Loop.Param.*` and `RawLoop.Param.*`, in a loop with a *parameterSpace*, also in each of `L`'s *initial*s. No other
   `Loop.*` or `RawLoop.*` value is available there.
4. Nowhere else: not in `L`'s *enableIf*, *maxIterations*, or *parameterSpace*, nor in its *initial*s except as rule 3
   says; not in another loop or its body; not in a top-level Step, a job output, a Job Environment, or an Environment
   Template; and not in an `environment:` entry of a body Step's *dependencies*, directly or through a *let* binding
   (see [RFC 0011 §`<Environment>`](0011-control-flow.md#environment) item 2).

A `Loop.<VarName>` whose type is or contains `path`, and a `Loop.Param.<ParamName>` of a `PATH` loop parameter, are
available only in format strings resolved on the worker host, as a `PATH` `Param.*` is. Format strings and expression
fields resolved earlier, including all of `L`'s own expressions and every materialization expression of a body Step,
use `RawLoop.<VarName>` and `RawLoop.Param.<ParamName>` instead.

`<VarName>` must name a variable of `L`. `<ParamName>` must name a Task parameter of `L`'s *parameterSpace*; in a loop
without one, `Loop.Param.*` and `RawLoop.Param.*` are errors.

**Concreteness.** At template validation every `Loop.*` and `RawLoop.*` symbol is an `unresolved` value of its type.
`Loop.Param.*` and `RawLoop.Param.*` are concrete for a strand once the loop's *parameterSpace* has been evaluated. For
a body Step instance, every `Loop.*` symbol is concrete from the start of its iteration, so a body Step's group whose
other inputs are concrete then is evaluated when the iteration starts (see [Iterations](#iterations)). For the loop's
*while*, the values of the iteration about to start are concrete once every *initial* (for iteration 0) or every *next*
(for a later iteration) has been evaluated.

##### `Steps.*` in and around a loop

> A modification to [RFC 0011 §The `Steps.*` scope](0011-control-flow.md#the-steps-scope)

RFC 0011's rules for where a `Steps.<StepName>.*` symbol is available apply to top-level Steps unchanged, with these
additions and exceptions:

1. **In a body Step `S` of loop `L`**, rule 1 of *Where available* is replaced: the symbol is available if
   `<StepName>` is a body Step of `L` that `S` lists in its own `dependencies`, which reads that Step's instance in
   the same iteration, or a Step that `L` lists in its `dependencies`, which reads the same value in every
   iteration and every strand. Rules 2 and 3 apply as written.
2. **In `L`'s *enableIf*, *parameterSpace*, *while*, and every *initial***, the symbol is available if `L` lists
   `<StepName>` in its `dependencies`, except in the *parameterSpace*'s *combination*, where no `Steps.*` symbol is,
   as for a Step.
3. **In `L`'s *until*, *next*, and loop output *value*s**, the symbol is available if `L` lists `<StepName>` in its
   `dependencies`, or `<StepName>` is any body Step of `L`, with or without dependents, which reads its instance in
   the iteration that just finished. These are not materialization expressions of a Step, and are evaluated at the
   iteration boundary.
4. **A body Step is never available outside its loop**: not in a top-level Step, another loop or its body, or a job
   output. A loop is available as a producer to the Steps that list it in their `dependencies`, and to job outputs, as
   any Step is.
5. **A loop's symbols, and a body Step's `TaskFailed`.** `Steps.<L>.Output.<VarName>` and
   `Steps.<L>.RawOutput.<VarName>` name loop output `<VarName>`. `Steps.<L>.TaskParam.<ParamName>` and
   `Steps.<L>.TaskRawParam.<ParamName>` name loop parameter `<ParamName>` of a loop with a *parameterSpace*: one element
   per strand, in parameter-space iteration order, aligned with the outputs. For a loop without a *parameterSpace* they
   are not available: it has no loop parameters. `Steps.<L>.TaskFailed` is never available: a loop has no *onFailure*.
   A body Step's `TaskFailed`, when its *onFailure* is `CONTINUE`, is available wherever rules 1 and 3 make its
   `Output` available.

The types of a body Step's symbols are those RFC 0011 gives any Step's. The types of a loop's symbols, where `T` is
the expression type of a `LAST` output's *type* and `list[E]` that of an `APPEND` output's:

| Loop `L` | `LAST` output | `APPEND` output |
|---|---|---|
| has *until*, no *enableIf* | `T` | `list[E]` |
| has *while*, no *enableIf* | `T?`: `null` after zero iterations | `list[E]`: `[]` after zero iterations |
| has *enableIf* | `T?`: also `null` when skipped | `list[E]?`: `null` when skipped |

For a loop with a *parameterSpace*, each output is a list over the strands, and `U` is the expression type of loop
parameter `<ParamName>`, as for a Step's Task parameter:

| Loop `L` with a *parameterSpace* | `LAST` output | `APPEND` output | `TaskParam.<ParamName>` |
|---|---|---|---|
| has *until*, no *enableIf* | `list[T]` | `list[list[E]]` | `list[U]` |
| has *while*, no *enableIf* | (validation error) | `list[list[E]]`: `[]` for a strand with zero iterations | `list[U]` |
| has *until* and *enableIf* | `list[T]?`: `null` when skipped | `list[list[E]]?`: `null` when skipped | `list[U]?` |
| has *while* and *enableIf* | (validation error) | `list[list[E]]?` | `list[U]?` |

A loop's `Output` and `RawOutput` symbols become concrete when the loop is terminal and has not failed: `SUCCEEDED`,
with the collected values, or `SKIPPED`, with `null`. Its `TaskParam` and `TaskRawParam` symbols become concrete once
its *parameterSpace* has been evaluated, or when it is `SKIPPED`, with `null`, as a Step's do once its Tasks are known
(see [RFC 0011 §The `Steps.*` scope](0011-control-flow.md#the-steps-scope)); that can be at Job creation. A `PATH`
loop parameter's `TaskParam` is available only in format strings resolved on the worker host, and `TaskRawParam`
elsewhere, as for a Step. A body Step instance's symbols become concrete as RFC 0011
says for any Step, within its iteration.

##### Template processing stages

> A modification to [`7.4. Template Processing Stages`](https://github.com/OpenJobDescription/openjd-specifications/wiki/2023-09-Template-Schemas#74-template-processing-stages)

| Stage | When | Known Values | Unknown Values | What Happens |
|---|---|---|---|---|
| **Template validation** | as today | as today | as today, and `Loop.*`, `RawLoop.*` | Every rule of [Validation](#validation) is checked, with `Loop.*` and `RawLoop.*` as `unresolved` values of their types. |
| **Job creation** | as today | as RFC 0011, except a body Step's `Step.Name` (other than in the evaluation once for the Job of its Step Environments' *enableIf*) and format string values; for the loop's first *while*, once every *initial* of the loop is evaluated at this stage, `Loop.*` other than a value whose type is or contains `path`, and `RawLoop.*`, for iteration 0 | as RFC 0011, and every body Step's values other than its `Step.Name` in the evaluation once for the Job of its Step Environments' *enableIf*, every `Loop.*` value whose type is or contains `path`, and every other `Loop.*` and `RawLoop.*` value | A loop is a Step for RFC 0011's Job creation rules: its *enableIf* and groups whose inputs are concrete are evaluated (see [Loop binding](#loop-binding)). Nothing of a body Step is evaluated (RFC 0010's Job-level work, such as resolving the names of its `environment:` entries that name no Job Environment against the attached Environments, and the evaluation once for the Job of its Step Environments' *enableIf*, is still done; see [RFC 0011 §`<Environment>`](0011-control-flow.md#environment) item 3), and the `minLength` check of the loop's `APPEND` outputs is never part of Job creation. |
| **Step input binding** | as RFC 0011, for a loop and for each body Step instance | as RFC 0011; for a body Step instance, `Loop.*` other than a value whose type is or contains `path`, and `RawLoop.*`; for the loop's first *while*, the same for iteration 0 | as RFC 0011, and every `Loop.*` value whose type is or contains `path`, and every other `Loop.*` and `RawLoop.*` value | As RFC 0011. A body Step instance is bound within its iteration. |
| **Iteration start** (new, `CONTROL_FLOW` only) | When a loop starts iteration `N` | As at Job creation; `Step.Name` of each body Step and the value of each of its format strings not annotated `@fmtstring[host]` once it is resolved, `Loop.*` other than a value whose type is or contains `path`, and `RawLoop.*`, for `N`, the `Steps.*` of the loop's dependencies other than the `Output` and `TaskParam` forms of a value whose type is or contains `path`, the `Steps.*` values of the iteration's body Step instances that are concrete, other than the `Output` and `TaskParam` forms of a value whose type is or contains `path`, `Job.EnvNames`, and, once a body Step instance's Environment selection is made, its effective values (`Env.RawParam.*`, and `Env.Param.*` other than PATH and LIST[PATH]) | the body Step instances' `Steps.*` values that are not yet concrete, `Task.*`, `Session.*`, `Env.File.*`; `Env.Param.*` of PATH and LIST[PATH] type; the effective values of a Step or body Step instance whose Environment selection is not yet made; every other `Steps.*`, `Loop.*`, and `RawLoop.*` value not known at Job creation; the value of each format string annotated `@fmtstring[host]` that contains a `{{ }}` expression; the Worker Host and its path mapping rules; `Param.*` of PATH and LIST[PATH] type, the `Output` and `TaskParam` forms of every `Steps.*` value whose type is or contains `path`, and every `Loop.*` value whose type is or contains `path`, which only format strings resolved on the worker host read | An instance of every body Step is created; each instance's groups whose inputs are concrete are evaluated. See [Iterations](#iterations). |
| **Iteration boundary** (new, `CONTROL_FLOW` only) | When every body Step instance of iteration `N` has succeeded or been skipped | Every document of the submission, `Param.*` other than PATH and LIST[PATH], `RawParam.*`, `Job.Name`, `Job.EnvNames`, the value of each format string not annotated `@fmtstring[host]` once it is resolved, `Loop.*` other than a value whose type is or contains `path`, and `RawLoop.*`, for `N` (for *while*, for `N + 1`), the `Steps.*` of the loop's dependencies and of every body Step instance of `N`, other than the `Output` and `TaskParam` forms of a value whose type is or contains `path` | `Step.Name`, `Task.*`, `Session.*`, and every `Env.*` value; every other `Steps.*`, `Loop.*`, and `RawLoop.*` value; the Worker Host and its path mapping rules; the value of each format string annotated `@fmtstring[host]` that contains a `{{ }}` expression; `Param.*` of PATH and LIST[PATH] type, the `Output` and `TaskParam` forms of every `Steps.*` value whose type is or contains `path`, and every `Loop.*` value whose type is or contains `path`, which only format strings resolved on the worker host read | Loop outputs, then *until*, then *next*, then *while*, then the bound. See [The iteration boundary](#the-iteration-boundary). |
| **Job output evaluation** | as RFC 0011 | as RFC 0011 | as RFC 0011, and every `Loop.*` and `RawLoop.*` value | A job output may read a loop's `Steps.*` symbols, and not a body Step's. |
| **Task execution** | as today | as RFC 0011, and for a body Step instance, `Loop.*`, `RawLoop.*`, and the `Steps.*` of the loop's dependencies | *(none)* | As RFC 0011. |

In a loop with a *parameterSpace*, its strand enumeration group is one of the loop's groups at Job creation and step
input binding, evaluated as a Step's Task enumeration group is, and what the Job creation and step input binding rows
say of its start group and first *while*, and the iteration start and iteration boundary rows, apply to each strand.
Wherever a row lists `Loop.*` or `RawLoop.*` values as known for an iteration or for the first *while*, the strand's
`Loop.Param.*` (other than a `PATH` parameter's) and `RawLoop.Param.*` are known with them, and they are also known to
the strand's *initial*s; a `PATH` parameter's `Loop.Param.*` is known only at Task execution, as a `PATH` `Loop.*` value
is.

### Running a loop

#### Loop binding

A loop is bound by RFC 0011's rules for a Step (see
[RFC 0011 §Step input binding](0011-control-flow.md#step-input-binding)), with these materialization groups, in this
order:

1. **Enablement:** *enableIf*.
2. **Bound:** *maxIterations*. It references no `Steps.*` symbol, so its inputs are those of the enablement group. A
   scheduler MUST evaluate it as soon as *enableIf* is decided `true`, before any other group of the loop. A value
   outside 1 to 1,000 is an error.
3. **Strand enumeration**, for a loop with a *parameterSpace*: the *parameterSpace*, evaluated as a Step's Task
   enumeration group is ([RFC 0011 §How a Step is bound](0011-control-flow.md#how-a-step-is-bound)), with the same
   checks of its ranges, and a scheduler's limit on strands ([Limits](#limits) item 6) in place of its limits on Tasks:
   a strand is not a Task, and adds nothing to a Task count. Once it has evaluated, the strands are
   known, each with its loop parameter values, and `Steps.<L>.TaskParam.*` is concrete.
4. **Start:** each variable's *initial*, in declaration order, then, if the loop has *while*, *while* for iteration 0
   with `Loop.Iteration` 0 and the initial values. Each *initial* value is converted and checked against its
   variable's type and constraints, and *while* evaluates to `true` or `false`. In a loop with a *parameterSpace*, the
   start group is evaluated once for each strand, in parameter-space iteration order, with `Loop.Param.*` and
   `RawLoop.Param.*` holding that strand's values, and its inputs include strand enumeration's result, so it is
   evaluated only after that group.

An error in any group, for any strand, fails the loop at once, or fails Job creation if the group is evaluated then, as
for a Step. If the strands were known before the error, they stay known, and `Steps.<L>.TaskParam.*` stays concrete
([RFC 0011 §How a Step is bound](0011-control-flow.md#how-a-step-is-bound) item 3). A loop is bound when *enableIf* is
`true` and every group has evaluated, for every strand, and then is `READY`. A bound loop whose first *while* is `false`
has zero iterations. The `minLength` check of its `APPEND` loop outputs is not a materialization group and is never part
of Job creation: it runs when the loop would succeed, which for a zero-iteration loop is once its own dependencies are
satisfied, as a Step with zero Tasks succeeds then under [RFC 0011 §Step states](0011-control-flow.md#step-states). It
runs then even where everything it depends on is known at template validation or Job creation, in place of RFC 0010's
Template Schemas §7.4 sentence that a check is made at the first stage at which everything it depends on is known. The
`minLength` of each `APPEND` loop output is checked against `[]`, and if every one holds the loop succeeds; a violation
fails the loop. Any other bound loop starts iteration 0 when its dependencies are satisfied, and is `RUNNING` until it
succeeds or fails. In a loop with a *parameterSpace*, each of these applies to each strand (see [Strands](#strands)),
and a loop with zero strands succeeds once its dependencies are satisfied.

#### Iterations

When a loop starts iteration `N`:

1. Every `Loop.*` and `RawLoop.*` symbol takes its value for iteration `N`: each variable's value from *initial* (for
   `N = 0`) or from the last boundary's *next*, and `Loop.Iteration` is `N`.
2. An instance of every body Step is created. Each instance is a Step for every rule of RFC 0011 and RFC 0012: it has
   the states of a Step, is bound progressively, has its own Tasks and outputs, and its *enableIf*, when present, is
   decided first. An instance's Environment selection is made once its *enableIf* is absent or decided `true`, as [RFC
   0011 §`<Environment>`](0011-control-flow.md#environment) item 3 says, and has the same result in every iteration and
   every strand, because it reads no `Loop.*` or `Steps.*` symbol and the instance's `Step.Name` is the body Step's
   `name` in every iteration (see [Terminology](#terminology)). An instance's `dependencies` are the instances of the
   same iteration of the body Steps it names, and are satisfied as RFC 0011 says. An instance with no dependencies is
   gated only by its own binding.
3. Each instance's groups whose inputs are concrete at the start of the iteration MUST be evaluated then, as a
   Step's groups whose inputs are concrete at Job creation are. An error in one fails the instance, and so the loop,
   finally (see [Failure](#failure)).
4. Iteration `N` is complete when every instance of it is `SUCCEEDED` or `SKIPPED`, including an instance of a body
   Step whose *onFailure* is `CONTINUE` that succeeded with failed Tasks. The loop then evaluates the iteration
   boundary. A re-run of a Task that has already succeeded leaves its instance `SUCCEEDED` here, so the
   boundary does not wait for it (see
   [RFC 0012 §Retries and re-runs](0012-step-output-variables.md#retries-and-re-runs)). Likewise, a retry of a Task
   whose failure was caught, in an instance that has succeeded, leaves the instance `SUCCEEDED`, so the boundary does
   not wait for it; if the boundary reads that body Step's `TaskFailed`, `Output`, or `RawOutput`, the failure is
   consumed (see [Retries and re-runs](#retries-and-re-runs)).

No instance of iteration `N + 1` is created, and no Task of it runs, before the boundary of iteration `N` has decided
to continue. Iterations never overlap. In a loop with a *parameterSpace*, all of this holds for each strand on its own:
`N` is the strand's iteration, and the iterations of two strands may overlap (see [Strands](#strands)).

A scheduler identifies a body Step instance by its loop, its strand, its iteration index, and its body Step's name, and
its Tasks by that instance and their Task parameters, as for any Step. A scheduler or tool that shows a loop SHOULD show
each iteration with its index, the values of the loop variables it ran with, its body Step instances with their states
and Tasks, and the loop outputs evaluated at its boundary, and SHOULD show for the loop as a whole the iteration in
progress, the number of iterations completed, and *maxIterations*; for a loop with a *parameterSpace*, it SHOULD show
these for each strand, with the strand's parameter values, and the number of strands running and ended. A loop's Task
count is not known until the loop ends; a scheduler reports it as not yet known, with the Tasks of the iterations so
far.

#### The iteration boundary

When iteration `N` is complete, the loop evaluates, in this order, with `Loop.*` holding the values of iteration `N`
and `Loop.Iteration` equal to `N` unless stated:

1. **Loop outputs.** Each loop output's *value*, converted and checked against its type and constraints, and recorded
   as iteration `N`'s value (see [Loop outputs](#loop-outputs)).
2. ***until***, if the loop has it. If it is `true`, the loop ends here; no *next* is evaluated. Then the
   `minLength` of each `APPEND` loop output is checked, and if every one holds the loop succeeds with `N + 1`
   iterations.
3. ***next*** of every variable. Every *next* reads the values of iteration `N`, not another variable's new value.
   Each result is converted and checked against its variable's type and constraints. The results are the values for
   iteration `N + 1`.
4. ***while***, if the loop has it, with `Loop.*` holding the new values and `Loop.Iteration` equal to `N + 1`. If it
   is `false`, the loop ends here. Then the `minLength` of each `APPEND` loop output is checked, and if every one
   holds the loop succeeds with `N + 1` iterations.
5. **The bound.** If `N + 1` equals *maxIterations*, the loop fails, with a message that names *maxIterations* and its
   value. Otherwise the loop starts iteration `N + 1`.

If an evaluation or check in steps 1 to 4 fails, including a `fail(...)` call, a `null` result, a value that does not
convert, and a violated constraint, the loop fails at once, with a message that names the field, the expression, the
iteration, and the problem. No later step is evaluated.

In a loop with a *parameterSpace*, the boundary is evaluated for each strand when that strand's iteration is complete,
with that strand's values, and reads only the body Step instances of that strand's iteration. "The loop ends" and
"the loop succeeds" in steps 2 and 4 mean that the strand ends and has passed its `minLength` checks; step 5 fails
the loop when the strand reaches *maxIterations*; a message names the strand's parameter values too.

#### Loop outputs

A loop's outputs are evaluated at each iteration boundary, and collected by their *collect* mode:

| *collect* | Value after `n` iterations | After zero iterations | When the loop is `SKIPPED` |
|---|---|---|---|
| `LAST` | The value of iteration `n - 1` | `null` | `null` |
| `APPEND` | The list of the values of iterations `0` to `n - 1`, in order | `[]` | `null` |

In a loop with a *parameterSpace*, each strand's values are collected as the table says, and the output is the list of
the strands' values in parameter-space iteration order. A loop with zero strands has `[]` for every output.

The outputs are committed, and the loop's `Output` and `RawOutput` symbols become concrete, when the loop succeeds or
is skipped. A scheduler SHOULD show each iteration's values as they are evaluated, and MAY show a running loop's
outputs so far, marked as not yet committed, as it may a running Task's values under
[RFC 0012 §Committing values](0012-step-output-variables.md#committing-values). A loop that fails commits no outputs.
Loop outputs are stored and displayed, so they are not redacted and MUST NOT be used to pass secrets. The same holds
for loop variables.

#### Strands

A loop with a *parameterSpace* runs one **strand** for each combination of its space, in place of the one sequence of
iterations of a loop without one. A strand is the loop of [Loop binding](#loop-binding), [Iterations](#iterations),
and [The iteration boundary](#the-iteration-boundary), run on its own:

1. **Its own state.** Each strand has its own loop parameter values, read as `Loop.Param.*` and `RawLoop.Param.*`, its
   own `Loop.Iteration`, counted from 0, its own loop variable values, from its own *initial*s and *next*s, and its own
   values of each loop output. Its *while* and *until* are evaluated with its own values. *maxIterations* is one value
   for the loop, and bounds each strand.
2. **Independent.** A strand reads nothing of another: its body Step instances read the body Step instances of their
   own strand and iteration and the loop's dependencies, and its boundary reads the instances of its own iteration.
   Once the loop is bound, which needs the start group of every strand ([Loop binding](#loop-binding)), and its
   dependencies are satisfied, each strand that has iterations may start its iteration 0, and no strand
   waits for another. A scheduler MAY start and run strands in any order and at any pace, and need not start them all
   at once. A strand has **started** once the body Step instances of its iteration 0 have been created.
3. **Zero iterations.** A strand of a `while` loop whose first *while* is `false` has zero iterations, which is known
   once the loop is bound. It ends when the loop's dependencies are satisfied, whatever the pace of the other strands,
   and the `minLength` of each `APPEND` loop output is then checked against `[]` for it; a violation fails the loop,
   finally. It contributes `[]` to each `APPEND` output.
4. **Ending.** A strand ends when its *until* is `true` or its *while* is `false`, and then checks the `minLength` of
   each `APPEND` loop output against its own list. The loop succeeds when every strand has ended and passed those
   checks, and its outputs are then committed as lists over the strands ([Loop outputs](#loop-outputs)).
5. **Zero strands.** A loop whose *parameterSpace* is empty has zero strands. It succeeds once its own dependencies are
   satisfied, as a Step with zero Tasks does ([RFC 0011 Design Choice
   6](0011-control-flow.md#6-an-empty-computed-parameter-space-is-a-zero-task-success)), with `[]` for every output and
   for `TaskParam`, and no `minLength` is checked, since `minLength` applies to a strand's list.
6. **Enablement.** The loop's *enableIf* is decided once, before strand enumeration. If it is `false` the loop is
   `SKIPPED`: its *parameterSpace* is not evaluated, no strand exists, and every `Steps.<L>.*` symbol, `TaskParam`
   included, is `null`. A template enables only some strands by leaving the others out of the space; a body Step's own
   *enableIf* may read `Loop.Param.*`, to run in some strands and not others.
7. **Failure.** A failure in any strand is a failure of the loop, under the rules of [Failure](#failure), which says
   what the other strands do.

The scheduler's view of a loop with three strands, whose body is one Step `Act` and whose strands run 1, 3, and 2
iterations:

```
ActLoop      READY ─► RUNNING (3 strands) ─────────────────────────────────────────────► SUCCEEDED
  [I=0] [0] Act ─► SUCCEEDED                                      strand 0 ends after 1 iteration
  [I=1] [0] Act ─► SUCCEEDED ─► [1] Act ─► SUCCEEDED ─► [2] Act ─► SUCCEEDED
  [I=2] [0] Act ─► SUCCEEDED ─► [1] Act ─► SUCCEEDED
```

A `LAST` output of `Loop.Iteration` is then `[0, 2, 1]`, and an `APPEND` output of it `[[0], [0, 1, 2], [0, 1]]`.

#### Failure

* A body Step instance of the iteration in progress that fails, because an attempt of one of its Tasks that has not yet
  succeeded fails or one of its groups fails to evaluate, fails the loop at once. No further iteration starts, and the
  loop does not satisfy the `dependsOn` of the Steps that depend on it, as a failed Step does not. Other instances of
  the same iteration that do not depend on the failed one may still run, as independent Steps of a Job may today after a
  Step fails. The exception is an instance of a body Step whose *onFailure* is `CONTINUE`: a failed attempt of one of
  its Tasks, final or not, fails neither the instance nor the loop ([RFC 0011 §Continuing after Task
  failures](0011-control-flow.md#continuing-after-task-failures-onfailure)). Once each of its Tasks has succeeded or
  failed finally, the instance is `SUCCEEDED`, and the iteration's boundary can read its `TaskFailed`, as in `until:
  "not any(Steps.Render.TaskFailed)"`. Its `Output` is `null` if any of its Tasks failed finally. A boundary expression
  that then evaluates to `null`, such as a loop output *value* that passes the output through, fails the loop finally
  (see [The iteration boundary](#the-iteration-boundary)), and so does one that fails on `null`, such as arithmetic or a
  reduction over it. Such an expression guards with `TaskFailed` or `or`, as any reader of a `T?` symbol does. A group
  of such an instance that fails to evaluate still fails the loop, and a canceled Task still keeps the instance from
  succeeding while it stays canceled, so the iteration doesn't complete until a retry or requeue of it succeeds or fails
  finally, as [RFC 0011 §Continuing after Task failures](0011-control-flow.md#continuing-after-task-failures-onfailure)
  item 2 says; under that item, if a user individually cancels a retry of a Task whose failure was already caught, or
  any retry is canceled once the instance has succeeded, the retry counts as a failed retry, not a canceled Task.
* An error in one of the loop's own groups (*enableIf*, *maxIterations*, *parameterSpace*, an *initial*, or the first
  *while*) fails the loop at once, or fails Job creation if the group is evaluated then (see [Loop
  binding](#loop-binding)).
* Exceeding a limit of [Limits](#limits) item 2, 4, or 6 fails the loop; for item 4 or 6 checked at Job creation, it
  fails Job creation.
* An error at the iteration boundary fails the loop at once (see
  [The iteration boundary](#the-iteration-boundary)).
* Reaching the bound fails the loop (step 5 of the boundary).
* A loop whose dependency fails, or can never run, never runs, as a Step behind a failed dependency never does.

**Recovery.** Only a failure of the Tasks of a body Step instance of the iteration in progress is recoverable, in the
same way as any Step's failure under RFC 0011 and RFC 0012: a scheduler that lets a failed Task be retried or requeued
may do so for the Tasks of a failed instance of that iteration. A loop whose failure is recoverable is `FAILED` until
every failed body Step instance of the iteration in progress has succeeded after a retry or requeue of its Tasks; it
then returns to `RUNNING`, and the iteration continues to its boundary. Until then the Steps that depend on the loop are
blocked, exactly as for a failed Step, and a job output that reads its `Output` or `RawOutput` is not evaluated, while
one that reads only its `TaskParam` and `TaskRawParam` is, since its strands are known (see [RFC 0011 §Job
outputs](0011-control-flow.md#job-outputs) item 4).

A re-run of a body Task that has already succeeded, in any iteration or after the loop has ended, leaves the Task, and
so its instance, `SUCCEEDED` (see
[RFC 0012 §Retries and re-runs](0012-step-output-variables.md#retries-and-re-runs)), so it never fails the loop or
changes its state, its loop variables, or its loop outputs. Only a failed attempt of a Task that has not yet
succeeded counts as a failure of a body Step instance, and not even that for a body Step whose *onFailure* is
`CONTINUE`, whose failed attempts fail neither the instance nor the loop.

Every other failure of a loop is final: the loop is `FAILED` and cannot return to `RUNNING`. These are a group of a body
Step instance that fails to evaluate; a group of the loop itself that fails to evaluate; exceeding a limit of
[Limits](#limits), including an instance whose Tasks would take the loop over a Task limit; any failure at the iteration
boundary (an error in *while*, *until*, *next*, or a loop output *value*, or a violated loop variable or loop output
constraint); a violated `minLength` when the loop ends, including after zero iterations; and reaching the bound. Once
any final failure occurs, the loop cannot return to `RUNNING`, even if a failed Task of the iteration in progress is
later retried or requeued and succeeds.

**Strands.** In a loop with a *parameterSpace*, the rules above apply to each strand, and a strand's failure is a
failure of the loop: the loop is `FAILED`, and the Steps that depend on it are blocked, whichever strand failed. Between
strands:

* A recoverable failure in a strand, a failure of the Tasks of a body Step instance of that strand's iteration in
  progress, stops that strand from starting another iteration, and the other strands go on: they finish their
  iterations in progress and start further ones, including the iteration 0 of a strand that has not started. A
  scheduler MAY instead hold them, starting no further iteration of any strand until the failed strand recovers. The
  loop's outcome and outputs are the same either way, apart from whether a later re-run or retry is rejected because
  its output was consumed, on which an eager and a lazy scheduler may already disagree ([RFC 0012 §Retries and
  re-runs](0012-step-output-variables.md#retries-and-re-runs)). So a `FAILED` loop may go on creating body Step
  instances and Tasks for its other strands. The loop returns to `RUNNING` once every failed body Step instance of every
  strand has succeeded after a retry or requeue of its Tasks, and each strand that recovers continues to its boundary.
* A final failure in any strand fails the loop finally, and no strand starts another iteration, including a strand
  that has not started ([Strands](#strands) item 2). Every body Step instance of an iteration that another strand has
  already started may still run, including one not yet dispatched because it waits on a body dependency, as the
  instances of an iteration that do not depend on a failed one may run. No strand's iteration boundary is evaluated
  after that, so no boundary expression consumes anything after it.
* A canceled Task of a body Step instance keeps that instance from succeeding while it stays canceled, so its strand's
  iteration does not complete, and the loop cannot succeed; the other strands are not affected.

#### Sessions

A body Step instance is a Step for the rules of Sessions: a Session holds the Step Environments of one Step, so a
Session that runs Tasks of two instances, of the same body Step in two iterations or two strands or of two body
Steps, exits the first instance's Step Environments and enters the second's. A scheduler MAY run instances of different
iterations or strands in one Session under those rules, keeping its Job Environments entered, but need not. By RFC 0010,
a Session runs a Step's Tasks only if it entered exactly that Step's Environments, with values equal to that Step's
effective values (RFC 0010's Template Schemas §3.2.2). By RFC 0011, the instances of one body Step always have the same
Job Environments, attached Environments, and values (see [RFC 0011 §`<Environment>`](0011-control-flow.md#environment)
items 2 and 7), in every strand as in every iteration, because an `environment:` entry may not read `Loop.Param.*`
either (see [The `Loop.*` scope](#the-loop-scope)). Their Step Environments may read `Loop.Param.*`, so two strands'
instances of one body Step may enter different Step Environments, as two iterations' may.

#### Retries and re-runs

[RFC 0012 §Retries and re-runs](0012-step-output-variables.md#retries-and-re-runs) applies to every Task of a body Step
instance, and a loop's own materialization groups (its *enableIf*, *parameterSpace*, *initial*s, and first *while*,
see [Loop binding](#loop-binding)) consume as any Step's groups do, with one addition to when an output is **consumed**:
any `Steps.*` output, of a body Step instance or of one of the loop's dependencies, that a loop's *while*, *until*,
*next*,
*initial*, or loop output *value* references, as found by symbol collection, is consumed once that expression has been
evaluated (for a body Step instance, an expression of that instance's iteration), consistent with [RFC 0012 §Retries and
re-runs](0012-step-output-variables.md#retries-and-re-runs). So a re-run of a Task of a completed iteration, after the
loop has gone past its boundary, that succeeds with different values for a consumed output fails under rule 3, because
the next iteration was built from them. In the same way, a caught failure of a Task of a body Step instance, where the
Step's *onFailure* is `CONTINUE`, is consumed once such an expression of that instance's iteration that references the
Step's `TaskFailed`, `Output`, or `RawOutput` has been evaluated, and a caught failure of a Task of a Step the loop
depends on is consumed once any such expression that references that Step's `TaskFailed`, `Output`, or `RawOutput` has
been evaluated. In either case, a retry of the Task that succeeds afterward is reported as failed, under RFC 0012's rule
for a retry of a caught failure. A loop starts no Task of its own: a body Step instance that starts a Task consumes only
what that instance references, and a `Steps.*` symbol that only the loop's own expressions reference is consumed only
when one of them is evaluated. In a loop with a *parameterSpace*, its strand enumeration group consumes as a Step's Task
enumeration group does, and each of these expressions is that of one strand: an output of a body Step instance is
consumed by an expression of the same strand and iteration. Loop parameter values are not outputs, and are fixed once
strand enumeration has evaluated. Loop variables and loop outputs are never re-evaluated, and an iteration of any strand
is never run again. A failed attempt of a Task of the iteration in progress that has not yet succeeded may be retried as
any Task's may, and the loop recovers as [Failure](#failure) describes; for a body Step whose *onFailure* is `CONTINUE`
the loop has not failed, so there is nothing to recover. A re-run of a body Task that has already succeeded leaves its
instance `SUCCEEDED`, as RFC 0012 says, so it never fails the loop and the boundary does not wait for it (see
[Failure](#failure)).

#### Limits

1. *maxIterations* is at most 1,000. A scheduler MUST support every value from 1 to 1,000.
2. [RFC 0011 §Limits](0011-control-flow.md#limits) item 1, a scheduler's maximum number of Tasks per Step, applies to
   each body Step instance. A scheduler MAY also impose a maximum on the total number of Tasks of all instances of a
   loop, or on the number of body Step instances a loop creates. An instance whose materialized parameter space would
   take the loop over such a limit fails when its Task enumeration group is evaluated, and an iteration that would
   take it over the instance limit fails the loop when it would start; the message names the limit. In a loop with a
   *parameterSpace* these count the instances and Tasks of every strand, and which strand's instance or iteration takes
   the loop over the limit can depend on the order in which strands progress. RFC 0011's
   maximum total number of Tasks per Job counts the Tasks of every body Step instance of every iteration, and an
   instance whose materialized parameter space would take the Job over it fails in the same way. A loop has no
   Tasks of its own, so it adds nothing to a Task count. These failures are final (see [Failure](#failure)).
3. A loop and each of its body Steps count once each as a Step of the template, as a top-level Step does, wherever
   the base specification or a scheduler counts the Steps of a Job Template. Body Step instances are not Steps of the
   template, and the number of iterations does not change the count.
4. A scheduler MUST accept loop variable and loop output values totaling at least 1 MiB (1,048,576 bytes) per loop at
   any moment, and MAY accept more. In a loop with a *parameterSpace*, this holds per strand, counting each strand's own
   values in the same way, so a loop with `n` strands may hold `n` MiB, as RFC 0012's limit per Task attempt scales with
   a Step's Tasks; the total is checked for a strand at its binding and its boundaries. The size counted is that of the
   values the loop currently holds, each as its JSON serialization ([RFC 0011 §Limits](0011-control-flow.md#limits)):
   the current value of each loop variable (a value that *next* replaces stops counting), the current value of each
   `LAST` loop output (nothing before its first iteration's value), and each element of each `APPEND` loop output,
   counted on its own, so the brackets and separators of the list do not count. The total is checked after the *initial*
   values are evaluated, at loop binding (at Job creation if the start group is evaluated then, where exceeding the
   limit fails Job creation), and at each iteration boundary after step 1 (loop outputs) and after step 3 (*next*) of
   [The iteration boundary](#the-iteration-boundary). Exceeding its limit fails the loop.
5. Expressions in a loop are evaluated under EXPR's existing memory and operation limits.
6. A scheduler MAY impose a maximum number of strands per loop. A *parameterSpace* that exceeds it fails the loop,
   finally, when its strand enumeration group is evaluated, with a message that names the limit, or fails Job creation
   if that group is evaluated then. This specification sets no minimum, as it sets none for a Step's Tasks ([RFC 0011
   §Range length](0011-control-flow.md#range-length)). A scheduler's limit on the total size of a loop's values over all
   its strands, or on loop values over several loops or the whole Job, or any limit that counts loop values together
   with other values, MUST NOT, on account of the loop's values, fail the loop, anything in it, the Job, or Job
   creation, while each of its strands stays within item 4's 1 MiB, for any number of strands that this maximum admits
   (any number, if the scheduler has none). Such a scheduler bounds a loop's memory with this maximum. A strand that
   exceeds its own limit under item 4 still fails the loop. Limits on values computed from loop values still apply, and
   exceeding one fails what that limit says. A value that an expression or format string evaluates, including one that
   only reads a loop variable or loop output, is such a value, and exceeding a limit on it fails what evaluated it.
   These limits include EXPR's memory limit on an expression that reads them (item 5 and [RFC 0011
   §Limits](0011-control-flow.md#limits) item 2), the limit on job output values ([RFC 0011 §Job
   outputs](0011-control-flow.md#job-outputs) item 7), and another loop's limit on its own values (item 4). The loop's
   work is bounded by the number of strands times *maxIterations* times the Tasks of an iteration's body Step instances,
   and is known once the strands are.

#### Composition with other extensions

* **`TASK_CHUNKING`.** A body Step may be chunked. RFC 0012's rules for chunked Steps apply to each instance, so a
  chunk never spans strands or iterations. A loop's own *parameterSpace* may not have a `CHUNK[INT]` parameter.
* **`TASK_DEPENDENCIES`.** A body Step's subspace dependencies may name only body Steps of the same loop, and select
  Tasks of their instances in the same strand and iteration; their subspace ranges may reference `Loop.*` and
  `RawLoop.*` (see [The `Loop.*` scope](#the-loop-scope)). A top-level Step may not have a subspace dependency on a
  loop, which has no Tasks, and a loop's own `dependencies` must be whole-Step dependencies. Dependencies between
  iterations are Future Work.
* **`WRAP_ACTIONS`** and other extensions that change how a Step's Actions run apply to body Step instances as to any
  Step.

### Modifications to How Jobs Are Run

> A modification to [How Jobs Are Run](https://github.com/OpenJobDescription/openjd-specifications/wiki/How-Jobs-Are-Run)

Add a section, *Step Loops*: a loop runs its body Steps once per iteration, one iteration after another; each iteration
has its own instance of every body Step, with its own Tasks; at the end of each iteration the scheduler evaluates the
loop's outputs and decides, from `until` or `while`, whether another iteration runs, where `while` is checked before
each iteration and `until` after it, each written as an expression without `{{ }}`, as `enableIf` is; a loop that would
exceed `maxIterations` fails; and a failure of a body Step instance of the iteration in progress fails the loop, where a
failed attempt of a Task, final or not, of a body Step whose *onFailure* is `CONTINUE` does not fail its instance. Only
a failure of the Tasks of a body Step instance of the iteration in progress can be recovered, by a retry or requeue of
those Tasks. A loop with a `parameterSpace` runs one strand of iterations per combination, each with its own
`Loop.Param.*` values, iterations, loop variables, and condition, independently of the others; its outputs are lists
over the strands, and a failure in any strand fails the loop. The section points to Template Schemas §3.8.5, the wiki's
text of [Running a loop](#running-a-loop), for which failures are final, when each check of a loop is made, when a
loop's expressions consume Step outputs and caught failures, what a re-run during or after a loop changes, how Sessions
run a loop's Step instances, how a loop is shown, and a loop's limits, rather than listing them.

### Validation

Every rule this RFC adds, and when it is checked, in the form of
[RFC 0011 §Validation](0011-control-flow.md#validation).

**At template validation** (by the model library, before submission):

1. A `<StepLoop>` has *name* and *loop*, and only the properties of [`<StepLoop>`](#steploop); its *loop* has *steps*
   and *maxIterations*, and exactly one of *while* and *until*. Its *parameterSpace*, if present, is valid as a Step's
   is and has no `CHUNK[INT]` Task parameter.
2. A body is a non-empty list of `<StepTemplate>`s, none a `<StepLoop>`.
3. The names of all Steps of the template, top-level, loops, and body Steps, are distinct.
4. A top-level Step's `dependencies` name only top-level Steps; a body Step's name only Steps of the same body; each
   body's dependency graph is acyclic, as is the top-level graph. A loop's `dependencies` have no `environment:` entry.
5. *variables*: 1 to 32 elements with unique `<Identifier>` names other than `Iteration` and `Param`; types are
   `<OutputVariableType>`s; constraint properties are valid for the type.
6. *outputVariables* of a loop: 1 to 32 elements with unique `<Identifier>` names; *collect* is present and is `LAST`
   or `APPEND`, and `APPEND` only with a `LIST[...]` type; *value* is present; types, constraint properties, and
   *unit* as for RFC 0012's *outputVariables*. In a loop with a *parameterSpace*, no output has type
   `LIST[LIST[INT]]`, and, if the loop has *while*, none has *collect* `LAST`.
7. *maxIterations*: an integer from 1 to 1,000, or a format string that references only `Param.*` (except `PATH` and
   `LIST[PATH]` parameters), `RawParam.*`, `Job.Name`, and `Job.EnvNames`, and has type `int`.
8. `Loop.*` and `RawLoop.*` appear only where [The `Loop.*` scope](#the-loop-scope) allows, a `Loop.*` names a declared
   variable, `Iteration`, or, as `Loop.Param.<ParamName>`, a Task parameter of the loop's *parameterSpace*, and a
   `RawLoop.*` a declared variable or such a parameter; `Loop.Param.*` and `RawLoop.Param.*` appear only in a loop with
   a *parameterSpace*; and a `Loop.*` whose type is or contains `path` appears only in format strings resolved on the
   worker host.
9. `Steps.*` symbols in a loop's expressions and in its body Steps name only the Steps that
   [`Steps.*` in and around a loop](#steps-in-and-around-a-loop) allows; no top-level Step or job output names a body
   Step; `Steps.<L>.*` of a loop `L` names a declared loop output, or, for a loop with a *parameterSpace*, a
   `TaskParam` or `TaskRawParam` of one of its loop parameters, and is never `TaskFailed`. A loop's *parameterSpace*
   names only the loop's dependencies, and its *combination* none. A `<StepLoop>` has no *onFailure*.
10. Every expression type-checks with `Loop.*` and `RawLoop.*` as `unresolved` values of their types, except that a
    value that Job creation may not evaluate is checked as [RFC 0011 §`<Environment>`](0011-control-flow.md#environment)
    item 3 says. The loop's *enableIf*, *while*, and *until* are expression fields of type `bool`, each checked as a
    Step's *enableIf* is ([RFC 0011 §Validation](0011-control-flow.md#validation) item 6; RFC 0010's Template Schemas
    §7.6 rules 1, 2, and 4): a value written as a format string, such as `"{{Loop.Iteration < 3}}"`, is an error, and so
    is a static type that does not fit `bool` or `bool?`, such as `string`. Each *initial* and *next* has its variable's
    type, and each loop output *value* has its output's type, or under `APPEND` its element type.
11. Template validation reports an error that it can compute in a body Step's materialization expressions and in the
    loop's own expressions, whatever the loop's *enableIf*, *while*, and *until*, and whatever the body Step's
    *enableIf*, as [RFC 0011 §Validation](0011-control-flow.md#validation) item 10 says for a Step ([RFC 0011 Open
    Question 16](0011-control-flow.md#open-questions), answered). For the loop's own expressions, the inputs that would
    otherwise avoid such an error, under RFC 0010's Template Schemas §7.6 rule 6, also include those that end the loop
    before the expression is evaluated. With `FEATURE_BUNDLE_1`, a body Step's *timeout* of `"{{1 - 1}}"` is an error at
    template validation even in a loop whose *while* is `"Param.Run"`. The checks of RFC 0010 that depend on whether a
    Step runs or on which Environments its Sessions enter are made for a body Step before Job creation only as RFC 0011
    §Validation item 10 says, and a value that Job creation may not evaluate is checked as [RFC 0011
    §`<Environment>`](0011-control-flow.md#environment) item 3 says.

**At Job creation and loop binding** (by the scheduler): *maxIterations* evaluates to an integer from 1 to 1,000; a
loop's *parameterSpace* evaluates as a Step's does, under RFC 0011's rules for ranges, within a scheduler's limit on
strands ([Limits](#limits) item 6); every *initial*, for every strand, evaluates, converts, and satisfies its
variable's constraints; the first *while* evaluates to `true`
or `false`; and the size limit of [Limits](#limits) item 4 holds for the *initial* values. A failure fails the loop at
once, finally, or Job creation if the group is evaluated then.

**When a zero-iteration loop would succeed** (by the scheduler): when the first *while* is `false`, the `minLength` of
each `APPEND` loop output holds for `[]`. For a strand of a loop with a *parameterSpace*, this is checked for the
strand when the loop's dependencies are satisfied ([Strands](#strands) item 3). This check is not a materialization
group and is never part of Job creation, nor of template validation, even where everything it depends on is known there
(see [Loop binding](#loop-binding)); it runs once the loop's dependencies are satisfied, as a Step with zero Tasks
succeeds then under [RFC 0011 §Step states](0011-control-flow.md#step-states). A violation fails the loop, finally.

**At iteration start and body Step binding** (by the scheduler): every rule of RFC 0011 and RFC 0012 for each body Step
instance, and the limits of [Limits](#limits) item 2. Each is checked when its group is evaluated within the iteration,
even where everything it depends on is known at Job creation, as RFC 0011 §When groups are evaluated says. A failure
fails the loop; only a failure of an instance's Tasks is recoverable (see [Failure](#failure)).

**At the iteration boundary** (by the scheduler): each loop output *value* and *next* evaluates to a non-`null` value
that converts to its type and satisfies its constraints, *until* and *while* evaluate to `true` or `false`, the size
limit of [Limits](#limits) item 4 holds, the loop, or each strand, does not reach *maxIterations* while continuing, and,
when *until* or *while* ends the loop, the `minLength` of each `APPEND` loop output holds. A failure fails the loop,
finally.

**On re-run** (by the scheduler): the rules of [Retries and re-runs](#retries-and-re-runs).

## Prior Art

| System | Loop over | Condition | Carried state | Bound | Outputs after the loop |
|---|---|---|---|---|---|
| CWL (`cwltool:Loop`, proposed for v1.3) | One workflow step, which may run a sub-workflow | `loopWhen`, before each iteration; false before the first skips the step | `loop` maps step outputs to the next iteration's inputs | none | `outputMethod`: the last iteration's or all of them |
| Argo Workflows | A template that calls itself | `when` on the recursive call | the call's arguments | none; recursion depth | the last call's |
| AWS Step Functions | Any states, through a Choice that transitions back | Choice rules | the state JSON | the execution history limit | the state JSON |
| Nextflow (preview recursion) | A process or workflow, with `recurse` | `until` or `times` | the outputs of each iteration as the next inputs | `times` | the final outputs |
| Metaflow (recursion, 2.18) | One step whose switch chooses itself, also inside a `foreach`, where each split recurses on its own | the step's switch | the step's artifacts | none | the join after the `foreach` waits for every split |
| Apache Airflow, GitHub Actions, Tekton | none; their graphs are acyclic | | | | |

What this RFC takes from them:

* **Last or all** (CWL `outputMethod`). A loop output's `collect: LAST` and `APPEND` are CWL's two output methods,
  chosen per output.
* **A loop over a sub-graph** (CWL's step that runs a sub-workflow, Step Functions' transition back over several
  states, Argo's recursive template that contains a DAG). Every system that loops over more than one unit does it by
  repeating a contained group, never by allowing cycles between peers.
* **Explicit carried state** (CWL's `loop` mapping, Nextflow's iteration inputs, Argo's arguments). What passes
  between iterations is named.
* **A loop per item** (Metaflow's recursive step inside a `foreach`). A loop with a `parameterSpace` runs one
  independent strand per item, as each Metaflow split recurses without waiting for the others.

What this RFC does differently:

* **A required bound that fails the loop.** None of the surveyed systems requires one. Argo and Step Functions run
  into a resource limit instead, with an error far from the cause. OpenJD Jobs run on shared farms, where a runaway
  loop costs real hosts, and a declared bound lets a scheduler show the most work a Job can do.
* **`while` and `until`.** CWL's `loopWhen` is checked before each iteration, so a CWL loop that must run once needs
  its condition to be true initially; `until` states that directly.
* **Declared, typed loop outputs.** Steps after the loop read its outputs, not the body's, so the body is an internal
  detail of the loop, as a sub-workflow is in CWL.

## Implementation Impact

- **Python (openjd-model)** and **Rust (openjd-rs)**: The `<StepLoop>` (with its optional `parameterSpace`),
  `<LoopDefinition>`, `<LoopVariableDefinition>`, and `<LoopOutputVariableDefinition>` schemas, the template-wide name
  rule, and nested scopes for the `Loop.*` symbol family and the loop rules of `Steps.*`. Job creation treats a loop as
  a Step for binding, and the library exposes three functions schedulers and the CLI call: one that evaluates a loop's
  bound and start groups, one that instantiates the body for an iteration given the loop variables' values (returning
  each body Step's instance template ready for RFC 0011's binding), and one that evaluates an iteration boundary given
  the `Steps.*` values of its instances, returning the loop outputs recorded, and either the next iteration's variables
  or the loop's end and its outcome. For a loop with a `parameterSpace`, the first also enumerates the strands, the
  other two take a strand, and a fourth collects the strands' outputs into the loop's.
- **Sessions (openjd-sessions, Python and Rust)**: Nothing new. A body Step instance runs as a Step, with `Loop.*`
  values supplied with its other symbols, and with `PATH` values marked as paths so that the Session maps them.
- **CLI (`openjd run`)**: Runs a loop's iterations in order, each iteration's body Steps in dependency order, prints
  each iteration's index, loop variable values, and loop outputs, and fails the run as the loop fails. `openjd run
  --step` naming a loop runs the whole loop. `--tasks`, `--task-param`, and `--maximum-tasks` choose which Tasks of the
  selected Step run, and a loop has no Tasks of its own (a loop parameter selects a strand, not a Task), so `--tasks`
  and `--task-param` are rejected with an error whenever the selected Step is a loop, whether named by `--step` or
  selected as the Job's only top-level Step. Only the rejection of an explicitly given `--maximum-tasks` is limited to
  an explicit `--step` naming a loop; this needs the CLI to tell a given `--maximum-tasks` from its default. In every
  other run that includes a loop, including a full run, the CLI's selection of a single top-level loop, and
  `--run-dependencies` for a `--step` that is not a loop, `--maximum-tasks` applies to each body Step instance as it
  does to any Step. A body Step instance that did not run all its Tasks is incomplete. The other instances of its
  iteration follow the CLI's usual rule for an incomplete producer: only the Steps that read the incomplete instance's
  outputs, or its `TaskFailed`, are blocked. A failure of another instance of the iteration fails the loop as usual. The
  iteration never completes, so the boundary is not evaluated, the loop is reported as blocked by an incomplete body
  Step instance, and every Step that depends on the loop is blocked behind it, as for a blocked dependency. `--step`
  naming a body Step is rejected with an error that names its loop, because a body Step runs only within its loop's
  iterations. In a loop with a *parameterSpace*, the CLI first ends every strand with zero iterations, checking its
  `minLength`s, and then runs the other strands one after another, in parameter-space iteration order, each to its end
  before the next starts, which is one order a scheduler may choose; it names each body Step instance with its strand,
  as in `L[I=1][0].Act`, and prints the loop's outputs once, as lists over the strands. A failure in a strand stops the
  run, since every failure is final there. A strand whose body Step instance did not run all its Tasks is blocked, and
  the CLI goes on to the later strands, then reports the loop blocked, as for an incomplete instance of a loop without
  strands. `openjd summary` reports a loop's bound, body, and loop parameters.
- **Schedulers**: Creating body Step instances as iterations start, running iterations in order, evaluating the
  boundary, storing the loop variables and outputs, and showing iterations; for a loop with a `parameterSpace`, doing
  so for each strand, which multiplies the body Step instances to store by the number of strands (Open Question 10). A
  scheduler whose Jobs have a fixed set of Steps from submission must add the ability to create Steps while a Job runs,
  or represent each iteration's instances in some other way that keeps their states, Tasks, and outputs separate.

## Rejected Ideas

### Cyclic `dependsOn` edges between Steps

Letting a Step depend on a later Step, so that `Render` depends on `Check` and `Check` on `Render`, with a condition
on the back edge. Rejected because validation could no longer tell an intended back edge from a mistake, since a
cycle is today always an error; because every scheduler that orders Steps by a topological sort, and the base
specification's rule that Step dependencies form an acyclic graph, would break; and because which Steps repeat, and
what each repetition may read from the last, would be implicit in which edges happened to form a cycle.

### A single-Step loop Step

The sketch in RFC 0011's earlier Future Work: a Step whose Tasks run one after another, each with parameters from an
`initial` and a `next` that read the Task before it. Rejected because it can't repeat a group of Steps, which is the
requirement, and because a loop whose body is one single-Task Step does everything it did, with the same history
through `collect: APPEND`.

### Tasks that add Steps or iterations

A Task, or a directive, that adds another iteration's Steps to the running Job. Rejected for the reasons RFC 0011
gives against Tasks that add Steps (see
[RFC 0011 §Tasks that add Steps to a running Job](0011-control-flow.md#tasks-that-add-steps-to-a-running-job)): the
step graph would no longer be in the template, and no tool could validate or show it.

### Unbounded loops

A loop with no `maxIterations`, or a bound that a scheduler chooses. Rejected because termination can't be checked,
because a Job's work would no longer be bounded at Job creation (RFC 0011 Technical Requirement 7), and because a
scheduler's own bound would make the same template behave differently on different farms. A loop with a
`parameterSpace` keeps the bound for each strand; its number of strands, like a Step's number of Tasks, is bounded by a
scheduler's limit, which fails a loop over it rather than running it differently.

### Ending quietly at `maxIterations`

Treating the bound as a success with the last iteration's values. Rejected because it passes an unfinished result on
as finished (see [Design Choice 5](#5-maxiterations-is-required-and-reaching-it-fails-the-loop)).

### Reading earlier iterations from the body

A symbol such as `Steps.CheckPass.Previous.Output.Score`, or `Steps.CheckPass.Output.Score` meaning the last
completed iteration in a body Step that comes before `CheckPass`. Rejected because it is a second, undeclared channel
between iterations beside the loop variables (see
[Design Choice 6](#6-body-steps-read-the-loop-their-dependencies-in-the-body-and-the-loops-dependencies)).

### Reading body Steps after the loop

Letting a Step after the loop read `Steps.CheckPass.Output.Score`, as the last iteration's value. Rejected because a
body Step has many instances, and a declared loop output says which value is meant (see
[Design Choice 7](#7-steps-after-a-loop-read-only-its-declared-outputs)).

### `collect: ONCE` for loop outputs

Rejected in favor of requiring `LAST` or `APPEND` (see
[Design Choice 8](#8-loop-outputs-are-evaluated-after-each-iteration-and-collected-as-last-or-append)).

### A `loop` field on `<StepTemplate>`

Rejected in favor of a separate `<StepLoop>` element (see [Design Choice 11](#11-a-separate-steploop-element)).

### Body Step names scoped to their loop

Rejected in favor of names unique across the template (see
[Design Choice 10](#10-step-names-are-unique-across-the-whole-template)).

### Overlapping iterations

Starting iteration `N + 1`'s first Steps while iteration `N`'s last Steps still run, when they don't read each other.
Rejected because the next iteration's variables come from the end of the current one, so an overlap needs a second
notion of which values an early Step may use, and because parallelism belongs inside the body (see
[Design Choice 3](#3-iterations-run-one-after-another-and-instantiate-the-whole-body)).

## Open Questions

1. **Nested loops.** This RFC forbids a loop in a body. Use cases exist, such as an outer loop over refinement levels
   with an inner convergence loop. Nesting needs rules for which `Loop.*` a body reads (`Loop` for the innermost, and
   a name for each outer one) and makes the bound multiplicative. Should a later revision allow one level?
2. **Partial re-run of an iteration.** Render farms requeue Tasks. Under this draft a re-run that changes a consumed
   value fails. Should a scheduler be able to re-run a loop from iteration `N`, discarding the iterations after it?
   That is cascade recompute (RFC 0012 Future Work) applied to a loop.
3. **Independent loops per parameter combination.** Answered in this draft: yes, subject to Open Question 10. "Refine
   each of 20 shots until clean" is 20 independent loops, and a loop may have a `parameterSpace`, running one strand per
   combination ([Design Choice 13](#13-a-loop-with-a-parameterspace-runs-one-strand-per-combination) and
   [Strands](#strands)). A body that fans out over the shots, with a condition over all of them, stays valid, and makes
   every shot wait for the slowest.
4. **One extension name.** Loops are the largest new burden in `CONTROL_FLOW` for a scheduler. Should they have their
   own extension name, so that a scheduler can offer data flow and conditions without them, at the cost of the split
   RFC 0011 Design Choice 1 argues against?
5. **The bound.** Is 1,000 iterations the right maximum, and should *maxIterations* be able to read the outputs of the
   loop's dependencies, at the cost of the bound not being known at Job creation?
6. **Early evaluation of body Steps.** Nothing of a body Step is evaluated at Job creation, other than the evaluation
   once for the Job of its Step Environments' *enableIf* ([RFC 0011 §`<Environment>`](0011-control-flow.md#environment)
   item 3), so an error in any other body Step field that reads only `Param.*` is found when iteration 0 starts. Should
   a scheduler evaluate such fields at Job creation, with each iteration evaluating them again?
7. **Environments shared by a loop.** A license or a cache warmed once for all iterations would need Step
   Environments on the loop itself, entered by every Session that runs a body Step instance. Is that needed?
8. **Reporting.** Should a scheduler report the most Tasks a loop could run, from *maxIterations*, the number of
   strands, and the body's static parameter spaces, as an upper bound before the loop starts?
9. **The form of *while* and *until*.** Decided by Mark Wiebe on 2026-11-12: *while* and *until* are expression
   fields of type `bool`, as every *enableIf* is, so that every condition in a template has one form, as in
   `until: "Steps.Check.Output.Score >= Param.Target"`. *maxIterations* and the *initial*, *next*, and loop output
   *value* fields stay format strings, because they compute values rather than conditions. The reasons are in [Design
   Choice 4](#4-exactly-one-of-while-and-until).
10. **The scheduler cost of strands.** A loop with a `parameterSpace` creates one body Step instance per strand, per
    iteration, per body Step: up to strands × *maxIterations* × body Steps, so 100 strands at a bound of 100 with a
    one-Step body is up to 10,000 instances, where a body that fans out over the same items creates at most 100, each
    with more Tasks. This draft accepts the cost, with a scheduler's limit on strands and on a loop's instances
    ([Limits](#limits) items 2 and 6). The alternative is to leave strands out and show the fan-out body of [Design
    Choice 13](#13-a-loop-with-a-parameterspace-runs-one-strand-per-combination) as the answer to Open Question 3. How
    would a scheduler represent body Step instances, for example as Steps of its own, as records under one Step, or
    otherwise, and is this cost acceptable?
11. **The other strands after a recoverable failure.** This draft lets the other strands go on iterating while a
    strand has a failed Task that may be retried, so a `FAILED` loop keeps creating work, and lets a scheduler hold them
    instead ([Failure](#failure)). The alternative is the reverse: hold them, as no further iteration starts in a loop
    without strands, and let a scheduler go on. Going on keeps one flaky Task from becoming a barrier for every strand;
    holding spends no hosts on a loop that may never succeed. Which should be the rule, and which the permission?

## Future Work

Each of these was deferred from this draft and can be added later without breaking templates written against it.

| Deferred | Why it can wait |
|---|---|
| Nested loops | No accepted use case in this draft's discussion; needs scoping rules (Open Question 1). |
| Re-running a loop from an iteration | Scheduler policy, like cascade recompute in RFC 0012. |
| *onFailure* on a loop, to catch a loop that fails | A loop's failures are mostly final failures of its own expressions; a body Step may have *onFailure* ([RFC 0011 Design Choice 14](0011-control-flow.md#14-a-step-may-continue-after-its-tasks-fail)). For a loop with a `parameterSpace` it would catch a strand's failure and keep the other strands' results, which needs a way to represent a failed strand's element, since a list can't hold `null`. |
| A per-item group of Steps, with a parameter space and loops in its body | A loop with a `parameterSpace` is its case with one loop as its body ([Design Choice 13](#13-a-loop-with-a-parameterspace-runs-one-strand-per-combination)). |
| A `default` for a zero-iteration strand's `LAST` output | A `while` loop with strands uses `APPEND` until then. |
| Step Environments on a loop | Each body Step instance can enter its own (Open Question 7). |
| `TASK_DEPENDENCIES` between iterations | Iterations do not overlap in this draft. |
| Overlapping or pipelined iterations | Parallelism inside the body covers the known cases. |

## Copyright

This document is placed in the public domain or under the CC0-1.0-Universal license, whichever is more permissive.
