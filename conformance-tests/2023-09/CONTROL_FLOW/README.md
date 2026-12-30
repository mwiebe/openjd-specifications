# CONTROL_FLOW Conformance Tests

Conformance tests for the draft `CONTROL_FLOW` extension defined in
[RFC 0011 — Control Flow](../../../rfcs/0011-control-flow.md),
[RFC 0012 — Step Output Variables](../../../rfcs/0012-step-output-variables.md), and
[RFC 0013 — Step Loops](../../../rfcs/0013-step-loops.md).

> **Status.** There are 667 tests: 4 in `env_templates`, 334 in `job_templates`, and 329
> in `jobs`. Every Job Template that lists `CONTROL_FLOW` lists `ENV_PARAMS`, except
> `1.1--control-flow-without-env-params`, because a Job Template that lists `CONTROL_FLOW`
> must also list `ENV_PARAMS` and `EXPR` (RFC 0011 Design Choice 13). The `CONTROL_FLOW`
> prototype of openjd-rs, built on its `ENV_PARAMS` prototype, passes every test here
> except `job_templates/2.17--200-outputs-feature-bundle-1`, since it still allows at most
> 50 job outputs with `FEATURE_BUNDLE_1`. No released implementation supports
> `CONTROL_FLOW` yet. The `ENV_PARAMS` prototype of openjd-rs checked the `ENV_PARAMS`
> parts of the new Environment tests whose only other `CONTROL_FLOW` feature is a Step's
> `enableIf` that reads Job Parameters: with `CONTROL_FLOW` and that `enableIf` removed,
> it reports every check that the test defers for a Step not known to be enabled, and with
> that Step removed, the rest of the Job runs. The tests were written from the RFC text.
> If a test and the RFC disagree, the RFC wins: fix the test, or raise the question on the
> RFC.

## What this extension does

`CONTROL_FLOW` (which requires `ENV_PARAMS` and `EXPR`) lets a Step declare typed `outputVariables` that
each Task reports with an `openjd_output_var: <Name>=<JSON>` (or `=@<file>`) stdout
directive. Steps that depend *directly* on the producer read the values as
`Steps.<Step>.Output.<Var>` (plus `TaskParam`, `RawOutput`, and `TaskRawParam`), so a Step
can compute its parameter space (dynamic fan-out), decide whether it runs (a Step's
`enableIf`) and which Step Environments it enters (RFC 0010's `enableIf` on a Step
Environment, which may read them), and reduce the values of a multi-Task producer (fan-in). Fields
that read upstream outputs are evaluated at a new stage, *step input binding*, group by
group as the values each group reads arrive (`enableIf` first), and no Task runs until
every group has been evaluated. A Job can
also declare `jobOutputDefinitions`, typed values computed from parameters and Step
outputs. `PATH` outputs are reverse-mapped to the submission path context. A `<StepLoop>`
entry in `steps` runs a body of Steps once per iteration, one iteration after another,
carrying typed loop variables (`Loop.<Name>`, `Loop.Iteration`) from one iteration to the
next with `next`, until `while` or `until` says to stop, within a required `maxIterations`;
Steps after the loop read its declared `LAST` or `APPEND` outputs. A Step with
`onFailure: CONTINUE` succeeds after its Tasks fail; its outputs are then `null`, and
`Steps.<Step>.TaskFailed` says which Tasks failed.

## RFC rules these tests verify

The filename prefix is the [Template Schemas](../../../wiki/2023-09-Template-Schemas.md)
section; each file's header comment cites the RFC (0011, 0012, or 0013) that holds the rule,
and its section.

- **Gating** (`1.1--*`, `env_templates/*`): `CONTROL_FLOW` requires `ENV_PARAMS` and `EXPR`
  (`1.1--control-flow-without-env-params` and `1.1--control-flow-without-expr`, with
  `1.1--control-flow-without-features` as the valid companion; RFC 0010's rule that
  `ENV_PARAMS` requires `EXPR` also rejects the second, so no test can show the `EXPR` half of
  the rule alone); every new field and symbol
  requires `CONTROL_FLOW`, while an Environment's `enableIf` is RFC 0010's and needs only
  `ENV_PARAMS` (`1.1--environment-enableif-without-control-flow`); Environment Templates
  can't declare `CONTROL_FLOW` or reference `Steps.*` or `Loop.*`, also in an `enableIf`
  that `ENV_PARAMS` allows (`env_templates/4--enableif-reads-steps`). An Environment Template
  can't list `CONTROL_FLOW`, so the symbol rules give the same result as extension gating;
  the `jobs/*-in-environment-template-*with-control-flow-job` tests check that a Job's
  extensions don't make `enableIf` (in an Environment Template that does not list
  `ENV_PARAMS`), `Steps.*`, or `Loop.*` available to the Environment Templates used with it,
  with `jobs/4--environment-template-in-control-flow-job-runs` as their valid companion.
- **`<OutputVariableDefinition>`** (`job_templates/3.7--*`): each `<OutputVariableType>`,
  case-insensitive type names, 1 to 32 outputs with unique `<Identifier>` names,
  `LIST[LIST[INT]]` only without a `parameterSpace`, no `default`/`userInterface`/`dataFlow`,
  `objectType` on paths, `collect` modes (`APPEND` needs a list type), `unit` length and
  character rules, and constraint properties valid for the type (all 12 types).
- **The directive** (`jobs/3.7.1--*`): every row of the RFC's type conversion table that
  has a defined result, other JSON coercions implied by EXPR §1.2.3, `null`/objects/`NaN`/
  `Infinity`, the `<Directive>` grammar (whitespace placement, case-sensitive names, empty
  payload, line must begin with the prefix), CRLF and stderr, UTF-8, the 64 KiB line
  floor (a line of exactly 65,536 bytes), logging of valid and invalid directives,
  cancel-at-once on an invalid directive, and a directive not yet processed when the command
  exits, which satisfies `ONCE`.
