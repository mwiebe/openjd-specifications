# CONTROL_FLOW investigation: a loop per Task, a `<StepLoop>` with a `parameterSpace`

Status: **investigation note, the design behind [RFC 0013](../../rfcs/0013-step-loops.md)'s strands. Not normative;
the RFC is.** It was written against `rfc-control-flow` at `9fda610d`, reviewed once on its own, and then implemented in
RFC 0013 (Design Choice 13, §Strands and Open Questions 10 and 11), RFCs 0011 and 0012, the wiki, and 60 new conformance
tests, which two more review rounds checked (see [Review](#review)). It has since been updated to match the spec where
the spec change refined it. Where this note and the RFC disagree, the RFC wins. "RFC 0011", "RFC 0012" and "RFC 0013"
mean the files in `rfcs/`, and "Template Schemas" and "How Jobs Are Run" the files in `wiki/`; a section or rule number
cited for the spec before this change is at `9fda610d`.

How I know each claim: "the RFC says" means the cited section says it; "measured" means I ran it with the openjd-rs
`CONTROL_FLOW` prototype at `91a27db2`, built in release mode; "estimate" or "believed" means neither, and says why.
The prototype doesn't implement this design. Both worked examples of [§5](#5-worked-examples-and-rfc-0013-open-question-3)
pass its `openjd check` once the loop's *parameterSpace* is removed and each `Loop.Param.*` and loop `TaskParam` is
replaced by a constant (measured), so everything in them other than the new rules is valid today.

## Contents

1. [The template shape](#1-the-template-shape)
2. [Outputs](#2-outputs)
3. [Interactions](#3-interactions)
4. [Limits](#4-limits)
5. [Worked examples, and RFC 0013 Open Question 3](#5-worked-examples-and-rfc-0013-open-question-3)
6. [Conformance tests added](#6-conformance-tests-added)
7. [What I'm unsure of, and backward-incompatible changes](#7-what-im-unsure-of-and-backward-incompatible-changes)
8. [Where the spec text changes](#8-where-the-spec-text-changes)
9. [Review](#review)

## The answer, in short

A `<StepLoop>` may have a `parameterSpace`, the same `<StepParameterSpaceDefinition>` a Step has. The loop then runs
one **strand** per combination of its parameter space, in place of the one sequence of iterations it runs today. A
strand is the loop of RFC 0013 as written: its own iterations, numbered from 0, its own loop variables, its own
condition, and its own `maxIterations` bound. Strands are independent: no strand waits for another, and the iterations
of two strands may overlap. Inside a strand nothing changes, so iteration `N + 1` of a strand still starts only after
every body Step instance of iteration `N` of that strand has succeeded or been skipped.

* **Symbols.** A strand reads its own parameter values as `Loop.Param.<Name>`, and without path mapping as
  `RawLoop.Param.<Name>`. They are available where `Loop.*` is, and also in each *initial*, so a strand can start
  from its own state. `Param` becomes a reserved loop variable name, as `Iteration` is.
* **Outputs.** Each loop output becomes a list over strands, in parameter-space iteration order (RFC 0011
  §Reductions item 1). A `LAST` output of type `T` becomes `list[T]`, and an `APPEND` output of element type `E`
  becomes `list[list[E]]`, ragged because each strand ran its own number of iterations. `Steps.<Loop>.TaskParam.*`
  becomes available, aligned with the outputs, as for a multi-Task Step.
* **Two typing bans.** A loop output of type `LIST[LIST[INT]]`, and a `LAST` output of a `while` loop, are not
  allowed on a loop with a `parameterSpace`. The first would need a third list level, and the second a `null` element
  for a strand that ran zero iterations.
* **Failure.** A failure in one strand fails the loop, as a failed body Step instance does today. A recoverable
  failure lets the other strands go on; a final one stops every strand from starting another iteration.
* **What stays.** Loops still don't nest. A loop still has no Tasks, no *onFailure*, no Step Environments and no
  `TaskFailed`. A loop without a `parameterSpace` means what it means today.

This answers RFC 0013 Open Question 3, which asks for exactly this ("Should a loop have a `parameterSpace` of its own,
with one loop instance per Task parameter combination?"). [§5.3](#53-the-answer-to-rfc-0013-open-question-3) says
how, and keeps RFC 0013's own workaround documented for a scheduler-light template.

**Why strands rather than the workaround.** RFC 0013 Open Question 3 already names a workaround: a body that fans out
over the shots, with a condition over all of them. It works today with no spec change (measured: the template of
[§5.3](#53-the-answer-to-rfc-0013-open-question-3) runs with the prototype, each split with its own number of
iterations). Its cost is a barrier: every shot's iteration `N + 1` waits for every shot's
iteration `N`, so each iteration takes as long as its slowest shot, and per-shot state has to be carried as lists
indexed by shot. Strands remove the barrier. The cost is on the scheduler, which stores one body Step instance per
strand per iteration instead of one per iteration ([§4.3](#43-in-the-prototype-budgets-and-the-cost-per-strand)).

**Prior art.** Metaflow 2.18 added recursion, a step whose switch can choose itself again, and its documentation gives
a recursive step inside a `foreach` ("multiple agents working in parallel", each with its own state) as an example
([Creating Flows §Recursion and §Nesting constructs](https://docs.metaflow.org/metaflow/basics#recursion),
documented). Each `foreach` split recurses on its own, and nothing waits for another split until the join. That is
the behavior of strands, with a bound added, as RFC 0013 adds to every loop.

## 1. The template shape

### 1.1 `parameterSpace` on `<StepLoop>`

```yaml
name: <StepName>
description: <Description> # @optional
enableIf: <Expression> # @optional @expr bool
dependencies: [ <StepDependency>, ... ] # @optional
parameterSpace: <StepParameterSpaceDefinition> # @optional  (new)
loop: <LoopDefinition>
outputVariables: [ <LoopOutputVariableDefinition>, ... ] # @optional
```

*parameterSpace* has the schema of a Step's (Template Schemas §3.4), with one change: a `CHUNK[INT]` Task parameter is
an error, because a loop has no Tasks to group into chunks. Its *taskParameterDefinitions* are `INT`, `FLOAT`, `STRING`
and `PATH` parameters, with the same `range` forms, and its optional *combination* has the same grammar. The names are
those of a Step's Task parameters: `<Identifier>`s, unique within the space. They may repeat the names of body Steps'
own Task parameters, which are read as `Task.Param.*`, a different scope. A `range` given as a list, or computed, may
repeat a value, as a Step's may (a range expression cannot): `range: [1, 1, 2]` gives three strands, two with the value
1, and strands are identified by their position in the space's iteration order, not by their values (RFC 0013
§`<StepLoop>` item 5).

I call the combinations **strands** rather than instances or Tasks. RFC 0013 already uses "instance" for a body Step
instance, and a strand is not a Task: it runs no script and has no state of its own beyond its loop values. The name
is mine.

### 1.2 What the `parameterSpace` may read

The loop's *parameterSpace* is evaluated as a Step's is: it is the loop's **strand enumeration group**, and it may
read what a Step's Task enumeration group may (RFC 0011 §Task parameter ranges and §The `Steps.*` scope), with the
loop in the place of the Step:

* `Param.*` (except `PATH` and `LIST[PATH]` parameters), `RawParam.*`, `Job.Name`, `Job.EnvNames`, and `Step.Name`,
  which is the loop's name, as it is in the loop's *enableIf*;
* the `Steps.*` symbols of the Steps the loop lists in its `dependencies`, in the `range`s and other format strings of
  the space but not in its *combination*, which may not read `Steps.*` for a Step either. This extends rule 2 of RFC
  0013 §`Steps.*` in and around a loop, which today lists only the loop's *enableIf*, *while* and *initial*s.

It may not read `Loop.*` or `RawLoop.*`, including `Loop.Param.*`: the strands don't exist yet. It may not read a body
Step, `Task.*`, `Session.*` or `let` names (a loop has no `let`). The rules on empty spaces and range length are RFC
0011's (§Empty parameter spaces and §Range length): an empty computed range gives zero strands, and the number of
strands is not constrained by the specification, only by a scheduler's limit ([§4.1](#41-in-the-specification)).

A `PATH` parameter's `range` reads `PATH` values in the submission path context (`RawParam.*`, `RawOutput`,
`TaskRawParam`), as a Step's does, and `Loop.Param.<Name>` maps it forward on the worker host
([§1.3](#13-loopparam-and-rawloopparam)).

### 1.3 `Loop.Param.*` and `RawLoop.Param.*`

| Value | Type | Description |
|---|---|---|
| `Loop.Param.<Name>` | `int`, `float`, `string` or `path`, for an `INT`, `FLOAT`, `STRING` or `PATH` parameter | The value of loop parameter `<Name>` for the strand. A `PATH` value has the consuming Session's path mapping rules applied. |
| `RawLoop.Param.<Name>` | As `Loop.Param.<Name>` | The same value with no path mapping applied: a `PATH` value in the submission path context. For other types, identical to `Loop.Param.<Name>`. |

**Where available.** For loop `L` with a *parameterSpace*:

1. Everywhere `Loop.*` is available (RFC 0013 §The `Loop.*` scope, *Where available* rules 1 and 2): in the fields of
   a body Step of `L` where `Steps.*` is available, and in `L`'s *while*, *until*, *next* and loop output *value*s.
   There, the values are those of the strand the body Step instance or the expression belongs to.
2. In addition, in each of `L`'s *initial*s. *initial* still may not read `Loop.Iteration`, a loop variable, or
   `RawLoop.<VarName>`: only the strand's parameters exist before its first iteration.
3. Nowhere else: not in `L`'s *enableIf*, *maxIterations* or *parameterSpace*, and not in an `environment:` entry of a
   body Step's *dependencies*, directly or through *let*. The last keeps RFC 0011 §`<Environment>` item 2's rule that a
   body Step's Environment selection reads no `Loop.*`, so the instances of one body Step enter the same Environments
   in every strand and iteration ([§3.6](#36-job-and-step-environments-and-sessions)).

A `Loop.Param.<Name>` whose type is `path` is available only in format strings resolved on the worker host, as a
`PATH` `Loop.<VarName>` is. The loop's own expressions and every materialization expression of a body Step read
`RawLoop.Param.<Name>` instead. `<Name>` must name a parameter of `L`'s *parameterSpace*; in a loop without one, any
`Loop.Param.*` is a validation error that says the loop has no *parameterSpace*.

**`Param` is reserved.** A loop variable may not be named `Param`, as it may not be named `Iteration` (RFC 0013
§`<LoopVariableDefinition>` item 1), in any loop, with or without a *parameterSpace*. Otherwise `Loop.Param` would
mean a variable in one loop and the parameters in another. This is a change to a rule of the current draft
([§7.2](#72-backward-incompatible-changes)).

The other name I considered is `Loop.RawParam.*` for the unmapped form, after `Task.RawParam.*`. I chose
`RawLoop.Param.*` because every unmapped loop value is under `RawLoop`, so a reader who knows `RawLoop.<VarName>` knows
where to look. Either works; neither reads ambiguously at a call site.

### 1.4 `while`, `until`, iteration state and `maxIterations`, per strand

Every rule of RFC 0013 §Running a loop that speaks of "the loop's iterations" applies to each strand's iterations on
its own:

* **Iteration state.** Each strand has its own `Loop.Iteration`, counted from 0, and its own value of each loop
  variable. A strand's *next* reads that strand's iteration, and its results are that strand's next values.
* **`while` and `until`.** Each strand evaluates the loop's condition with its own values. A `while` loop's strand
  whose first *while* is `false` runs zero iterations; other strands are unaffected. An `until` strand runs at least
  once.
* **`maxIterations`** is one value for the loop, evaluated once, as today, before any strand exists, and bounds each
  strand: a strand that would start iteration `maxIterations` fails the loop. It may not read `Loop.Param.*`, so the
  bound stays known at Job creation.
* **The iteration boundary** of RFC 0013 is evaluated per strand, in the order it gives (loop outputs, *until*, *next*,
  *while*, the bound), when every body Step instance of that strand's iteration is `SUCCEEDED` or `SKIPPED`.
* **Starting.** Once the loop is bound, which needs every strand's start group, and its dependencies are satisfied,
  each strand may start its iteration 0, in any order and at any pace. A strand has **started** once the body Step
  instances of its iteration 0 have been created.
* **A strand ends** when *until* or *while* ends it, and then checks each `APPEND` output's `minLength` against its own
  list. A strand whose first *while* is `false` ends with zero iterations when the loop's dependencies are satisfied,
  whatever the pace of the other strands, and checks its `minLength`s against `[]` then
  ([§3.11](#311-zero-strands-and-strands-with-zero-iterations)). A violation is a final failure of the loop
  ([§3.1](#31-failure-between-strands)). The loop succeeds when every strand has ended and passed its checks.

### 1.5 Binding: the loop's groups

A loop with a *parameterSpace* has these materialization groups, in this order. The first two and the last are RFC
0013 §Loop binding's; the third is new:

1. **Enablement:** *enableIf*, for the whole loop.
2. **Bound:** *maxIterations*, evaluated as soon as *enableIf* is decided `true`.
3. **Strand enumeration:** the *parameterSpace*, evaluated as a Step's Task enumeration group is (RFC 0011 §How a Step
   is bound), at Job creation if its inputs are concrete then and otherwise at step input binding. Once it has
   evaluated, the strands are known, and `Steps.<L>.TaskParam.*` is concrete.
4. **Start**, once for each strand, in parameter-space iteration order: each variable's *initial*, in declaration
   order, with `Loop.Param.*` holding that strand's values, then, with *while*, that strand's first *while* with
   `Loop.Iteration` 0. Each value is converted and checked, and the strand's values are measured against the size
   limit ([§4.1](#41-in-the-specification)). The group's inputs include strand enumeration's result, so it is evaluated
   only after strand enumeration, as every group of a Step is evaluated only after its enablement group (RFC 0011
   §Materialization groups); its other inputs are those of today's start group.

An error in any group, for any strand, fails the loop at once and finally, or fails Job creation if the group is
evaluated then, as today. The loop is bound when every group has evaluated for every strand, and then is `READY`.
Evaluating every strand's start group at binding, rather than when each strand starts, keeps today's rule that a
loop's errors in its own groups are found before any of its work runs, and gives one moment at which the loop is
bound. It costs holding every strand's initial values from binding on, which the strands need anyway as soon as the
loop starts.

Once the loop is bound and its dependencies are satisfied, each strand that has iterations may start its iteration 0.
A scheduler MAY start them in any order and at any pace, and need not start them all at once: nothing a strand sees
depends on another strand, so RFC 0013's Technical Requirement 4 (determinism) holds per strand, except which failure
is reported when a limit or a final failure ends the loop.

### 1.6 Body Step instances, and the scheduler's view

A body Step instance is identified by its loop, its strand, its iteration and its body Step's name. I'd write it
`<Loop>[<Name>=<value>, ...][<Iteration>].<BodyStep>`, as in `act_loop[I0=1][2].act`, extending RFC 0013's
`<Loop>[<Iteration>].<BodyStep>`. A scheduler keys strands by their index in parameter-space order; the
`[<Name>=<value>, ...]` form is for display, since two strands may have equal values
([§1.1](#11-parameterspace-on-steploop)). Its `Step.Name` is still the body Step's `name`, the same in every strand and
iteration.

Within a strand's iteration a body Step reads `Steps.*` of the body Steps it depends on in that strand and iteration,
and the loop's dependencies, which are the same for every strand. A body Step that wants its strand's element of a
dependency's list output indexes it: with `range: "{{range(Steps.Start.Output.Splits)}}"` the parameter value is the
index, so `Steps.Plan.Output.X[Loop.Param.I0]`.

A scheduler or tool that shows a loop SHOULD show each strand with its parameter values, its iteration in progress
and its number of iterations completed, as it shows today's loop, and the number of strands, ended and running.

### 1.7 Validation: each new rule and when it is checked

In the form of RFC 0013 §Validation. Every rule is checked whatever the loop's *enableIf*, *while* and *until*, as RFC
0013 §Validation item 11 says for the loop's other expressions.

**At template validation** (by the model library, before submission):

1. A `<StepLoop>` may have *parameterSpace*. It has the schema of a Step's, and no Task parameter of type `CHUNK[INT]`
   (amends RFC 0013 §Validation item 1, and §`<StepLoop>`'s "no ... `parameterSpace`").
2. The loop's *parameterSpace* reads only what [§1.2](#12-what-the-parameterspace-may-read) allows: no `Loop.*`,
   `RawLoop.*`, body Step, or Step the loop doesn't depend on, and no `Steps.*` in its *combination* (amends RFC 0013
   §Validation item 9, and rule 2 of §`Steps.*` in and around a loop).
3. A loop variable is not named `Param` (amends RFC 0013 §Validation item 5).
4. `Loop.Param.<Name>` and `RawLoop.Param.<Name>` appear only where [§1.3](#13-loopparam-and-rawloopparam) allows, only
   in a loop with a *parameterSpace*, and name one of its parameters; a `PATH` `Loop.Param.<Name>` appears only in format
   strings resolved on the worker host (amends RFC 0013 §Validation item 8, which today accepts only a declared
   variable or `Iteration` after `Loop.`).
5. A loop output of a loop with a *parameterSpace* is not of type `LIST[LIST[INT]]`, and is not `LAST` if the loop has
   *while* (amends RFC 0013 §Validation item 6).
6. `Steps.<L>.TaskParam.*` and `TaskRawParam.*` name a parameter of `L`'s *parameterSpace*, and are an error for a loop
   without one; `Steps.<L>.TaskFailed` is still an error (amends RFC 0013 §Validation item 9).
7. Every expression type-checks with the types of [§2.1](#21-types), with `Loop.Param.*` as an `unresolved` value of
   its parameter's type (amends RFC 0013 §Validation item 10).

**At Job creation and loop binding** (by the scheduler): strand enumeration evaluates as a Step's Task enumeration
group does, under RFC 0011's rules for ranges (types, associated range lengths, empty spaces), and within the
scheduler's strand limit; then each strand's start group evaluates, converts and satisfies its constraints, and each
strand's *initial* values are within the per-strand size limit. A failure fails the loop at once, finally, or Job
creation if the group is evaluated then.

**When a strand would end with zero iterations** (by the scheduler, when the loop's dependencies are satisfied): each
`APPEND` output's `minLength` holds for `[]`. A violation fails the loop, finally.

**At iteration start and body Step binding, and at the iteration boundary** (by the scheduler): every rule of RFC 0013
§Validation for those stages, per strand, with the per-strand size limit and the loop-wide limits on instances and
Tasks of [§4.1](#41-in-the-specification).

## 2. Outputs

### 2.1 Types

With a *parameterSpace*, each loop output collects over the strands, in parameter-space iteration order, as a
multi-Task Step's outputs collect over its Tasks (RFC 0011 Design Choice 4 and §Reductions items 1 to 3). Element `i`
belongs to strand `i`. Where `T` is the expression type of a `LAST` output's *type*, `E` the element type of an
`APPEND` output's, and `U` the expression type of loop parameter `<P>`:

| Loop `L` with a *parameterSpace* | `LAST` output | `APPEND` output | `Steps.<L>.TaskParam.<P>` |
|---|---|---|---|
| has *until*, no *enableIf* | `list[T]` | `list[list[E]]` | `list[U]` |
| has *while*, no *enableIf* | not allowed ([§2.3](#23-two-typing-bans)) | `list[list[E]]`: `[]` for a strand with zero iterations | `list[U]` |
| has *until* and *enableIf* | `list[T]?`: `null` when skipped | `list[list[E]]?`: `null` when skipped | `list[U]?` |
| has *while* and *enableIf* | not allowed | `list[list[E]]?` | `list[U]?` |

The rows for a loop without a *parameterSpace* are unchanged.

`RawOutput` and `TaskRawParam` have the same types. A `PATH` loop parameter's `TaskParam` is available only in format
strings resolved on the worker host, and `TaskRawParam` elsewhere, as for a Step's.

### 2.2 Ragged `APPEND` lists

Each strand contributes one inner list, with one element per iteration that strand ran, so the inner lists have
different lengths. In the agents example of [§5.1](#51-parallel-agents-a-recursive-step-inside-a-foreach), with
strands that run 1, 3 and 2 iterations, an `APPEND` output of `Loop.Iteration` is `[[0], [0, 1, 2], [0, 1]]`. Element
`j` of inner list `i` belongs to iteration `j` of strand `i`. This is related to RFC 0011 Open Question 4, which asks
how to correlate a reduced value with its Task, including after a nested fan-out; nothing here changes its answer.

### 2.3 Two typing bans

Both follow from limits that exist today.

1. **No `LIST[LIST[INT]]` loop output on a loop with a *parameterSpace*.** It would collect to three list levels
   (`list[list[list[int]]]` for `LAST`, and the same for `APPEND` of a `LIST[LIST[INT]]` type, whose element is
   `list[int]`), and EXPR has two. This is RFC 0012's rule for a multi-Task Step's outputs (RFC 0012
   §`<OutputVariableDefinition>`). Loop *variables* are per strand and keep `LIST[LIST[INT]]`.
2. **No `LAST` output on a `while` loop with a *parameterSpace*.** A strand whose first *while* is `false` has no
   `LAST` value, and `null` can't be a list element (Expression Language §1.2.6). An `until` strand always runs once,
   and an `APPEND` output gives `[]` for a zero-iteration strand. The ways around it:
    * write the loop with `until`, guarding the first iteration in the body if it may have nothing to do;
    * declare an `APPEND` output and take each strand's last element downstream, guarding the empty case;
    * later, a `default` on a `LAST` loop output for a strand with zero iterations, the same addition RFC 0012 Future
      Work defers for outputs.

   The rejected alternative is to type the whole output `list[T]?`, `null` when any strand ran zero iterations, as RFC
   0011 does for a `CONTINUE` Step with a failed Task. I prefer the ban because `openjd check` finds it, and a template
   can't lose every strand's value because one strand had nothing to do. Lifting the ban later, with either the
   `default` or the nullable type, breaks no template.

### 2.4 `TaskParam` on a loop

`Steps.<L>.TaskParam.<P>` and `TaskRawParam.<P>` are available for a loop with a *parameterSpace*, with the types of
[§2.1](#21-types). Today they are a validation error on any loop (RFC 0013 §`Steps.*` in and around a loop, rule 5),
which stays true for a loop without a *parameterSpace*. They are concrete when the strands are known, after strand
enumeration, or when the loop is `SKIPPED` (`null`), which can be at Job creation, exactly as RFC 0011 §The
`Steps.*` scope says of a Step's `TaskParam` once its Tasks are known.

The name says "Task" for a value that isn't one. I keep it because a consumer of a loop then writes what it writes
for a multi-Task Step, as in `range: "{{Steps.act_loop.TaskParam.I0}}"`, and because a new name, such as
`Steps.<L>.StrandParam.*`, would be a second spelling of the same idea. `Steps.<L>.TaskFailed` stays unavailable: a
loop has no *onFailure*.

### 2.5 What a downstream `Steps.<Loop>.*` reads, and when

* `Output` and `RawOutput` become concrete when the loop is terminal and has not failed: `SUCCEEDED`, which needs every
  strand to have succeeded, or `SKIPPED`, `null`. There is no value with only some strands' elements, by RFC 0011
  §Reductions item 3.
* `TaskParam` and `TaskRawParam` become concrete after strand enumeration, before any strand runs, so a consumer can
  bind its Task enumeration group from them early, as it can from a multi-Task producer's.
* A Step after the loop still reads only the loop's declared outputs, never a body Step (RFC 0013 Design Choice 7).

## 3. Interactions

### 3.1 Failure between strands

RFC 0013 §Failure applies to each strand, and a strand's failure is the loop's failure, because the loop is one node
that its dependents wait for. One rule is added between strands:

* **A recoverable failure** is a failed attempt of a Task of a body Step instance of a strand's iteration in progress,
  where that body Step's *onFailure* is not `CONTINUE`. It makes the loop `FAILED`, so its dependents stay blocked, and
  stops that strand from starting another iteration. The other strands go on: they finish their iterations in
  progress and start further ones, including the iteration 0 of a strand that has not started, as independent Steps of
  a Job may run after a Step fails. A scheduler MAY instead hold the other strands until the failed strand recovers.
  The loop's outcome and outputs are the same either way, only later, apart from whether a later re-run or retry is
  rejected because its output was consumed, on which an eager and a lazy scheduler may already disagree. RFC 0013 Open
  Question 11 asks whether "go on, MAY hold" or "hold, MAY go on" should be the rule. When a retry or requeue makes every failed instance of the strand succeed, that strand continues, and the
  loop returns to `RUNNING` once no strand has a failed instance.
* **A final failure** of any strand, which is any other failure of RFC 0013 §Failure (an error in an instance's group
  or at the strand's boundary, a violated constraint, a limit, reaching *maxIterations*), fails the loop finally. No
  strand starts another iteration, including a strand that hasn't started its first. Every body Step instance of an
  iteration that another strand has already started may still run, including one not yet dispatched because it waits
  on a body dependency, as RFC 0013 §Failure lets the instances of an iteration that don't depend on the failed one
  run today. None of them depends on the failed strand. No strand's iteration boundary is evaluated after that, so no
  boundary expression consumes anything after it. The loop can't return to `RUNNING`.

This is new in one respect. Today a `FAILED` loop creates no more body Step instances, and a failed Step creates no
more Tasks. Here a `FAILED` loop keeps creating instances and Tasks for its healthy strands, so the Job's Task total
can grow while the loop is failed. I chose it because the strands are independent and the failure may be retried,
and holding every other strand would turn one flaky Task into a barrier for all of them, which is what strands exist
to remove. A scheduler that prefers not to spend hosts on a loop that may never succeed uses the MAY.

### 3.2 Retries and re-runs

RFC 0012 §Retries and re-runs applies to every Task of a body Step instance, as RFC 0013 §Retries and re-runs says,
with the consumption rules read per strand:

* **The strand enumeration group consumes** the `Steps.*` outputs and caught failures it references, once it has
  evaluated, as a Step's Task enumeration group does. A re-run of a Task of a loop dependency that succeeds with a
  different value for an output the *parameterSpace* read is reported as failed under RFC 0012's rule 3, because the
  strands were built from it.
* **A strand's own expressions** (*initial*, *while*, *until*, *next*, loop output *value*) consume what they
  reference, as today: an output of a body Step instance is consumed by an expression of the same strand and
  iteration, and an output of a loop dependency by any strand's expression that references it. A re-run of a Task of
  a completed iteration of strand `s` that changes a value strand `s`'s boundary read fails under rule 3, whatever the
  other strands are doing.
* **`Loop.Param.*` is not an output**, so nothing about it is consumed or re-evaluated. A strand's parameters are
  fixed once strand enumeration has evaluated.
* **Recovery is per strand** ([§3.1](#31-failure-between-strands)). Loop variables and loop outputs are never
  re-evaluated, and an iteration of any strand is never run again, as today.

RFC 0013 Open Question 2 (re-running a loop from iteration `N`) would apply per strand; it stays open.

### 3.3 Cancellation

* **Canceling the Job, or the loop as a whole** where a scheduler lets a user cancel a Step, cancels the Tasks of every
  strand's body Step instances in progress, and no strand starts another iteration.
* **A canceled Task of a body Step instance** keeps that instance from succeeding while it stays canceled, as it keeps
  any Step from succeeding, including under *onFailure* `CONTINUE` (RFC 0011 §Continuing after Task failures item 2).
  So that strand's iteration doesn't complete and its boundary isn't evaluated. The other strands are not affected,
  and the loop can't succeed while any strand is held this way. A retry or requeue of the Task that succeeds, or under
  `CONTINUE` fails finally, lets the strand go on.
* **Canceling one strand** isn't defined. A scheduler can cancel the Tasks of a strand's iteration in progress, which
  holds the strand as above. Ending a strand early, with the other strands' results still usable, would need
  *onFailure* on a loop, which RFC 0013 Future Work defers.

### 3.4 Chunked body Steps

A body Step may be chunked with `TASK_CHUNKING`, and RFC 0012 §Chunked Steps applies to each instance, as today. A
chunk holds Tasks of one instance, so it never spans strands or iterations. The loop's own *parameterSpace* may not
have a `CHUNK[INT]` parameter ([§1.1](#11-parameterspace-on-steploop)): a strand runs no Action, so there is nothing to
chunk, and a `CHUNK[INT]` there would leave open whether a "chunk of strands" shares iterations. A body Step's range
may come from a strand's parameter, as in `range: "{{Steps.Plan.Output.FrameRanges[Loop.Param.I0]}}"` for an `INT`
parameter `I0` that indexes a dependency's list.

### 3.5 Loop bodies and boundaries, and a loop inside a strand

* **No loop inside a strand.** A body is still a list of `<StepTemplate>`s, and a `<StepLoop>` in it is an error (RFC
  0013 §`<LoopDefinition>` item 5, constraint 2). A strand has the body of its loop, so allowing a loop in a strand
  would be allowing nested loops, which RFC 0013 Open Question 1 keeps open. A loop with a *parameterSpace* is itself
  a top-level entry, and may depend on another loop, with or without strands, through ordinary `dependencies`.
* **The body is the same for every strand.** Every strand instantiates every body Step in each of its iterations. A body
  Step that should run in only some strands says so with an *enableIf* that reads `Loop.Param.*`
  ([§3.10](#310-enableif-on-the-loop-and-in-its-body)).
* **Boundaries are per strand.** A strand's *until*, *next* and loop output *value*s read the instances of that
  strand's iteration that just finished, and no other strand's. There is no expression that reads across strands
  while the loop runs: a value that depends on several strands is computed after the loop, from its collected outputs.
  An expression over all strands, such as stopping every strand once one has converged, isn't expressible, and would
  reintroduce the coupling strands remove; RFC 0013's whole-iteration workaround expresses it, with its barrier.
* **Iterations still never overlap within a strand** (RFC 0013 Technical Requirement 4 and Design Choice 3). Across
  strands they do.
* **`TASK_DEPENDENCIES`**, if added, keeps a body Step's subspace dependencies within one strand and iteration. A
  top-level Step still may not have a subspace dependency on a loop, with or without strands: letting a consumer's
  Task for strand `i` start once strand `i` alone has ended is the per-item sub-graph construct that RFC 0013 doesn't
  define, and it can be added later without breaking a template.

### 3.6 Job and Step Environments, and Sessions

* **Environment selection.** A body Step instance's Environment selection reads no `Loop.*`, and with this change no
  `Loop.Param.*` either ([§1.3](#13-loopparam-and-rawloopparam) rule 3), and its `Step.Name` is the body Step's
  `name`. So it has the same result in every strand and every iteration, and RFC 0011 §`<Environment>` items 2 and 7
  hold unchanged: the instances of one body Step enter the same Job Environments and attached Environments with the
  same values.
* **Step Environments.** A body Step's Step Environments may read `Loop.Param.*` in their format strings and
  *enableIf*, as they may read `Loop.*`. So two strands' instances of one body Step may enter different Step
  Environments, as two iterations' may today.
* **Sessions.** A body Step instance is a Step for Sessions (RFC 0013 §Sessions). A Session that runs Tasks of
  instances of two strands, or of two iterations, exits the first instance's Step Environments and enters the
  second's, and may keep its Job Environments entered. Strands give a scheduler more instances to run at once, not a
  new kind of Session.
* **A loop has no Step Environments** of its own (RFC 0013 Open Question 7). Strands don't change that.

### 3.7 Job outputs

A job output may read `Steps.<L>.Output.*`, `RawOutput.*`, `TaskParam.*` and `TaskRawParam.*` of a loop with strands,
with the types of [§2.1](#21-types), and never a body Step, as today. By RFC 0011 §Job outputs item 1, an output that
reads only the loop's `TaskParam` is evaluated once strand enumeration has evaluated, at Job creation if that group is
evaluated then, and an output that reads `Output` when the loop succeeds or is skipped. An output that reads only
`TaskParam` is evaluated even if the loop then fails, including when its start group fails for a strand right after
strand enumeration, since the strands are known by then (RFC 0011 §Job outputs item 4). A job output over the loop's
lists reduces them with ordinary EXPR, as in `sum([len(h) for h in Steps.act_loop.Output.Branches])` for the total
iterations run. Zero strands give `[]` ([§3.11](#311-zero-strands-and-strands-with-zero-iterations)), so `min(...)` over
them fails the Job unless it guards, as for a zero-Task Step (RFC 0011 §Job outputs item 4).

### 3.8 `onFailure: CONTINUE` and `TaskFailed` on a body Step

Unchanged within a strand. A body Step whose *onFailure* is `CONTINUE` catches its Tasks' final failures per instance
(RFC 0013 §Failure), so a caught failure in strand `s` fails neither the instance nor the loop, and strand `s`'s
boundary can read it, as in `until: "not any(Steps.Render.TaskFailed)"`, which decides for that strand alone. A
boundary expression of strand `s` that evaluates to `null` because the caught Step's `Output` is `null` fails the loop
finally, as today, and so fails every strand ([§3.1](#31-failure-between-strands)). When a strand's boundary consumes a
caught failure is in [§3.2](#32-retries-and-re-runs).

### 3.9 `onFailure` and `TaskFailed` on a Step the loop depends on, and on a consumer of the loop

* **A Step the loop depends on** may have *onFailure* `CONTINUE`. Its `TaskFailed` and `TaskParam` may then feed the
  loop's *parameterSpace*, which gives one strand per failed Task, as in `range:
  "{{[Steps.Train.TaskParam.Shard[i] for i in range(len(Steps.Train.TaskFailed)) if Steps.Train.TaskFailed[i]]}}"`.
  The strand enumeration group consumes that caught failure ([§3.2](#32-retries-and-re-runs)). A strand's *initial*,
  boundary and body Steps may read the dependency's `TaskFailed`, as the loop's expressions and body Steps may today
  (RFC 0013 §`Steps.*` in and around a loop, rules 1 to 3).
* **A consumer of the loop** may have *onFailure* `CONTINUE` of its own. That concerns only the consumer's Tasks,
  whatever the loop is. A failure of the loop, in any strand, still isn't caught by anything: a loop has no
  *onFailure*, so its dependents stay blocked, and `Steps.<L>.TaskFailed` stays a validation error. Catching a strand's
  failure so that the other strands' results survive is *onFailure* on a loop, which RFC 0013 Future Work defers;
  with strands it would become more useful, and its rules would need a per-strand `null`, so I leave it there.

### 3.10 `enableIf` on the loop and in its body

* **The loop's *enableIf*** is decided once for the loop, before strand enumeration, and can't read `Loop.Param.*`.
  If it is `false`, the loop is `SKIPPED`: no strand exists, the *parameterSpace* isn't evaluated, and every
  `Steps.<L>.*` symbol, `TaskParam` included, is `null`, as for a skipped Step.
* **Per-strand enablement** is written by filtering the space: a strand that shouldn't run isn't in it. An empty space
  is zero strands ([§3.11](#311-zero-strands-and-strands-with-zero-iterations)), not a skipped loop.
* **A body Step's *enableIf*** is decided per instance, as today, and may read `Loop.Param.*`, so a body Step can run in
  some strands and not others.

### 3.11 Zero strands, and strands with zero iterations

* **Zero strands.** A loop whose *parameterSpace* is empty succeeds with zero strands once its own dependencies are
  satisfied, as a Step with zero Tasks succeeds then (RFC 0011 Design Choice 6 and §Step states). Every loop output is
  `[]`, under `LAST` and `APPEND` alike, and `TaskParam` is `[]`. No `minLength` is checked, since `minLength` belongs
  to each strand's list. This is a success, not a skip, for RFC 0011's reasons: a skip would make every loop with a
  computed space nullable.
* **A strand with zero iterations** is a strand of a `while` loop whose first *while* is `false`. It contributes `[]` to
  each `APPEND` output. It ends when the loop's dependencies are satisfied, the moment its iteration 0 would start, and
  checks each `APPEND` output's `minLength` against `[]` then, as RFC 0013 §Loop binding checks a zero-iteration loop
  today "once its own dependencies are satisfied". It doesn't wait for the other strands: a violation is a final
  failure, and the sooner it is found the less work the other strands spend ([§3.1](#31-failure-between-strands)). Its
  `LAST` outputs are banned ([§2.3](#23-two-typing-bans)).
* **Every strand with zero iterations.** The loop succeeds as soon as its dependencies are satisfied and every strand's
  `minLength` checks pass, with `[[], [], ...]` for each `APPEND` output.

### 3.12 The CLI simulator (`openjd run`)

`openjd run` runs Tasks one at a time. It first ends every strand with zero iterations, checking its `minLength`s, as
[§3.11](#311-zero-strands-and-strands-with-zero-iterations) requires whatever the pace of the other strands, and then
runs the other strands one after another, in parameter-space iteration order, each to its end before the next starts. That is one order a scheduler may choose, and gives the results any order
gives. It would print each strand's iterations with the strand named, as in `Loop 'L' strand [I0=1] iteration 0: V =
3`, name each instance `L[I0=1][0].W`, and print the loop's outputs once, as lists over strands. A failure in any strand
stops the run, since the CLI has no retries and every failure is final there; the strands after it don't start, which
is the final-failure rule of [§3.1](#31-failure-between-strands). With `--maximum-tasks`, a strand whose body Step
instance didn't run all its Tasks is blocked, as an incomplete instance blocks a loop today (RFC 0013 Implementation
Impact): its iteration never completes. The run goes on to the later strands, which don't read that instance, and then
reports the loop blocked by that strand's instance, with its dependents blocked behind it.

The CLI's flag rules for a loop stay: `--tasks` and `--task-param` are rejected for a selected loop, and
`--maximum-tasks` applies to each body Step instance. Selecting strands with `--task-param` would be a natural
extension for debugging one strand, and can be added later. `--step-inputs` with `--step L` supplies the outputs of
`L`'s dependencies, which now include the values its *parameterSpace* reads.

## 4. Limits

### 4.1 In the specification

| Limit | Rule | Where it is charged |
|---|---|---|
| Strands per loop | A scheduler MAY impose a maximum number of strands per loop. A space that exceeds it fails the loop finally when strand enumeration is evaluated, naming the limit, or fails Job creation if that group is evaluated then. The specification sets no floor, as it sets none for a Step's Tasks (RFC 0011 §Range length). A strand is not a Task: a scheduler's limits on Tasks per Step don't count strands. | At strand enumeration, before any strand starts. |
| Iterations per strand | *maxIterations*, from 1 to 1,000, bounds each strand, as it bounds the loop today. | At each strand's boundary (RFC 0013 §The iteration boundary step 5). |
| Body Step instances, and Tasks, per loop | RFC 0013 §Limits item 2's MAY maxima on a loop's total Tasks and on its body Step instances count every strand's instances. Which strand's instance takes the loop over such a limit depends on the order in which strands progress, as RFC 0011 §Limits item 1 already admits for the Job's Task limit. | When an instance's Task enumeration group is evaluated, or when an iteration would start. |
| Tasks per Job | RFC 0011 §Limits item 1 counts every body Step instance's Tasks, of every strand. | As today. |
| Loop values | RFC 0013 §Limits item 4's floor of 1 MiB applies **per strand**: a scheduler MUST accept loop variable and loop output values totaling at least 1,048,576 bytes for each strand at any moment, counted as today over that strand's current variables, its current `LAST` values and its `APPEND` elements. So a loop with `n` strands may hold `n` MiB, as RFC 0012's 1 MiB per Task attempt scales with a Step's Tasks. A scheduler that can't afford that bounds the strand count: a limit on values over the whole loop, or over several loops or the Job, MUST NOT refuse a loop within the per-strand floor for a strand count the strand maximum admits; the scheduler bounds memory by that maximum, checked at strand enumeration with a message that names it (RFC 0013 §Limits item 6). | At each strand's binding (its *initial* values) and at each of its boundaries, after the outputs and after *next*. |
| Expressions | EXPR's memory and operation limits, per evaluation, as today. A consumer that reads a list over many strands is bounded by them, as for a multi-Task producer. | At each evaluation. |
| Template Steps | A loop with strands counts once as a Step of the template, and each body Step once (RFC 0013 §Limits item 3). | At template validation. |

**The bound at Job creation.** RFC 0013 requires *maxIterations* so that "the work of a Job with loops is bounded at
Job creation, and a scheduler can show the bound" (Design Choice 5, and Technical Requirement 2). With strands that
holds per strand. The loop's total is strands × *maxIterations* × the body's Tasks per iteration, and the strand count
is known only once strand enumeration evaluates, as a Step's Task count is under RFC 0011. A scheduler can show the
per-strand bound at Job creation, and the loop's bound once the strands are known. The alternative is a required
`maxStrands`, read only from `Param.*` as *maxIterations* is, which keeps a Job-creation bound on the total. I don't
recommend it: a Step's computed parameter space has no such field, RFC 0011 Technical Requirement 7 accepts scheduler
limits there, and the MAY strand limit above gives a scheduler the same protection. It is cheap to add if reviewers
want the bound (see [§7.1](#71-what-im-unsure-of)).

### 4.2 Cost per strand, and how a scheduler pays it

These are estimates, from the rules above:

* **At binding**, a strand costs its parameter values and its *initial* values: about the size of the loop's
  variables, per strand.
* **While it runs**, a strand costs one body Step instance per body Step per iteration, as an iteration of today's loop
  does. For the agents example of [§5.1](#51-parallel-agents-a-recursive-step-inside-a-foreach) that is 1 + 3 + 2 = 6
  instances, where RFC 0013's whole-iteration workaround creates 3. The worst case is strands × *maxIterations* × body
  Steps: 100 strands at a bound of 100 with a one-Step body is 10,000 instances, where the workaround is at most 100.
* **Its outputs** cost one element per strand of each `LAST` output, and one element per strand per iteration of each
  `APPEND` output.

A scheduler that represents each body Step instance as a Step of its own pays the second item in Steps. That is the
cost of this design that I am least sure of ([§7.1](#71-what-im-unsure-of)).

### 4.3 In the prototype: budgets and the cost per strand

The openjd-rs prototype bounds a run's loop state with three budgets (its `specs/cli/run.md` §Loops, **Limits**):

1. `max_loop_value_bytes`, 100,000,000 bytes, the size of one loop's variable and output values, which is the
   specification's 1 MiB floor raised to EXPR's default memory limit;
2. `max_loop_memory_bytes`, 16 GiB, the memory of a loop's values and of its body Step instances' symbol tables,
   counting each copy;
3. the **history budget**, the same 100,000,000 bytes shared by every loop of the run, for what the run keeps of ended
   iterations for `--output json|yaml`: each iteration's values and each instance's reduced record. Past it, later
   iterations are reported as omitted.

How each would be charged with strands:

* **`max_loop_value_bytes` per strand**, matching the specification's per-strand floor, measured as today on each
  strand's own values. The strands' total is charged to `max_loop_memory_bytes`, which already counts every copy.
* **`max_loop_memory_bytes`** gains each strand's fixed state: its parameter values, its `LoopProgress` (the iteration
  index and two maps, of variables and of outputs so far), and the record of its iteration in progress. Since the
  simulator runs one strand at a time, only one strand has instances in progress; the others hold only their
  `LoopProgress` and, once ended, their outputs.
* **The history budget** is charged for every strand's ended iterations, in run order, as for loops today, and the
  collected outputs over strands are charged when the loop succeeds.
* **A consumer** of the loop's lists receives them as a serialized symbol table, as it receives a Step's `TaskParam`
  lists, a path on which the prototype was measured at 90 to 170 bytes per `TaskParam` value, more than EXPR counts.

**What I measured today**, on the closest existing paths, with the release build of `91a27db2` (peak RSS of `openjd run`
from `getrusage`, the Action being `echo`):

| Path | Sizes | Peak RSS | Cost per element |
|---|---|---|---|
| A loop of `n` iterations, one one-Task body Step, one `INT` variable, a `LAST` and an `APPEND` output, read by one consumer | `n` = 100 and 400, plain output | 11.0 MB and 11.0 MB | no growth: the run drops each ended iteration |
| The same, with `--output json` | `n` = 100 and 1,000 | 11.2 MB and 15.0 MB | about 4.2 KB per iteration kept for the result |
| A `LIST[INT]` loop variable of `n` elements, passed to a `LAST` output and read by a consumer as `len(...)` | `n` = 100,000 and 400,000 | 35.2 MB and 124.6 MB | about 300 bytes per element at peak |

So a strand-iteration kept for `--output json` costs about 4.2 KB, and a per-strand `LAST` element read by a consumer
about 300 bytes at peak. For comparison, EXPR reported 100,663,360 bytes for building a 1,000,000-element `int` list
in a comprehension, about 100 bytes per element counting its intermediate values (measured, from the error it gave at
that size). The first cost is charged to the history budget today. I didn't check which budget charges the second; the
same kind of gap, a value that costs several times what is charged for it, is why the prototype charges `TaskFailed`
512 bytes per flag. For 10,000 strands of 3 iterations, the first gives about 126 MB, over the 100 MB history budget,
so late strands' history would be omitted from `--output json`, by design; the second about 3 MB per `LAST` output.

**How to measure it once the prototype has strands.** Before setting any per-strand charge, measure peak RSS (`getrusage`
`ru_maxrss`, with an Action that isn't a large process, such as `echo`) at two strand counts, 1,000 and 10,000, on
every path a strand's values travel, and charge the worst cost per strand found:

1. binding only: a `while` loop whose every strand's first *while* is `false`, so strand enumeration and every start
   group run and no instance does;
2. one iteration per strand, plain output;
3. three iterations per strand, with `--output json`;
4. a consumer that reads a `LAST` output, an `APPEND` output and `TaskParam` over the strands, in its *parameterSpace*
   and in its *script*;
5. a job output over the same lists.

The per-strand cost is the difference in peak RSS divided by 9,000. Each path's cost is charged where its value is
built, before it is built, and one test per budget (just under and just over) pins it.

## 5. Worked examples, and RFC 0013 Open Question 3

### 5.1 Parallel agents: a recursive step inside a foreach

This is the flow that motivated the change, in Metaflow:

```python
class AgentsFlow(FlowSpec):
    @step
    def start(self):
        self.tasks = load_tasks()                  # 3 items, say
        self.next(self.plan, foreach="tasks")

    @step
    def plan(self):                                # one task per split
        self.state = initial_state(self.input)
        self.next(self.act)

    @step
    def act(self):                                 # recursive: runs until the split's state is done
        self.state = step_agent(self.state)
        self.next({"act": self.act, "post": self.post}, condition="branch")

    @step
    def post(self):
        self.result = summarize(self.state)
        self.next(self.join)

    @step
    def join(self, inputs):
        self.results = [i.result for i in inputs]
        self.next(self.end)
```

Splits 0, 1 and 2 need 1, 3 and 2 iterations of `act`. In OpenJD, each Task keeps the split's bulk state in files, and
only the control values pass through the Job:

```yaml
specificationVersion: jobtemplate-2023-09
extensions: [EXPR, ENV_PARAMS, CONTROL_FLOW]
name: Agents
parameterDefinitions:
  - name: WorkDir
    type: PATH
    objectType: DIRECTORY
    dataFlow: INOUT
jobOutputDefinitions:
  - name: TotalSteps
    type: INT
    value: "{{sum([len(b) for b in Steps.ActLoop.Output.Branches])}}"
steps:
  - name: Start
    outputVariables:
      - {name: Splits, type: INT, minValue: 1, maxValue: 100}
    script:
      actions:
        onRun:
          command: python
          args: ["-m", "agents.start", "{{Param.WorkDir}}"]   # prints openjd_output_var: Splits=3

  - name: Plan
    dependencies: [{dependsOn: Start}]
    parameterSpace:
      taskParameterDefinitions:
        - {name: I0, type: INT, range: "{{range(Steps.Start.Output.Splits)}}"}
    script:
      actions:
        onRun:
          command: python
          args: ["-m", "agents.plan", "{{Param.WorkDir}}", "{{Task.Param.I0}}"]

  - name: ActLoop
    dependencies: [{dependsOn: Start}, {dependsOn: Plan}]
    parameterSpace:                            # one strand per split
      taskParameterDefinitions:
        - {name: I0, type: INT, range: "{{range(Steps.Start.Output.Splits)}}"}
    loop:
      until: "Steps.Act.Output.Branch != 'act'"
      maxIterations: 100
      steps:
        - name: Act
          outputVariables:
            - {name: Branch, type: STRING, allowedValues: [act, post]}
          script:
            actions:
              onRun:
                command: python
                args: ["-m", "agents.act", "{{Param.WorkDir}}",
                       "{{Loop.Param.I0}}", "{{Loop.Iteration}}"]   # prints openjd_output_var: Branch="act"
    outputVariables:
      - name: LastIteration
        type: INT
        collect: LAST
        value: "{{Loop.Iteration}}"
      - name: Branches
        type: LIST[STRING]
        collect: APPEND
        value: "{{Steps.Act.Output.Branch}}"

  - name: Post
    dependencies: [{dependsOn: ActLoop}]
    parameterSpace:
      taskParameterDefinitions:
        - {name: I0, type: INT, range: "{{Steps.ActLoop.TaskParam.I0}}"}
    script:
      actions:
        onRun:
          command: python
          args: ["-m", "agents.post", "{{Param.WorkDir}}", "{{Task.Param.I0}}",
                 "{{Steps.ActLoop.Output.LastIteration[Task.Param.I0]}}"]

  - name: Join
    dependencies: [{dependsOn: Post}]
    script:
      actions:
        onRun:
          command: python
          args: ["-m", "agents.join", "{{Param.WorkDir}}"]
```

* `ActLoop` has three strands, `I0` = 0, 1 and 2, known once `Start` succeeds. Each strand runs `Act` until its own
  `Branch` isn't `act`. `Loop.Param.I0` tells `Act` which split it is, and `Loop.Iteration` which of its steps.
* `Steps.ActLoop.Output.LastIteration` is `[0, 2, 1]`, and `Branches` is `[["post"], ["act", "act", "post"], ["act",
  "post"]]`, ragged. `Post` indexes `LastIteration` by its Task parameter, which equals the strand's index because the
  range is `range(...)`.
* `Steps.ActLoop.TaskParam.I0` is `[0, 1, 2]` as soon as `Start` succeeds, so `Post`'s Tasks are known before the loop
  ends, though `Post` waits for the whole loop. Splitting `Post` per strand, so that split 0's `Post` starts before
  split 1's loop ends, is the per-item sub-graph construct of [§3.5](#35-loop-bodies-and-boundaries-and-a-loop-inside-a-strand),
  not defined here. Metaflow's join waits for every split anyway.
* The job output `TotalSteps` is 6.
* One split reaching `maxIterations` fails `ActLoop` and the Job, where Metaflow's recursion has no bound; the bound is
  the template's to raise.

The scheduler's view:

```
ActLoop      READY ─► RUNNING (3 strands) ───────────────────────────────────────────────► SUCCEEDED
  [I0=0] [0] Act ─► SUCCEEDED (Branch=post)                        strand ends after 1 iteration
  [I0=1] [0] Act ─► SUCCEEDED (act) ─► [1] Act ─► SUCCEEDED (act) ─► [2] Act ─► SUCCEEDED (post)
  [I0=2] [0] Act ─► SUCCEEDED (act) ─► [1] Act ─► SUCCEEDED (post)
Post         3 Tasks known after ActLoop's strand enumeration; runs once ActLoop succeeds
```

Strand 0 ends after one iteration and doesn't wait for strand 1. `openjd run` runs strand 0, then 1, then 2.

### 5.2 Refine each shot until clean

RFC 0013 Open Question 3's case, "refine each of 20 shots until clean": the render-check-re-render loop of RFC 0013's
first example, once per shot, each shot with its own samples and its own frames still to do. The example's default has
3 shots; 20 is `Shots` with 20 entries.

```yaml
specificationVersion: jobtemplate-2023-09
extensions: [EXPR, ENV_PARAMS, CONTROL_FLOW]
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
    value: "{{[len(c) for c in Steps.Refine.Output.NoisyFrameCounts]}}"
steps:
  - name: Refine
    parameterSpace:
      taskParameterDefinitions:
        - {name: Shot, type: STRING, range: "{{Param.Shots}}"}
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
        - name: Log
          type: STRING
          initial: "{{'logs/' + RawLoop.Param.Shot + '.txt'}}"   # initial may read the strand's parameter
          next: "{{Loop.Log}}"
      until: "len(Steps.CheckPass.Output.NoisyFrames) == 0"
      maxIterations: 6
      steps:
        - name: RenderPass
          parameterSpace:
            taskParameterDefinitions:
              - {name: Frame, type: INT, range: "{{Loop.Frames}}"}
          script:
            actions:
              onRun:
                command: render
                args: ["--shot", "{{Loop.Param.Shot}}", "--frame", "{{Task.Param.Frame}}",
                       "--samples", "{{Loop.Samples}}"]
        - name: CheckPass
          dependencies: [{dependsOn: RenderPass}]
          outputVariables:
            - {name: NoisyFrames, type: "LIST[INT]"}
          script:
            actions:
              onRun:
                command: python
                args: ["-m", "qc", "--shot", "{{Loop.Param.Shot}}", "--frames", "{{repr_json(Loop.Frames)}}",
                       "--threshold", "{{Param.NoiseThreshold}}", "--log", "{{Loop.Log}}"]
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
    dependencies: [{dependsOn: Refine}]
    parameterSpace:
      taskParameterDefinitions:
        - {name: Shot, type: STRING, range: "{{Steps.Refine.TaskParam.Shot}}"}
    script:
      actions:
        onRun:
          command: encode
          args: ["--shot", "{{Task.Param.Shot}}"]
```

* Each shot is a strand. A shot that is clean after one pass ends there, while a noisy one goes on doubling its
  samples. Under RFC 0013 today the same template needs one loop per shot, or a body that fans out over every shot's
  frames with a condition over all shots, so every shot's pass waits for the slowest shot's.
* `Steps.Refine.Output.FinalSamples` is a `list[int]` with one element per shot, in `Param.Shots` order, and
  `NoisyFrameCounts` a ragged `list[list[int]]`, such as `[[0], [3, 1, 0], [2, 0]]`. The job output gives the passes
  per shot, `[1, 3, 2]`.
* `Log` shows *initial* reading the strand's parameter. It reads `RawLoop.Param.Shot`, though a `STRING` reads the
  same either way, because *initial* is evaluated by the scheduler.
* `Encode` fans out over `Steps.Refine.TaskParam.Shot`, known at Job creation because `Param.Shots` is.
* `FinalSamples` is a `LAST` output, allowed because the loop has `until`. With `while` it would be a validation error
  ([§2.3](#23-two-typing-bans)).

### 5.3 The answer to RFC 0013 Open Question 3

"Should a loop have a `parameterSpace` of its own, with one loop instance per Task parameter combination?" Yes. A
`<StepLoop>` may have a *parameterSpace*, and runs one independent strand per combination, as this note describes. RFC
0013 Open Question 3 becomes answered, its Future Work row "Loops with a parameter space, one loop per combination" is
removed, and a Design Choice records the reasons and the rejected alternatives:

* **The whole-iteration workaround**, a body that fans out over the items with a condition over all of them, stays
  valid and is shown in the Design Choice as the pattern for a scheduler that wants fewer body Step instances. Its
  cost is the barrier at every iteration, and per-item state carried as lists indexed by item. For the agents
  example, a loop variable holds the splits still recursing:

  ```yaml
  - name: ActLoop
    dependencies: [{dependsOn: Start}]
    loop:
      variables:
        - name: Active
          type: LIST[INT]
          initial: "{{[i for i in range(Steps.Start.Output.Splits)]}}"
          next: "{{[Steps.Act.TaskParam.I0[t] for t in range(len(Steps.Act.Output.Again)) if Steps.Act.Output.Again[t]]}}"
      until: "not any(Steps.Act.Output.Again)"
      maxIterations: 100
      steps:
        - name: Act
          parameterSpace:
            taskParameterDefinitions:
              - {name: I0, type: INT, range: "{{Loop.Active}}"}
          outputVariables:
            - {name: Again, type: BOOL}
          # ...
    outputVariables:
      - name: ActiveHistory
        type: LIST[LIST[INT]]
        collect: APPEND
        value: "{{Loop.Active}}"
  ```

  Measured with the prototype on a template of this shape (its loop is named `grow_loop`, its body Step `grow`, its
  bound is 10, and `Again` comes from per-split targets of 1, 3 and 2 iterations): the iterations ran with `Active` =
  `[0, 1, 2]`, `[1, 2]` and `[1]`, `ActiveHistory` was `[[0, 1, 2], [1, 2], [1]]`, and the Step after the loop found
  each split's last iteration, 0, 2 and 1, from it. Split 2's iteration 1 waited for splits 0 and 1 to finish iteration
  0, which is the barrier.
* **Nested loops** (an outer loop over the items) run the items one after another, and need Open Question 1's scoping
  rules. They stay open there.
* **A Task that depends on the previous Task of its own Step**, under `TASK_DEPENDENCIES`, can't stop a chain early or
  pass state: a Step's Tasks are fixed before any of them runs (RFC 0011 §Step input binding), and a Task may not read
  another Task's outputs. It stays an ordering feature of `TASK_DEPENDENCIES`.
* **A per-item sub-graph**, a group of Steps with a *parameterSpace*, run once per combination, whose body may contain
  loops, covers more (each item's whole chain, start to end, on its own clock). It is a second kind of container beside
  `<StepLoop>`, and a loop with strands is its special case whose body is one loop, so it can be added later.

## 6. Conformance tests added

In `conformance-tests/2023-09/CONTROL_FLOW/`, as added by the spec change (they differ from this note's first list where
the reviews of the spec found a test that depended on strand order, passed on a runtime that rejects the template, or
was missing). One violation per `.invalid` file, and job tests that fail asserted with `expected.taskFailure` and
markers, as the README's *Loop failures* convention says; no expected marker comes from a strand that need not run. 32
template tests, one of which, `3.8--loop-with-parameter-space`, replaces a test that expected the field rejected, and 29
job tests: 60 new tests, for 661 in the directory (601 before). The template tests list the rule each checks in their
header comment, and so do the job tests. Two more job tests bring the directory to 663:
`3.8.5--strand-repeated-range-value`, a range that repeats a value, and
`3.8.5--strand-loop-values-1mib-each-many-strands`, 16 strands of 1 MiB each, which a limit on the whole loop's values
may not refuse.

**`job_templates/`**

| Name | Checks |
|---|---|
| `3.8--loop-with-parameter-space.yaml` | A loop may have a parameterSpace, with INT, STRING and PATH Task parameters and a combination, and its body reads each strand's values as Loop.Param.*. |
| `3.8--loop-parameter-space-chunk.invalid.yaml` | A loop's parameterSpace may not have a CHUNK[INT] Task parameter, since a strand runs no Action. The template lists TASK_CHUNKING, so the type itself is known. |
| `3.8--loop-parameter-space-reads-dependency.yaml` | A loop's parameterSpace ranges may read the Output, TaskParam and TaskFailed of a Step the loop depends on. |
| `3.8--loop-parameter-space-reads-non-dependency.invalid.yaml` | A loop's parameterSpace may read only the Steps.* of the Steps the loop depends on. |
| `3.8--loop-parameter-space-reads-loop-param.invalid.yaml` | Loop.Param.* is not available in the loop's own parameterSpace, where the strands don't exist yet. |
| `3.8--loop-parameter-space-reads-loop-variable.invalid.yaml` | A loop variable is not available in the loop's own parameterSpace. |
| `3.8--loop-parameter-space-reads-body-step.invalid.yaml` | A loop's parameterSpace may not read a Step of its body. |
| `3.8.2--initial-reads-loop-param.yaml` | In a loop with a parameterSpace, initial may read the strand's Loop.Param.* and RawLoop.Param.* (a PATH parameter through RawLoop.Param.* only), and while may read Loop.Param.*. |
| `3.8.2--initial-reads-loop-iteration-with-parameter-space.invalid.yaml` | In a loop with a parameterSpace, initial still may not read Loop.Iteration. |
| `3.8.2--initial-reads-loop-variable-with-parameter-space.invalid.yaml` | In a loop with a parameterSpace, initial still may not read a loop variable. |
| `3.8.2--variable-named-param.invalid.yaml` | A loop variable may not be named Param, in any loop, so that Loop.Param always means a strand's parameters. This loop has no parameterSpace. |
| `3.8.3--last-output-on-while-loop-with-parameter-space.invalid.yaml` | A loop with a parameterSpace and while may not have a LAST output, since a strand with zero iterations has no LAST value and a list can't hold null. |
| `3.8.3--last-output-on-until-loop-with-parameter-space.yaml` | A LAST output of a loop with a parameterSpace and until is allowed, and is a list[int] over the strands, so a consumer may sum it. |
| `3.8.3--last-list-list-int-output-with-parameter-space.invalid.yaml` | A LAST loop output of type LIST[LIST[INT]] is not allowed on a loop with a parameterSpace. |
| `3.8.3--append-list-list-int-output-with-parameter-space.invalid.yaml` | An APPEND loop output of type LIST[LIST[INT]] is not allowed on a loop with a parameterSpace. |
| `3.8.3--loop-variable-list-list-int-with-parameter-space.yaml` | A loop variable is per strand, so LIST[LIST[INT]] is still allowed in a loop with a parameterSpace. |
| `3.8.4--loop-output-with-parameter-space-is-list.invalid.yaml` | A LAST INT output of a loop with a parameterSpace is list[int], so range() over it is a type error. |
| `3.8.4--append-output-with-parameter-space-is-list-of-lists.yaml` | An APPEND LIST[INT] output of a loop with a parameterSpace is list[list[int]], so its first element has a length. For a loop without one, H[0] would be an int. |
| `3.8.4--loop-taskparam-with-parameter-space.yaml` | Steps.<L>.TaskParam.* of a loop with a parameterSpace is available to a consumer and a job output. |
| `3.8.4--loop-taskfailed-with-parameter-space.invalid.yaml` | Steps.<L>.TaskFailed is never available, also for a loop with a parameterSpace: a loop has no onFailure. |
| `3.8.4--loop-param-without-parameter-space.invalid.yaml` | Loop.Param.* is an error in a loop without a parameterSpace. |
| `3.8.4--loop-param-undeclared.invalid.yaml` | Loop.Param.<ParamName> must name a Task parameter of the loop's parameterSpace. |
| `3.8.4--loop-param-in-loop-enableif.invalid.yaml` | Loop.Param.* is not available in the loop's own enableIf, which is decided before the strands exist. |
| `3.8.4--loop-param-in-max-iterations.invalid.yaml` | Loop.Param.* is not available in maxIterations, which is one value for the loop, known at Job creation. |
| `3.8.4--loop-param-in-environment-entry.invalid.yaml` | An environment: entry of a body Step may not reference Loop.Param.*, so a body Step's Environments are the same in every strand. |
| `3.8.4--loop-param-in-top-level-step.invalid.yaml` | Loop.Param.* is not available in a Step after the loop. |
| `3.8.4--loop-param-path-in-template-scope.invalid.yaml` | A PATH Loop.Param.* value is available only in format strings resolved on the worker host, so a body Step's let must use RawLoop.Param.* instead. |
| `3.8.4--loop-param-path-in-loop-initial.invalid.yaml` | A loop's initial reads a PATH loop parameter only through RawLoop.Param.*. |
| `3.8.4--raw-loop-param-path.yaml` | A PATH loop parameter is read through RawLoop.Param.* in a body Step's let and in the loop's initial, and through Loop.Param.* in a body Step's script. |
| `3.8.4--raw-loop-param-without-parameter-space.invalid.yaml` | RawLoop.Param.* is an error in a loop without a parameterSpace, as Loop.Param.* is. |
| `3.8.4--loop-param-path-in-until.invalid.yaml` | A PATH Loop.Param.* value is available only in format strings resolved on the worker host, so the loop's until must read RawLoop.Param.* instead. |
| `3.8.4--loop-taskparam-path-in-template-scope.invalid.yaml` | A PATH loop parameter's Steps.<L>.TaskParam is available only in format strings resolved on the worker host, so a consumer's let must use TaskRawParam instead. |

**`jobs/`**

| Name | Checks |
|---|---|
| `3.8.5--strands-run-independently.test.yaml` | Each strand has its own iterations and its own until, so strands with targets 1, 3 and 2 run that many iterations, and a LAST output is a list over the strands in parameter-space order. |
| `3.8.5--strand-loop-param-and-iteration.test.yaml` | A body Step reads its strand's Loop.Param.* for every parameter, INT and STRING, and its strand's own Loop.Iteration. The space is the product of A and B, four strands. |
| `3.8.5--strand-initial-reads-loop-param.test.yaml` | Each strand's variable starts from its own parameter value and steps by its own next. |
| `3.8.5--strand-append-ragged.test.yaml` | An APPEND output of a loop with a parameterSpace is a list over the strands of each strand's own list, so its inner lists have different lengths. |
| `3.8.5--strand-order-is-parameter-space-order.test.yaml` | Strands are ordered as a Step's Tasks are, by the space's iteration order: the range's own order, and row-major for A * B, not by value. Outputs and TaskParam are aligned. |
| `3.8.5--strand-parameter-space-from-dependency.test.yaml` | A loop's parameterSpace may read a dependency's output, and its strands are enumerated at step input binding. |
| `3.8.5--strand-parameter-space-from-caught-failures.test.yaml` | A loop's parameterSpace may select the failed Tasks of a CONTINUE dependency from its TaskParam and TaskFailed, giving one strand per failed Task. |
| `3.8.5--strand-enumeration-error-fails-job-creation.test.yaml` | Strand enumeration is checked as a Step's Task enumeration is. Here associated ranges of unequal length, known at Job creation from a job parameter, fail Job creation, before the independent Step A runs. 3.8.5--strand-enumeration-from-param-runs is the same template with ranges of equal length. |
| `3.8.5--strand-enumeration-from-param-runs.test.yaml` | The companion of 3.8.5--strand-enumeration-error-fails-job-creation, with associated ranges of equal length, so a runtime that rejects that template outright fails this test. Strand enumeration is evaluated at Job creation, and the strands run. |
| `3.8.5--strand-enumeration-error-fails-loop.test.yaml` | An error in a loop's parameterSpace at step input binding fails the loop before any strand runs, and its dependents never run. |
| `3.8.5--strand-zero-strands.test.yaml` | A loop whose parameterSpace is empty has zero strands and succeeds, with [] for every output and for TaskParam, and its consumer runs. |
| `3.8.5--strand-zero-strands-min-length-not-checked.test.yaml` | With zero strands no minLength is checked, since minLength applies to each strand's list, so an APPEND output with minLength 1 doesn't fail the loop. |
| `3.8.5--strand-while-zero-iterations.test.yaml` | A strand of a while loop whose first while is false has zero iterations and contributes [] to an APPEND output, while the other strands run. |
| `3.8.5--strand-append-min-length-fails.test.yaml` | A strand with zero iterations checks each APPEND output's minLength against [] when the loop's dependencies are satisfied, whatever the pace of the other strands, and a violation fails the loop finally, so no strand starts another iteration and the consumer never runs. The zero-iteration strand is last in the space, so a runtime that checked it only after the earlier strand ran would print IT_2_1. P_RAN shows the template was accepted. |
| `3.8.5--strand-max-iterations-fails-loop.test.yaml` | MaxIterations bounds each strand, and one strand reaching it fails the loop. Strand X=1 ends after one iteration; strand X=9 would need 9. Strand X=1's marker isn't expected: a scheduler may run X=9 first, after which X=1 need not start. |
| `3.8.5--strand-body-failure-fails-loop.test.yaml` | A failed body Task in one strand fails the loop, that strand starts no further iteration, and the loop's dependents never run. |
| `3.8.5--strand-error-in-next-fails-loop.test.yaml` | Next is evaluated with each strand's own values, and an error in it for one strand fails the loop finally. |
| `3.8.5--strand-initial-error-fails-job-creation.test.yaml` | Each strand's start group is evaluated at binding, so an initial that fails for one strand, with every input concrete at Job creation, fails Job creation before the independent Step A runs. 3.8.5--strand-initial-from-param-runs is the same template with valid values. |
| `3.8.5--strand-initial-from-param-runs.test.yaml` | The companion of 3.8.5--strand-initial-error-fails-job-creation, with every strand's initial valid, so a runtime that rejects that template outright fails this test. |
| `3.8.5--strand-initial-error-at-binding-fails-loop.test.yaml` | With the space read from a dependency, an initial that fails for one strand fails the loop at step input binding, before any strand runs. |
| `3.8.5--strand-enableif-false-skips-loop.test.yaml` | A skipped loop with a parameterSpace has no strands, and its outputs and TaskParam are null. |
| `3.8.5--strand-body-step-enableif-reads-loop-param.test.yaml` | A body Step's enableIf may read Loop.Param.*, so it runs in some strands and is skipped in others. |
| `3.8.5--strand-body-fan-out-from-loop-param.test.yaml` | A body Step's range may read the strand's Loop.Param.* and a dependency of the loop, here to fan out over each strand's own count. |
| `3.8.5--strand-body-step-environment-reads-loop-param.test.yaml` | A body Step's Step Environment may read Loop.Param.* in its enableIf and its variables, so two strands' instances of one body Step enter different Step Environments. |
| `3.8.5--strand-chunked-body-step.test.yaml` | A chunked body Step runs in each strand, RFC 0012's chunk rules apply to each instance, and each strand's boundary reads its own instance's per-Task outputs. |
| `3.8.5--strand-continue-body-step.test.yaml` | A caught failure of a body Step in one strand fails neither its instance nor the loop; that strand's until reads its own TaskFailed and runs again, and the other strand is not affected. |
| `3.8.5--strand-consumer-reads-taskparam.test.yaml` | A consumer fans out over Steps.<L>.TaskParam.* and indexes the loop's outputs by it, because element i of each belongs to strand i. |
| `3.8.5--strand-path-parameter-mapped.test.yaml` | A PATH loop parameter is mapped in a body Step's script through Loop.Param.*, is in the submission path context through RawLoop.Param.*, and a consumer's TaskRawParam keeps the submission form. |
| `3.8.5--strand-loop-values-1mib-each.test.yaml` | The 1 MiB floor on loop values is per strand. Each of two strands holds a STRING variable of 1,048,574 characters and its quotes, 1,048,576 bytes, so the loop holds 2 MiB, which a scheduler must accept. W does not print S, which would not fit on a command line. |

On the openjd-rs prototype at `91a27db2`, which doesn't implement strands, 36 of these fail and every other test
passes: the 35 that need a loop's *parameterSpace* accepted, which it rejects as an unknown field, and
`3.8.2--variable-named-param.invalid`, which fails until it reserves `Param`. The 25 that expect a rejected template
or a failed run pass without testing their rule, as the `onFailure` tests did before that was implemented.

## 7. What I'm unsure of, and backward-incompatible changes

### 7.1 What I'm unsure of

* **The scheduler cost.** A scheduler that stores body Step instances as Steps stores strands × iterations × body
  Steps of them. Deadline Cloud's per-Job quota on Steps would be reached quickly if it represented instances that way
  (believed; I haven't checked how a scheduler would represent them). If scheduler authors say this is too expensive,
  the feature can wait, and RFC 0013 can show the whole-iteration workaround as the answer to Open Question 3. RFC 0013
  Open Question 10 now asks scheduler implementers this.
* **A `FAILED` loop that keeps creating work** ([§3.1](#31-failure-between-strands)). Holding the other strands is
  the conservative rule, and matches today's "no further iteration starts". I chose "go on, MAY hold" for the reason
  given there; a reviewer may prefer "hold, MAY go on". RFC 0013 Open Question 11 now asks this.
* **No floor on strands**, as there is none on a Step's Tasks. A floor, such as 1,000 strands, would make templates
  portable at the cost of a requirement on schedulers.
* **The per-strand 1 MiB floor**, against one 1 MiB for the loop shared by its strands. Per strand follows RFC 0012's
  per-Task floor and makes a strand's limit independent of how many strands there are; shared would keep a loop's memory
  independent of its strand count, but make a template that fits with 10 strands fail with 1,000. RFC 0013 §Limits item
  6 says a whole-loop limit may not refuse what the strand maximum admits.
* **`maxStrands`**, rejected in [§4.1](#41-in-the-specification); cheap to add.
* **The `LAST` ban on `while` loops** ([§2.3](#23-two-typing-bans)), against typing the output `list[T]?`.
* **Names**: strand, `Loop.Param.*`, `RawLoop.Param.*` (or `Loop.RawParam.*`), and `TaskParam` on a loop.
* **All strands' start groups at binding** ([§1.5](#15-binding-the-loops-groups)), rather than each when its strand
  starts. With 10,000 strands, binding holds 10,000 sets of *initial* values at once. A lazy rule would report an
  *initial* error of strand 9,000 only after strands 0 to 8,999 had run.
* **The cost estimates** in [§4.2](#42-cost-per-strand-and-how-a-scheduler-pays-it) and
  [§4.3](#43-in-the-prototype-budgets-and-the-cost-per-strand) rest on today's closest paths, not on strands.

### 7.2 Backward-incompatible changes

None of these changes the meaning of a valid template written against the current draft without a loop
*parameterSpace*, except the first. No implementation has been released, so none breaks a user.

1. **`Param` becomes a reserved loop variable name.** A template with a loop variable named `Param` is valid today and
   would be rejected. No conformance test has one.
2. **`3.8--loop-with-parameter-space.invalid.yaml`** expects today's rejection, and becomes a valid test.
3. **Rules that become conditional**, each now "unless the loop has a *parameterSpace*": §`<StepLoop>`'s "no
   `parameterSpace`"; rule 5 of §`Steps.*` in and around a loop ("`TaskParam` ... not available: a loop has no Task
   parameters"); Design Choice 11's list of fields "that only a Step with Tasks has"; Technical Requirement 2 and
   Design Choice 5 ("bounded when the Job is created"), which become per strand; and the Rejected Idea "Unbounded loops",
   whose reason ("a Job's work would no longer be bounded at Job creation") needs a sentence that strands are bounded
   per strand and by scheduler limits in number, as Tasks are.
   Also RFC 0013 §Failure's "No further iteration starts", which becomes "the failed strand starts no further
   iteration" for a recoverable failure ([§3.1](#31-failure-between-strands)), and §Limits item 4's "per loop", which
   becomes per strand ([§4.1](#41-in-the-specification)).
4. **Loop states**: the diagram's `FAILED` state gains a case where other strands run on, and its edge back to
   `RUNNING` waits for every strand's failed instances.

## 8. Where the spec text changes

What the spec change touched, listed before it was made. It was made in the commits after this note on
`rfc-control-flow`; RFC 0013's new text is Design Choice 13, §Strands, Limits item 6 and Open Questions 10 and 11, and
the rest are changes in place.

* **RFC 0013**: Summary and Overview (strands, `Loop.Param.*`), Terminology (strand; body Step instance identified by
  strand), Key concepts, Evaluation stages and Loop states; Technical Requirements 2 and 4; Design Choices 1, 3, 5, 8,
  9 and 11, and a new Design Choice for strands with the alternatives of [§5.3](#53-the-answer-to-rfc-0013-open-question-3);
  §`<StepLoop>`; §`<LoopVariableDefinition>` items 1 and 3; §`<LoopOutputVariableDefinition>` (the bans); §The `Loop.*`
  scope; §`Steps.*` in and around a loop (rules 2 and 5, and the type table); §Template processing stages; §Loop binding
  (strand enumeration, per-strand start); §Iterations; §The iteration boundary; §Loop outputs; §Failure; §Sessions;
  §Retries and re-runs; §Limits; §Composition with other extensions; §Modifications to How Jobs Are Run; §Validation;
  Implementation Impact (the CLI's strand order and names); Rejected Idea "Unbounded loops"; Open Question 3 answered,
  Open Question 8 per strand; the Future Work row removed; and a fourth Basic Example, [§5.2](#52-refine-each-shot-until-clean).
* **RFC 0011**: the `Steps.*` type paragraph's pointer to RFC 0013 (a loop's `TaskParam`); §Reductions item 1 (a
  loop's strands are ordered as Tasks are); §Job outputs item 1 (a loop's `TaskParam` is concrete after strand
  enumeration); §Limits item 1's Job total (instances of every strand); Open Question 5 (the loop fields that read
  `Steps.*` gain *parameterSpace*); Design Choice 14's "Not on a loop" (unchanged in substance).
* **RFC 0012**: §`<OutputVariableDefinition>`'s `LIST[LIST[INT]]` rule names a loop with strands beside a multi-Task
  Step, if it lists where the rule applies.
* **Template Schemas**: §3.8 (the field), §3.8.1 to §3.8.5 (per strand), §7.3.1 (`Loop.Param.*`, `RawLoop.Param.*`,
  `Step.Name` in a loop's *parameterSpace*), §7.4 (the strand enumeration group).
* **How Jobs Are Run**: §Step Loops, a paragraph on strands.
* **Conformance tests**: [§6](#6-conformance-tests-added), and the CONTROL_FLOW README.

## Review

**The note.** One fresh, read-only reviewer (Claude Opus 5.5) checked the first version of this note against the spec
at `9fda610d`, re-ran both worked examples with the prototype as the status line describes, and checked the conformance
counts.

| Round | High | Medium | Low | What changed |
|---|---|---|---|---|
| 1 | 0 | 5 | 11 | Said when a zero-iteration strand checks `minLength` (when the loop's dependencies are satisfied, not when the loop ends); added [§1.7](#17-validation-each-new-rule-and-when-it-is-checked), the stage of each new rule; split three `.invalid` tests that bundled two violations; added tests for zero strands with `minLength`, strand enumeration errors at Job creation and at binding, a `PATH` `Loop.Param.*` in *initial*, `Loop.Param.*` in a top-level Step, a body Step's Step Environment, and a chunked body Step; said which instances may still run after a final failure. Lows: the start group's inputs, the CLI's `--maximum-tasks` case, citations (RFC 0011 Open Question 4, RFC 0013 §`Steps.*` rules 1 to 3), an index by a `STRING`, Step name case, the §5.2 heading, `TASK_CHUNKING` for the chunk test, the README paragraphs, and two rules missing from [§7.2](#72-backward-incompatible-changes). |

**The decision.** The epic lead approved the note on 2026-12-16 with all five choices of [§7.1](#71-what-im-unsure-of)
as written, and asked for two of them, the scheduler cost and "go on, MAY hold", to become RFC 0013 Open Questions (10
and 11), and for this note to stay as an investigation doc, updated to match the spec.

**The spec change.** Two fresh, read-only reviewers (Claude Opus 5.5) per round checked the spec diff from `9fda610d`,
ran the CONTROL_FLOW conformance tests against the prototype, and checked the non-strand parts of each new test and
example with it. Round 1 also checked this note's round-1 fixes, which were sound and which the spec follows.

| Round | High | Medium | Low | What changed |
|---|---|---|---|---|
| 1 | 0 | 3 (3 + 3, the same three) | 12 + 13 | Defined when a strand has started and let a scheduler start strands at any pace; a zero-iteration strand ends when the loop's dependencies are satisfied, and the CLI ends those strands first; no boundary is evaluated after a final failure. A test stopped expecting a marker from a strand that need not run; three failure tests gained markers or `-runs` companions. Lows: the parameterSpace and the strand limit in the failure and consumption lists, a Step's Task limits not counting strands, Metaflow in Prior Art, two more template tests, README counts and Not covered. |
| 2 | 0 | 0 | 5 + 9 | Both reviewers returned CLEAN. Lows applied: strands start once the loop is bound, the other strands may start after a recoverable failure and what holding them changes, Sessions and Environment selection per strand, the wiki's group and failure lists, README counts, line wrapping. |