- **`@<FilePath>` values** (`jobs/3.7.1--file-*`): relative and absolute paths inside the
  Working Directory, BOM and multi-line JSON, trailing-whitespace trimming, escapes via an
  absolute path, `..`, or a symbolic link, missing file, directory, not exactly one JSON
  value, NUL, invalid UTF-8, empty path, one element per `APPEND` directive, the 1 MiB
  floor (an `@` file of exactly 1,048,576 bytes), with no limit on a Step's total output
  values refusing 16 Tasks each at the floor (`3.7.1--file-value-1mib-each-many-tasks`,
  which assumes a limit of at least 16 Tasks per Step), and reading the file when the
  directive is processed.
- **Which Actions may print a directive** (`jobs/3.7.1--directive-*`): only `onRun` of a
  Step with `outputVariables`; Job/Step Environment `onEnter` and other Steps fail; an
  Environment Template's actions and a non-`CONTROL_FLOW` Job see ordinary output; a
  directive forwarded through `onWrapTaskRun` (`WRAP_ACTIONS`) counts for the Task, while
  one forwarded through `onWrapEnvEnter` from a Step Environment's `onEnter` is invalid.
- **Collect modes and constraints** (`jobs/3.7--*`): `ONCE` twice or missing, `LAST`
  takes the last and checks every value, `APPEND` order, `[]` when empty, a list as one
  element, `maxLength`/`minLength`/`item` checks; `minValue`/`maxValue`/`allowedValues`/
  `maxLength` violations fail the producer; only declared constraints apply; a `LAST`
  value that a later directive replaces stops counting toward the 1 MiB floor; a
  `RANGE_EXPR` value's `minLength` and `maxLength` are checked against both the value as
  reported and its canonical form (`3.7--range-expr-max-length-as-reported`,
  `3.7--range-expr-min-length-canonical`, and `3.7--range-expr-length-both-forms-fit`), the
  rule of Template Schemas §2.10 for a document that lists `ENV_PARAMS`.
- **Chunked Steps** (`*--chunk*`, with `TASK_CHUNKING`): the `[<value>]` selector is
  required (even for a chunk of one), forbidden without `CHUNK[INT]`, must be in the chunk
  being run (not merely in the range), is matched by integer value, may be negative, and
  has no whitespace inside its brackets; `ONCE` and the
  exit check apply per Task; duplicate chunk values are rejected in a literal list at
  validation and in a computed list at binding, before any Task runs, and are allowed
  without `outputVariables`; consumers see per-Task lists aligned with `TaskParam`.
- **The `Steps.*` scope** (`job_templates/7.3.1--*`): direct dependency only (not
  transitive, not self, checked even in an untaken branch); readable in every allowed
  field, including `hostRequirements` and an action `timeout`; known Step, declared
  outputs and Task parameters; a Step whose name isn't an `<Identifier>` is still valid;
  not in the Job name or `jobEnvironments`; `PATH`-typed `Output`/`TaskParam` only on the worker host, `RawOutput`/
  `TaskRawParam` elsewhere; scalar vs. list shape; type errors; `T?` accepted where `T` is
  required (RFC 0011 Design Choice 5).
- **Data flow, reductions, and parameter spaces** (`jobs/7.3.1--*`, `jobs/3.4--*`,
  `job_templates/3.4--*`): iteration order with `combination`, literal-list order,
  `TaskParam` alignment, Step Environment variables from outputs, dynamic fan-out from lists and range strings, empty spaces as
  zero-Task successes (including associated ranges), `[]` outputs of an empty producer,
  min/max/sum/nested lists, metrics with no consumer, and the 1024 cap lifted for computed
  ranges but kept for list literals.
- **Step input binding** (`jobs/7.4--*`, `jobs/3.2--*`): `let` and `hostRequirements`
  bound from outputs, with `ENV_PARAMS`'s rules for them applied then, so an amount that
  resolves to `null` is discarded and an `anyOf` that resolves to `[]` fails the Step
  (`7.4--host-requirements-*-at-binding-*`); an error in a group that waits for `Steps.*`
  fails the Step when the group is evaluated, even where the failing check reads only
  `Param.*`, values known at Job creation
  (`7.4--pending-group-param-only-error-fails-at-binding`); `fail(...)` or a required `null`, such as a
  `range`, fails the Step before any Task runs;
  a consumer that reads a failed producer's output in its `range` never runs (the failed
  attempt's value is not committed); a skipped Step in a chain keeps ordering. Progressive
  binding: a `false` `enableIf` skips a parameter space that would fail; no other group is
  evaluated while `enableIf` is undecided, at Job creation or later; a group whose inputs
  are concrete at Job creation is evaluated then and its failure fails Job creation before
  any Step runs (and the same template with a valid value runs, so rejecting the template
  doesn't pass); a group that fails once `enableIf` is `true` fails the Step while another
  group still waits for its inputs (the failure only, not its timing); a consumer's range
  that reads `Steps.P.TaskParam.*` is evaluated at Job creation when `P`'s Tasks are known
  then, even though `P` is pending because its `hostRequirements` read another Step's output
  (`7.4--taskparam-concrete-before-bound-*`), and so is a job output that reads it
  (`2.17--job-output-taskparam-before-bound-*`).
- **`enableIf`** (`job_templates/3--*`, `jobs/3--*`): a Step's `enableIf` is an expression
  field of type `bool` (RFC 0010's Template Schemas §7.6): a YAML bool literal is used as
  written, and a value written with `{{ }}`, a `null` value, an integer literal, the
  expression `null`, and an expression whose type is not `bool` or `bool?` (an `int` or a
  `STRING`, with a valid companion that compares the `STRING`) are rejected; allowed and
  forbidden symbols, static and dynamic decisions, `null` outputs of a skipped Step (`==
  null`, `or`), skipped Steps don't evaluate their `let`, a `null` `enableIf` result is an
  error (here at Job creation), while an `enableIf` of type `bool?` is accepted, and a
  skipped Step whose own dependency failed never satisfies `dependsOn` (failure is not
  skipping; a Step whose caught failures leave it `SUCCEEDED` is a different case, below).
- **Errors reported whatever the `enableIf`** (RFC 0011 §Validation item 10, Open Question
  16, and for Environments §`<Environment>` item 3's "What stays at Job creation" and
  "Before Job creation" bullets): template validation reports an error it can compute in a
  Step's materialization expressions in a Step that may not run: with `FEATURE_BUNDLE_1`, an
  action `timeout` of `{{1 - 1}}` in a Step whose `enableIf` is a parameter or `false`
  (`job_templates/3--timeout-error-*`, with `3--timeout-step-not-known-enabled` as the valid
  companion), in a body Step of a `while` loop or a conditional loop
  (`3.8.1--timeout-error-in-*-loop-body`),
  and in a Step Environment whose `enableIf` reads `Steps.*`
  (`4--step-environment-timeout-error-dynamic-enableif`); a Step's own `anyOf` that resolves
  to no values (`3--host-requirements-any-of-empty-step-not-known-enabled`); an error in an
  Environment's or an entry's `enableIf` itself, a type error and an evaluation error
  (`4--*-reported-whatever-enableif`); a literal `default` that its own constraints reject
  (`4--literal-default-violation-no-step-known-enabled`); and an `ALWAYS` Environment whose
  `enableIf` is known to be `false` (`4--always-enableif-known-false-no-step-known-enabled`).
  By RFC 0013 §Validation item 11 the same holds for a loop's own expressions, whatever the
  loop's `enableIf`, `while`, and `until`: a `next` that its constraints reject
  (`3.8.2--next-constraint-error-conditional-loop`, `3.8.2--next-constraint-error-until-loop`).
- **Environments and Environment selection** (`job_templates/4--*`, `jobs/4--*`): the scope
  of a Step Environment's `enableIf`, which also reads the direct dependencies' `Steps.*`,
  directly or through the Step's `let`, and in a body Step `Loop.*`; no `Steps.*` in a Job
  Environment's `enableIf` or `hostRequirements` or a parameter `default`, and no `Steps.*`
  or `Loop.*` in an `environment:` entry's `enableIf` or `parameters`, with `Steps.*` also
  through `let` (RFC 0011 §`<Environment>` items 1 and 2). A Step Environment's `enableIf`
  decided in the Step's remaining group, its `true` and `false` results entering and not
  entering it, its `null` result failing the Step, and its `false` result leaving the
  Environment's `timeout` unevaluated (item 4); a Job Environment's `enableIf` decided for a
  Step whose Environment selection comes at step input binding. *Known to be enabled*
  (RFC 0011 §Terminology), probed with constraint 7 at template validation: `true`,
  `'true'`, `Param.F or true`, and `Steps.A.Output.Ok or true` are known, `Param.F` and
  `Steps.A.Output.Ok` are not, and a body Step is known to be enabled only when its loop's
  `enableIf` is absent or known to be `true` and its loop has no `while` or one known to be
  `true`
  (`4--known-enabled-*`, `4--not-known-enabled-*`); a Step whose `enableIf` is `true` for
  every value without being known, such as `Param.F or not Param.F`, is not
  (`4--always-disabled-entry-step-enableif-true-for-every-value`). Being known to be enabled does not make
  a Step's groups evaluate at Job creation: a Step whose `enableIf` is
  `Steps.A.Output.Ok or true` is pending inputs then, and an error in its `let` with values
  known at Job creation fails it at step input binding, after A runs
  (`jobs/3--known-enabled-step-let-error-at-binding-fails`; see also
  `jobs/7.4--pending-group-param-only-error-fails-at-binding` under Step input binding). The
  single-layer rule is
  checked before Job creation for a Step known to be enabled
  (`4--wrap-single-layer-step-known-enabled`, with `4--wrap-single-layer-step-not-known-enabled`
  as the valid companion). The checks that depend on whether a Step
  runs or on which Environments it enters are not made before Job creation for a Step not
  known to be enabled (the valid `job_templates/4--*-step-not-known-enabled` tests other than
  `4--entry-value-type-error-step-not-known-enabled` and
  `4--entry-value-unknown-function-after-type-error-step-not-known-enabled`, with the
  `.invalid` companions `4--always-disabled-entry-step-known-enabled`,
  `4--constraint-7-on-request-step-known-enabled`, `4--entry-literal-value-step-known-enabled`
  and `4--entry-undeclared-key-step-known-enabled` for a Step known to be enabled), never for a skipped Step (`jobs/4--*-skipped-step-runs`),
  and are made in the Step's Environment selection, at Job creation
  (`jobs/4--*-enabled-step-fails*`) or at step input binding (`jobs/4--*-at-binding-fails`),
  for one that runs: constraint 7 for every Environment that applies, a `BY_DEFAULT` one even
  where its own `enableIf` is `false`, an `ALWAYS` one, and an `ON_REQUEST` one that the Step
  requests, the last two at step input binding; a disabled entry for an Environment whose `activation` is `ALWAYS`
  as written, in a Job Environment and in an attached Environment Template, while a disabled
  entry for an Environment without `ENV_PARAMS` active, the Environment of an attached
  Environment Template that does not list `ENV_PARAMS`, has no effect
  (`jobs/4--environment-without-env-params-*`); an `ALWAYS` Environment whose
  `enableIf` is `false` for the Step; an entry value that fails to resolve; a
  `required: true` entry that names no Environment; an enabled entry whose name two or more attached
  Environments share (`jobs/4--ambiguous-entry-*`), which RFC 0010 rejects only for an enabled
  entry; an enabled entry that supplies parameters to an Environment that declares none,
  whatever its `required` says (`jobs/4--parameters-for-environment-without-definitions-*`);
  an Environment's `hostRequirements`
  resolved with the Step's values; a conflict in the combined host requirements; and the
  `WRAP_ACTIONS` single-layer rule. An entry's undeclared key for an Environment that
  declares parameters, and a literal value its parameter rejects, are tested at template
  validation only. Before Job creation, a type error
  in a value that Job creation may not evaluate (RFC 0011 §`<Environment>` item 3, Template
  Schemas §4 `CONTROL_FLOW` rule 3 and §7.4.2) is not reported, and a name that resolves nowhere in a
  part of it that the evaluation reaches is. The tests cover an entry's value in a Step not known to be enabled
  (`4--entry-value-type-error-step-not-known-enabled`), a non-literal `default` that a Step not
  known to be enabled may take and no Step known to be enabled is known to take (`4--non-literal-default-type-error-no-step-known-enabled-takes`,
  for an `ALWAYS` Environment `4--non-literal-default-type-error-always-no-step-known-enabled-takes`,
  and for a Step that may take it `4--non-literal-default-type-error-step-not-known-enabled-may-take`),
  each but the `ALWAYS` and may-take ones with a `-unknown-function-` `.invalid`
  companion and a `.invalid` companion for a Step known to be enabled. A Step known to be enabled
  that may take the `default` but is not known to does not stop the
  deferral (`4--non-literal-default-type-error-step-known-enabled-may-take`), and one that is known to does
  (`4--non-literal-default-type-error-step-known-enabled-known-to-take.invalid`), as does one that
  certainly uses the `default` for the Environment's own `enableIf` (Template Schemas §7.4.2,
  `4--non-literal-default-type-error-enable-if-reads-step-known-enabled.invalid`). An
  Environment's own `hostRequirements` are not such a value, since Job creation resolves them for
  a Step or once for the Job (RFC 0011 §`<Environment>` item 3, Template Schemas §4
  `CONTROL_FLOW` rule 3 and §7.4.2), so an error in them that holds whatever the Environment's values is
  reported whichever Steps may enter the Environment (`4--host-requirements-type-error-*.invalid`
  and `4--host-requirements-unknown-function-only-step-not-known-enabled-requests.invalid`, kept
  as variants from when some of those Steps deferred the check). A body
  Step of a loop whose `while` is not known is not known to be enabled
  (`4--entry-value-type-error-body-step-while-loop`, with a `-unknown-function-` `.invalid`
  companion). An entry value that reads `Steps.*` through a `let` binding is still rejected
  in a Step not known to be enabled
  (`4--entry-parameter-reads-steps-through-let-step-not-known-enabled.invalid`). A name that
  resolves nowhere is reported only in a part of such a value that the evaluation reaches, so
  not after a type error (Template Schemas §7.4.2,
  `4--entry-value-unknown-function-after-type-error-step-not-known-enabled`), and an
  `ALWAYS` Environment whose `enableIf` is absent is known to be entered
  (`4--non-literal-default-type-error-always-step-known-enabled-known-to-take.invalid`), and so,
  for its `default`, is one whose `enableIf` is not known, by a Step known
  to be enabled (`4--non-literal-default-type-error-always-unknown-enable-if-step-known-enabled.invalid`). The
  evaluation of an Environment's `enableIf`, and resolution of its `hostRequirements`, once for
  the Job is made when the Job is created where no Step's Environment selection made then does
  it, so an error that holds whatever the Environment's values rejects the Job even where the
  only Step that requests the Environment, or the Step of a Step Environment, is bound later
  (`jobs/4--deferred-step-*-fails-job-creation`), is skipped at Job creation
  (`jobs/4--skipped-step-environment-enable-if-job-param-error-fails-job-creation`), or is a
  Step of a loop's body
  (`jobs/3.8.5--body-step-environment-enable-if-job-param-error-fails-job-creation`), while
  one that depends on them is not reported for a skipped Step
  (`jobs/4--skipped-step-request-enable-if-value-dependent-runs`). A `step:` entry is a whole-Step
  dependency for `Steps.*` (`7.3.1--steps-symbol-through-step-entry`); an attached `ALWAYS`
  or `BY_DEFAULT` Environment named like a Job Environment, whose parameter without a
  `default` rejects the submission whatever any Step's `enableIf`
  (`jobs/4--attached-shadowed-environment-*`); a
  body Step's Environment selection made in each iteration, so that a skipped loop's body
  Step is never checked and an enabled loop fails in iteration 0
  (`jobs/3.8.5--body-step-environment-selection-*`), a body Step instance's `Step.Name`,
  which is the body Step's `name` in every iteration, read by an `environment:` entry
  (`jobs/3.8.5--body-step-name-same-every-iteration`), and a body Step's Step Environment
  `enableIf` that reads `Loop.*` (`jobs/3.8.5--body-step-environment-enableif-reads-loop`); a loop's
  `dependencies` have no `environment:` entry while its body Steps' may
  (`3.8--loop-environment-entry`, `4--body-step-entry`), and `Job.EnvNames` may be read by the
  fields `CONTROL_FLOW` adds (`3--job-envnames-in-control-flow-fields`,
  `jobs/3--enableif-reads-job-envnames`).
- **Job outputs** (`*2.17--*`): at most 50 job outputs, or 200 with `FEATURE_BUNDLE_1`, as
  for job parameters (`job_templates/2.17--50-outputs`, `2.17--51-outputs`,
  `2.17--200-outputs-feature-bundle-1`, `2.17--201-outputs-feature-bundle-1`), name rules,
  separate namespace from parameters, `LIST[LIST[INT]]`, any Step readable without a
  dependency, path rules (`RawParam`, `RawOutput`, and `TaskRawParam` allowed; `Param` of
  `PATH` and `LIST[PATH]` parameters and `TaskParam` of a `PATH` Task parameter
  forbidden), other forbidden symbols, type and `collect`, a literal *value* that breaks
  its own constraints (`job_templates/2.17--literal-value-breaks-constraint`); at run
  time, failures at Job creation and after a Step fail the run, valid or `null` job
  outputs don't, and job outputs totaling exactly 1 MiB are accepted; a `RANGE_EXPR` job
  output's `minLength` and `maxLength` are checked against both its value as written and
  its canonical form, and a single `{{ }}` expression whose result is a `range_expr` has
  only its canonical form (`jobs/2.17--job-output-range-expr-*`).
- **Continuing after Task failures** (`job_templates/1.1--onfailure-*`, `3--onfailure-*`,
  `3.8--*onfailure*`, `3.8.4--loop-*taskfailed*`, `7.3.1--taskfailed-*`, `jobs/3.9--*`,
  `jobs/3.8.5--continue-*`, `jobs/2.17--*-caught-step-output*`; RFC 0011 §Continuing after
  Task failures, Template Schemas §3.9): `onFailure` is `FAIL` or `CONTINUE`, needs
  `CONTROL_FLOW`, and is not allowed on a loop but is on a body Step; `Steps.<S>.TaskFailed`
  only for a Step whose `onFailure` is `CONTINUE` (not `FAIL` or none, nor a loop), and only
  where the Step's `Output` is available (a direct dependency, or as RFC 0013 allows in a
  loop). It is `bool` for a Step without a `parameterSpace` and `list[bool]` for one with,
  which is a type error as an `enableIf`; a conditional Step's is `bool?`, which an
  `enableIf` accepts. The tests read it in an `enableIf`, a range, a `let`, job outputs, a
  loop's `until` for a body Step, and a loop's `while`, `initial`, `next`, and output
  `value` and a body Step for a Step the loop depends on. At run time, with no retries in
  `openjd run`, so that a Task's first failure is final: one failing Task of a fan-out, or
  every Task, is caught, the Step's other Tasks run, and its dependent runs; a Task that
  exits non-zero, reaches its `timeout`, prints a directive with an undeclared name, leaves
  a `ONCE` output unreported, or fails on a format string resolved when it starts is caught;
  a Step with zero Tasks has a `TaskFailed` of `[]`; `onFailure: FAIL` written out still
  blocks the dependent; a dependent fans out over the failed Tasks or reads a single Task's
  `bool`; the outputs are `null` if a Task failed finally, even one that reported a value
  before failing, and full lists, with `TaskFailed` all `false`, when none did; every Step
  after a caught failure runs (`3.9--continue-job-succeeds`, which can't check the run's
  exit status, since the runner can't assert that a run succeeded); a skipped Step's
  `TaskFailed` is `null`; a range that fails at step input binding is not caught; both Tasks
  of a failed chunk are marked failed; a body Step's caught failure lets its loop go on, and
  a loop output collects its `TaskFailed`; and a job output that sums a caught Step's `null`
  output fails the run, while one that guards with `TaskFailed` is accepted and lets a later
  Step run. The failing one also reads a Step that runs only after the caught failure, so an
  implementation that fails the producer Step instead doesn't pass it. Neither test can show
  that the job output itself decided the run's exit status (the runner can't assert that a
  run succeeded, and *Ambiguities* item 5 leaves open whether dependents may be dispatched
  before a job output is evaluated).
- **Loop schema** (`1.1--loop-*`, `job_templates/3.8--*`, `3.8.1--*`, `3.8.2--*`,
  `3.8.3--*`): gating; no `script` on a loop; names unique across
  top-level Steps, loops, and body Steps (also across two loops, and a loop and its own body
  Step); top-level Steps depend only on top-level Steps; a loop's `enableIf`, `while`, and
  `until` are expression fields of type `bool`, so a value written with `{{ }}` is rejected,
  as are a `while` or `until` of type `int` or `STRING` (with a valid companion that
  compares a `STRING` in `while`), a loop `enableIf` of type `STRING`, and a `null` loop
  `enableIf`, and a YAML bool literal is accepted in each of them; exactly one of `while`
  and `until`; `maxIterations` required, 1 to 1,000, from `Param.*` but not from `Steps.*`
  or `Loop.*`; no nested loops; a non-empty, acyclic body whose dependencies stay inside it;
  `while` can't read body Steps; 1 to 32 variables, unique, not named `Iteration` or `Param`, with no
  `unit`, `initial` without `Loop.*` and only from the loop's dependencies, `next` with the
  variable's type; constraint properties valid for the type (all 12 types; none on `BOOL`,
  none from another type, `minValue` not above `maxValue`); `PATH` variables through
  `RawLoop.*` in TEMPLATE scope; 1 to 32 loop outputs, which need `value` and `collect`
  (`LAST` or `APPEND`, not `ONCE`, `APPEND` only for a list, its value of the element type),
  with unique names, `LAST` scalar and `APPEND` list types, the `unit` rules, and constraint
  properties valid for the type.
- **Loop scopes** (`job_templates/3.8.4--*`): a body Step reads the loop's dependencies, but
  not other outside Steps nor body Steps it doesn't depend on; `until`/`next`/`value` read
  any body Step; outside Steps and job outputs read loop outputs, never body Steps, and
  need a dependency on the loop; `Loop.*` only in the loop and its body (not in the loop's
  `enableIf` or `maxIterations`, a top-level Step, a job output, or a Job Environment), and
  only the loop's own variables; no `TaskParam` of a loop without a `parameterSpace`, and no
  undeclared outputs of a loop.
- **Loop strands** (`job_templates/3.8*--*parameter-space*`, `*loop-param*`,
  `3.8.4--loop-taskparam-path-in-template-scope`, `jobs/3.8.5--strand*`; RFC 0013 §Strands
  and Design Choice 13): a loop may have a `parameterSpace` with `INT`, `STRING`, and `PATH`
  parameters and a `combination`, but no `CHUNK[INT]` parameter (the test lists
  `TASK_CHUNKING`); its ranges read the `Output`, `TaskParam`, and `TaskFailed` of the
  loop's dependencies, and not another Step, a body Step, `Loop.Param.*`, or a loop
  variable. `Loop.Param.*` and `RawLoop.Param.*` are read in the body and in `while` and,
  unlike other `Loop.*` values, in `initial` (which still can't read `Loop.Iteration` or a
  variable), but not in the loop's `enableIf` or `maxIterations`, an `environment:` entry,
  or a Step after the loop; neither is available in a loop without a `parameterSpace`, and
  `Loop.Param.*` must name a declared parameter. A `PATH` one is read only through
  `RawLoop.Param.*` outside format strings resolved on the worker host (a body Step's `let`,
  the loop's `initial` and `until`), as is a `PATH` loop parameter's `TaskParam` in a
  consumer's `let`. A loop with strands may not have a `LIST[LIST[INT]]` output, under
  `LAST` or `APPEND`, nor a `LAST` output with `while`, but may have a `LIST[LIST[INT]]`
  variable; its `LAST` `INT` output is a `list[int]` (`sum` accepts it and `range` doesn't)
  and its `APPEND` output a list of lists; `Steps.<L>.TaskParam.*` is available to a
  consumer and a job output, and `TaskFailed` is not. At run time: strands with their own
  number of iterations, their own `Loop.Iteration`, `Loop.Param.*`, and variables from their
  own `initial`; ragged `APPEND` lists; outputs and `TaskParam` in the space's order, also
  for `A * B`; strands from a job parameter at Job creation, from a dependency's output, and
  from a `CONTINUE` dependency's failed Tasks; zero strands, with `[]` outputs and no
  `minLength` check; a zero-iteration strand of a `while` loop, contributing `[]`, and its
  `minLength` failing the loop when the loop's dependencies are satisfied, before another
  strand's second iteration; a strand reaching `maxIterations`, a failed body Task in one
  strand, and a `fail(...)` in one strand's `next`, each failing the loop; an error in the
  space, and an `initial` that fails for one strand, failing Job creation when known then
  (each with a `-runs` companion) and the loop at binding otherwise; a skipped loop's `null`
  outputs and `TaskParam`; a body Step's `enableIf`, range, and Step Environment reading
  `Loop.Param.*`; a chunked body Step per strand; a caught failure in one strand; a consumer
  that fans out over `TaskParam` and indexes the outputs; a mapped `PATH` loop parameter; a
  list range that repeats a value, giving one strand per element with its own outputs
  (`3.8.5--strand-repeated-range-value`); and the 1 MiB floor on loop values held per
  strand, for two strands and for 16, which a limit on the whole loop's values may not
  refuse (`3.8.5--strand-loop-values-1mib-each-many-strands`, which assumes a strand limit
  of at least 16). No test depends on the order in which strands run: an expected marker
  comes only from a strand that must run.
- **Running loops** (`jobs/3.8.5--*`): `until` after each iteration, with `APPEND`
  history, `LAST` final value, and `Loop.Iteration` from 0; `while` before each iteration,
  including zero iterations (`LAST` is `null`, `APPEND` is `[]`), and an `APPEND` output's
  `minLength` checked against `[]` after zero iterations, failing the loop, and checked only
  then, even where everything it depends on is known at template validation
  (`job_templates/3.8.5--zero-iteration-min-length-not-checked-at-validation`); a two-Step
  body whose check drives `next`; every `next` reading the old values (a swap); `until`
  true skips `next`; the bound fails a loop that would continue, from a literal or a
  parameter, but not one whose condition ends it in the last allowed iteration; a failed
  body Step, a `fail(...)` in `next` or in a loop output `value`, and a loop variable
  constraint violation, including one from `next` at the final boundary of a `while` loop
  that `while` would have ended, each fail the loop and stop its iterations and its
  dependents; a body fan-out from a loop variable with its own Tasks per iteration; a
  fan-out after the loop over an `APPEND` output; a skipped loop's `null` outputs; a body
  Step skipped in some iterations; body Steps reading the loop's dependency; and a job
  output from a loop output, valid and failing. Loop binding: `maxIterations` from a
  parameter outside 1 to 1,000, and an `initial` that reads only parameters and fails,
  fail Job creation (with a valid companion); an `initial` that fails, is `null`, or
  violates a constraint, and a first `while` that fails or is `null`, fail the loop before
  iteration 0. At the boundary, a `fail(...)` in `until` or `while`, a `null` `until`,
  `while`, `next`, or loop output `value`, a `LAST` output's constraint, an `APPEND`
  output's `item` constraint or `maxLength`, and its `minLength` when `until` or `while`
  ends the loop fail the loop. A body Step whose range fails at
  the start of an iteration fails the loop. Size: loop values totaling exactly 1 MiB are
  accepted, with each `APPEND` element counted on its own and replaced loop variable and
  `LAST` output values not counted. A `RANGE_EXPR` loop output's `maxLength` and loop
  variable's `minLength`, checked against both the value as written and its canonical form,
  fail the loop (`3.8.5--loop-*-range-expr-*`), with `3.8.5--loop-range-expr-format-string-fits`
  as the valid companion.

## Conventions in this directory

- **Extensions.** Every Job Template lists `EXPR`, `ENV_PARAMS`, and `CONTROL_FLOW` (plus
  `TASK_CHUNKING`, `WRAP_ACTIONS`, or `FEATURE_BUNDLE_1` for a format-string amount `min` or
  action `timeout`, where needed) unless the test is about gating or, as
  `jobs/3.7.1--directive-without-control-flow-is-ordinary-output`, about a Job without
  `CONTROL_FLOW`, because a Job Template that lists
  `CONTROL_FLOW` must also list `ENV_PARAMS` and `EXPR` (RFC 0011 §Extension name and
  dependencies). Environment templates used under `environments:` list only what they need,
  so some of them don't list `ENV_PARAMS`.
- **Observing values portably.** Output values are never asserted from a CLI's own
  printing of outputs. A consumer Step that depends on the producer prints them:

  ```python
  import json; print('GOT:' + json.dumps(json.loads({{repr_py(repr_json(Steps.P.Output.V))}})))
  ```

  `repr_json` renders the value and the `json.loads`/`json.dumps` round trip normalizes
  whitespace, so the expected line (`GOT:[1, 2]`, `GOT:"a=b"`, `GOT:true`) doesn't depend
  on `repr_json`'s spacing. Float results are checked through arithmetic that gives a
  non-integral result (`Steps.P.Output.V + 0.5`), because how an integral float prints
  is not pinned down for output values (see *Ambiguities*). `PATH` values are printed with
  `repr_py`, which accepts both `path` and `string`.
- **Job outputs aren't printed by any template**, so execution tests only check that a
  failing job output fails the run and that valid (or `null`) job outputs don't affect a
  successful one. Their values are left to implementation tests.
- **Failures.** A run that must fail is `.invalid.test.yaml`. Where the test also asserts
  output (a forbidden marker, a logged line), it uses `expected.taskFailure` instead. Where
  a runtime that wrongly ignored the line under test would still fail the Task for a
  missing value, the output is declared `collect: LAST` and the producer first prints a
  valid directive for it, so only the line under test can fail the run. (The
  `indented-directive-not-recognized` and `chunk-task-missing-value` tests rely on the
  missing value on purpose.)
- **Loop failures.** A loop that must fail at run time is asserted with
  `expected.taskFailure` and markers, not `.invalid.`: the iteration markers it must print
  (`IT_0`, ...) show the template was accepted and how far it ran, and the forbidden ones
  show where it stopped. A test of the bound makes its condition true a little after
  `maxIterations` (for example `until: Loop.Iteration >= 4` with `maxIterations: 3`), so a
  runtime that ignored the bound succeeds and prints a forbidden marker instead of hanging.
  Only `3.8.5--job-output-from-loop-output-fails` is `.invalid.`, as the other job output
  failure tests are, with `3.8.5--job-output-from-loop-output-valid` as its companion.
- **Markers are built at run time** (`print('C_' + 'RAN')`) so that a forbidden or
  expected marker never appears literally in the template, in case a runner logs the
  command line. Directive lines that are asserted in the log are built the same way. No
  expected or forbidden marker is a substring of another line the same template prints
  (`X_0`, not `T_0`, beside `IT_0`).
- **Timing.** `3.7.1--invalid-directive-cancels-at-once` sleeps 30 s after an invalid
  directive and forbids the line printed after the sleep, so a runtime that waits for the
  Action to exit instead of canceling it fails the test by printing that line. A runner
  timeout under 30 s only saves time; it isn't needed to catch the failure. `3.7.1--file-read-when-directive-processed` waits 3 s after
  printing a flushed `@` directive before overwriting the file.
- **Platform.** Actions use `python -c`. Tests that need symbolic links or POSIX path
  mapping are `runOn: [posix]`. Path mapping uses one rule, `/mnt/submit` (submission,
  `source_path`) to `/worker/root` (worker, `destination_path`): a Task reports
  `/worker/root/...`, `RawOutput` is `/mnt/submit/...`, and `Output` maps forward to
  `/worker/root/...` again. `3.7.1--path-nested-rules-no-inverse` and
  `3.7.1--path-dotdot-no-stored-form` use rules of their own.
- **Temporary files.** The `@` file escape tests create one small file with
  `tempfile.mkstemp` that the cancelled Action can't remove.
  `3.2--skipped-step-keeps-chain-order` passes a marker through a file in the system temp
  directory, so it requires the Steps to run on one host, as with `openjd run`.

## Not covered

- Some of RFC 0010's per-Step work as it moves into a Step's Environment selection under
  `CONTROL_FLOW` (RFC 0011 §`<Environment>` items 3 and 8): `exclusiveGroup`, a non-literal
  `default` that a Step takes, the 1024-character limit on a value, constraint 7 for an
  attached Environment other than one named like a Job Environment, and a known-enabled
  Step's combined host-requirement conflict at template validation, which `ENV_PARAMS`'s own
  tests check only at Job creation (this directory tests the `WRAP_ACTIONS` single-layer
  rule at template validation, in `job_templates/4--wrap-single-layer-step-known-enabled`).
  The tests probe the
  deferral with the checks listed under *Environments and Environment selection*, and the
  `ENV_PARAMS` tests cover the checks themselves. A validator given the Environment
  Templates checks an external entry's keys and values before Job creation, but `openjd
  check` is not given them, so the tests check external entries only at run time.
- Which Step Environments a Step enters deciding which Sessions may run its Tasks (RFC 0011
  §`<Environment>` item 7): Session reuse is a scheduler decision with no definite output in
  `openjd run`.
- A `null` value for `while` or `until`. It is an error, but alone it gives the same result
  as an implementation that read it as an omitted field, which rejects a loop with neither
  `while` nor `until`, and beside the other of the two it also breaks the rule that a loop
  has exactly one of them. The `null` value tests are for `enableIf`, which may be omitted.
- For `onFailure: CONTINUE`: a canceled Task, which is not caught; a Task on a lost host, or
  one that a scheduler stops on its own account, which is caught; an Environment that a
  Session can't enter; retries of a caught failure, before and after it is consumed; when a
  failure counts as final under a scheduler's retries; a scheduler's display of a succeeded
  Step or Job with failed Tasks; the null-discard warning for a `CONTINUE` Step's outputs; a
  Job failed by a job output staying failed after a retry; an Environment's `onExit` failure,
  which is outside `onFailure`; and a subspace dependency on a caught Task with
  `TASK_DEPENDENCIES`.
- Re-runs and retries, including the recovery of a loop, which is `FAILED` until every
  failed body Step instance of the iteration in progress has succeeded after a retry or
  requeue of its Tasks and then returns to `RUNNING`, and the rule that no recovery
  follows a final loop failure, committed-value display, forwarding, and
  `PENDING_INPUTS`/`SKIPPED` state reporting, including whether a pending Step's Tasks and
  host requirements are known: scheduler behavior that `openjd run` can't show portably.
- *When* a Step fails at step input binding after Job creation. Evaluating a group as soon as
  its inputs are concrete is a SHOULD, an early and a late failure end the same way (the Step
  never runs and the run fails), and the RFC doesn't say whether Steps independent of a failed
  Step keep running, so no marker can portably show the time.
  `7.4--failure-with-pending-remaining-group` asserts only the failure; the Job-creation case,
  which is a MUST, is `7.4--static-group-fails-job-creation`.
- Which error is reported when several materialization groups of a Step become evaluable at
  once and more than one would fail: the RFC fixes the order (enablement, Task enumeration,
  host selection, Task graph, remaining), but message text is not portable.
- The validation *warning* for a conditional Step's `null` discarded by EXPR: warnings
  don't change `openjd check`'s exit status.
- Line-limit and value-size *rejection* above 64 KiB / 1 MiB: runtimes MAY accept more,
  so only the floors are tested.
- Reading `@` files with the Action user's access (needs a cross-user setup), and FIFOs
  (a runtime that blocks would hang the runner).
- A scheduler's Task-count limit, and `TASK_DEPENDENCIES` composition.
- For loops: Session reuse across iterations, a scheduler's display of iterations, re-runs
  of body Tasks that have already succeeded (the Task stays `SUCCEEDED` under RFC 0012
  §Retries and re-runs, so a re-run never fails the loop and the iteration boundary does
  not wait for it), a
  scheduler's limits on total Tasks or body Step instances, how a loop and its body Steps
  count as Steps of the template (the base specification sets no limit on the number of
  Steps), and chunked body Steps in a loop without strands (`3.8.5--strand-chunked-body-step`
  covers one with strands).
- For loop strands: the order and pace at which a scheduler runs strands, which `openjd run`
  fixes (it runs them one after another); whether the other strands go on, or are held,
  after a recoverable failure in one, which needs retries; a scheduler's limit on strands,
  and its limits on instances and Tasks counted across strands; which strand's failure is
  reported when two would fail; and a job output that reads only a loop's `TaskParam` being
  evaluated when the loop's start group fails for a strand after strand enumeration (RFC
  0011 §Job outputs item 4): the run fails either way, and `openjd run` reports a job
  output's value only in message text, which is not portable.
- The loop rules of `openjd run`, which are CLI-specific: `--tasks` and `--task-param` are
  rejected whenever the selected Step is a loop, an explicitly given `--maximum-tasks` is
  rejected with `--step` naming a loop, and otherwise `--maximum-tasks` applies to each body
  Step instance, so a body Step instance that does not run all its Tasks stops the loop
  before its boundary.
- `Steps.*` in `parameterDefinitions`: no field there is a format string.
- A directive in a Job Environment's `onExit`, because whether a failed `onExit` fails a
  run whose Tasks succeeded is base-spec behavior the RFC doesn't settle.
- `"1-{{N}}"` with `N = 0`: the RFC notes implementations disagree on `1-0`.
- `combination` may not reference `Steps.*` (RFC 0011 §Task parameter ranges): `combination` is not
  a format string, so `{{Steps.P.Output.X}}` there is a syntax error like any other
  malformed `combination`. A template can't fail this rule without failing an existing
  base-spec rule first, so a test would not show the rule is enforced.
- A referenced Step must have an `<Identifier>` name (RFC 0011 §Validation item 2): EXPR parses
  `Steps.Find-Frames.Output.N` as `Steps.Find - Frames.Output.N`, which fails as an unknown
  Step `Find` and an unknown root `Frames`, rules that are already tested. No reference can
  name a non-`<Identifier>` Step, so the rule can't be violated distinctly.
  (`7.3.1--non-identifier-step-name-unreferenced` checks that such a Step is still valid.)

## Ambiguities found while writing these tests

Items 9 and later concern loops (RFC 0013).

1. **Path reverse mapping (RFC 0012 §Path values).** When the Session has rules, there are two
   MUSTs: the stored value MUST be in the submission path context, and forward mapping it
   MUST give back the reported path; "If the runtime can find no such form, the value is
   invalid." A worker-only path under no rule's `destination_path` round-trips if stored
   unchanged, but it has no submission-context form, so these tests read it as invalid.
   `3.7.1--path-not-covered-by-rules`, `3.7.1--path-nested-rules-no-inverse`, and
   `3.7.1--path-dotdot-no-stored-form` take that reading, which agrees with the reference
   inverse (steps 4 and 5) and its nested-rules example. The RFC could state it more
   directly, for example by saying that a value under no rule's `destination_path` has no
   submission-context form. RFC 0012 keeps `..` components uncollapsed, as forward mapping
   does, and the last two tests rely on that too: with collapsing, the submission-context
   form `/s/p/../p/x/f` would round-trip for the nested rules, and `/mnt/x/../p/f` would be
   stored as `/s/f`. The stored forms asserted in the other path tests are those of the
   reference inverse.
2. **Type of `RawOutput` for `PATH` (RFC 0011 §The `Steps.*` scope).** RFC 0011 says
   `RawOutput` has the same type as `Output` (`path`), while EXPR types `RawParam` of a
   `PATH` parameter as `string` because a submission path may not parse on the local OS.
3. **Float formatting of output values (RFC 0012 §Processing a directive).** EXPR §1.3.4
   preserves a float's original text when it is copied; RFC 0012 doesn't say whether that
   applies to a reported `3` or `3.50`.
4. **Iteration order of a chunked list range (RFC 0012 §Chunked Steps)** such as
   `[5, 1, 3, 2]`: list order or the sorted order chunks are formed in. RFC 0011
   §Reductions item 1 now gives list order, however the Tasks are grouped into chunks.
   `3.7.1--chunk-list-range-alignment` still checks alignment only.
5. **Job output failure timing (RFC 0011 §Job outputs).** Whether Tasks that depend on the
   producer may be dispatched before the job output is evaluated.
   `2.17--job-output-fails-after-step` only asserts that the run fails.
6. **Directive coercion vs. parameter parsing (RFC 0012 §Processing a directive).** BOOL
   job parameters accept `1`; EXPR coercion has no `int` to `bool`. The tests follow
   RFC 0012's EXPR coercion rule (`B=1` is invalid; `N="12"` is the INT 12).
7. **The 64 KiB line floor (RFC 0012 §Limits)**: resolved. RFC 0012 now says the floor
   doesn't count the line terminator, which is what `3.7.1--directive-line-64kib` assumes
   with its line of exactly 65,536 bytes before the terminator.
8. **`@` file read time (RFC 0012 §File values)**: no bound on how soon a runtime must
   process a flushed line.
9. **Other body Steps after a failure (RFC 0013 §Failure).** RFC 0013 lets instances of
   the same iteration that don't depend on a failed one keep running. Tests forbid only
   markers of dependents of the failed instance and of later iterations.
10. **Iteration order is not observed directly (RFC 0013 §Iterations).** That iteration
    `N + 1` starts only after iteration `N` ends is implied by the values the tests check
    (each iteration reads `next` from the one before), not by timing.
11. **A loop's own failure is not a Task failure (RFC 0013 §Failure).** A boundary error or
    the bound fails the loop, not a Task, but `openjd run` reports it as a failed run,
    which `taskFailure` accepts; its exit-code check is not used.

## Running the tests

`CONTROL_FLOW` is an unreleased extension, so the runner's default pattern skips this folder (see
[Unreleased Extensions](../../README.md#unreleased-extensions)). Name the folder to run it. From the repo root:

```bash
# Run just the CONTROL_FLOW extension tests
uv run conformance-tests/run_openjd_cli_tests.py 2023-09/CONTROL_FLOW

# Run only the job execution tests
uv run conformance-tests/run_openjd_cli_tests.py 2023-09/CONTROL_FLOW/jobs

# Run the tests whose names contain "chunk"
uv run conformance-tests/run_openjd_cli_tests.py '*/CONTROL_FLOW/*/*chunk*'

# Run every test, including those of every unreleased extension
uv run conformance-tests/run_openjd_cli_tests.py --include-unreleased
```
