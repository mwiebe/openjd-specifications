* Feature Name: Service Daemons
* Author(s): Mark Wiebe <[mwiebe](https://github.com/mwiebe)>
* RFC Tracking Issue: (not yet filed)
* Start Date: 2026-12-04
* Specification Version: 2023-09 extensions ENV_DAEMON and COLOCATED_SERVICE
* Accepted On: (pending)
* Depends On:
  * RFC 0002, Model Extensions (https://github.com/OpenJobDescription/openjd-specifications/issues/57)
  * RFC 0005, Expression Language (`EXPR`) (https://github.com/OpenJobDescription/openjd-specifications/issues/112),
    which both extensions require, `COLOCATED_SERVICE` through `SERVICE`
  * RFC 0009, Service (`SERVICE`) (https://github.com/OpenJobDescription/openjd-specifications/issues/193), which
    `COLOCATED_SERVICE` extends and requires, and whose health check `ENV_DAEMON` uses without requiring it
  * RFC 0010, Environment Parameters (`ENV_PARAMS`)
    (https://github.com/OpenJobDescription/openjd-specifications/issues/209), which `COLOCATED_SERVICE` requires
    through `SERVICE`, and which, where a document lists it, decides which Sessions enter an Environment, and so which
    Sessions run its daemon
* Related:
  * RFC 0008, Environment Wrap Actions (`WRAP_ACTIONS`)
    (https://github.com/OpenJobDescription/openjd-specifications/issues/132), whose wrap hooks this RFC extends to a
    daemon's actions

## Summary

Many Jobs need a long-lived helper process on the host where their Tasks run: a local asset cache, a license proxy, a
model loaded into GPU memory once and queried by every Task. Today a template starts one by hand in an Environment's
`onEnter`, and nothing waits for it to be ready, notices when it dies, or reliably stops it. This RFC gives such a
*daemon* two forms. With the `ENV_DAEMON` extension, an Environment's new `onDaemonRun` action runs a daemon in each
Session that enters the Environment, from after its `onEnter` until before its `onExit`, with the Tasks' own software
and Session working directory, with the health check that RFC 0009 defined for a Service and a count of restarts. With
the `COLOCATED_SERVICE` extension, an RFC 0009 Service with `placement: WITH_CONSUMERS` runs in a Session of its own on
each host that runs Tasks in its scope, so it can enter Environments of its own, such as a container with its own image,
and still serve its consumers on the same host, one instance per host shared by the Job's Sessions there.

Neither form is specific to one protocol: a ROS 2 co-simulation over DDS, analyzed in [its own
section](#ros-2-co-simulation-over-dds), keeps its runs apart with a discovery server run as a daemon or a Service, on a
port and through variables that the two forms already provide.

## Basic Examples

The first three examples use form A, the fourth form B, and the fifth both forms with RFC 0009 Services. [Choosing a
form](#choosing-a-form) says when to use which, and [ROS 2 Co-simulation over DDS](#ros-2-co-simulation-over-dds) works
through a robot work cell whose parts talk over DDS.

### An asset cache in a Step Environment

A render Step reads thousands of textures from shared storage. A cache daemon, started once per Session, fetches each
texture once and serves it to every Task in the Session from local disk. It listens on a Unix domain socket in the
Session's working directory, which the Tasks find through a variable the Environment sets. The cache prints
`openjd_service_ready` once it has loaded its index.

```yaml
specificationVersion: "jobtemplate-2023-09"
extensions: [ENV_DAEMON, EXPR]
name: "Render With Asset Cache"
parameterDefinitions:
  - name: AssetRoot
    type: PATH
    objectType: DIRECTORY
    dataFlow: IN
  - name: FrameEnd
    type: INT
    default: 240

steps:
  - name: Render
    parameterSpace:
      taskParameterDefinitions:
        - name: Frame
          type: INT
          range: "1-{{ Param.FrameEnd }}"
    stepEnvironments:
      - name: AssetCache
        variables:
          # Every Task in the Session reads textures through this socket.
          ASSET_CACHE_SOCKET: "{{ Session.WorkingDirectory }}/asset-cache.sock"
        healthCheck:
          type: STDOUT  # READY once the cache prints "openjd_service_ready: ..."
          readinessTimeoutSeconds: 120
        restartPolicy:
          maxRestarts: 2  # Relaunched in place; running Tasks keep running.
        script:
          actions:
            onEnter:
              command: asset-cache
              args: ["prepare", "--dir", "{{ Session.WorkingDirectory }}/cache"]
            onDaemonRun:
              command: asset-cache
              args:
                - "serve"
                - "--config"
                - "{{ Env.File.Config }}"
                - "--socket"
                - "{{ Session.WorkingDirectory }}/asset-cache.sock"
              cancelation:
                mode: NOTIFY_THEN_TERMINATE
                notifyPeriodInSeconds: 10
            onExit:
              # Runs after the daemon has stopped, so its statistics are complete.
              command: asset-cache
              args: ["report", "--dir", "{{ Session.WorkingDirectory }}/cache"]
          embeddedFiles:
            - name: Config
              type: TEXT
              data: |
                origin: {{ Param.AssetRoot }}
                cache_dir: {{ Session.WorkingDirectory }}/cache
    script:
      actions:
        onRun:
          command: bash
          args: ["-c", "render --frame {{ Task.Param.Frame }} --asset-socket \"$ASSET_CACHE_SOCKET\""]
```

The Step Environment gives every Session of `Render` its own cache, and a Session that runs a hundred frames loads the
index once. The cache runs inside every Environment entered before it, such as a queue's Conda Environment, so it can
use the same software as the Tasks. The socket's path is under the Session's working directory; on Linux and macOS a
Unix domain socket's path is limited to about 104 to 108 bytes, so a daemon on a host with deep working directories
should use a shorter path or a port.

### A model server on a loopback port

An inference Step classifies a million images. Loading the model into GPU memory takes a minute, so a daemon loads it
once per Session and every Task sends its batch to it over HTTP. The server speaks only TCP, so the Environment declares
a port. The runtime chooses its number when the Session enters the Environment, and the Environment hands it to the
Tasks through its `variables`, as it hands on anything else it provides. A `COMMAND` health check asks the server
whether the model is loaded.

```yaml
specificationVersion: "jobtemplate-2023-09"
extensions: [ENV_DAEMON, EXPR]
name: "Batch Image Classification"
parameterDefinitions:
  - name: BatchCount
    type: INT
    default: 1000

steps:
  - name: Classify
    hostRequirements:
      amounts:
        - name: amount.worker.gpu
          min: 1
    parameterSpace:
      taskParameterDefinitions:
        - name: Batch
          type: INT
          range: "1-{{ Param.BatchCount }}"
    stepEnvironments:
      - name: ModelServer
        ports:
          - name: http  # No number: the runtime allocates one on 127.0.0.1.
        variables:
          # The hand-off: only this Environment can read Env.Port.http, and the Tasks read the variable.
          MODEL_SERVER_URL: "http://127.0.0.1:{{ Env.Port.http }}"
        healthCheck:
          type: COMMAND
          readinessTimeoutSeconds: 300
        restartPolicy:
          maxRestarts: 1
        script:
          actions:
            onDaemonRun:
              command: model-server
              args: ["--model", "resnet-152", "--host", "127.0.0.1", "--port", "{{ Env.Port.http }}"]
            onDaemonHealthCheck:
              command: python
              args:
                - "-c"
                - |
                  import urllib.request
                  urllib.request.urlopen("http://127.0.0.1:{{ Env.Port.http }}/ready", timeout=5)
    script:
      actions:
        onRun:
          command: bash
          args: ["-c", "classify-batch --batch {{ Task.Param.Batch }} --server \"$MODEL_SERVER_URL\""]
```

### A license proxy for every Job of a queue

A queue administrator attaches an Environment Template whose daemon proxies a floating license server, so every Session
of every Job submitted to the queue has a local proxy, and no Job Template needs to know about it. The template lists
`ENV_DAEMON` and `EXPR`, but not `ENV_PARAMS`, so every Session enters it, and the Job Templates need list nothing. The
proxy prints `openjd_service_ready` once it has reached the license server, so the health check also works when a
container wrapper runs it.

```yaml
specificationVersion: "environment-2023-09"
extensions: [ENV_DAEMON, EXPR]
parameterDefinitions:
  - name: LicenseServer
    type: STRING
    default: "licenses.example.com:27000"
environment:
  name: LicenseProxy
  ports:
    - name: main
  variables:
    FOO_LICENSE_SERVER: "127.0.0.1:{{ Env.Port.main }}"
  healthCheck:
    type: STDOUT  # Not TCP_CONNECT, which may not be used where a wrapping Environment wraps the daemon.
  restartPolicy:
    maxRestarts: 3
  script:
    actions:
      onDaemonRun:
        command: license-proxy
        args: ["--listen", "127.0.0.1:{{ Env.Port.main }}", "--upstream", "{{ Param.LicenseServer }}"]
```

Without `ENV_PARAMS`, the Environment behaves as `activation: ALWAYS`, so with RFC 0009's Services the Service Sessions
of the Job Template's Services and of later attachments' Services run a proxy too, and cannot decline it; a template
that should run only in some Sessions lists `ENV_PARAMS` and uses RFC 0010's `activation`. On a queue that also attaches
a Docker Environment, the administrator attaches this one after it, so the proxy runs in the Tasks' container and they
reach it on its loopback interface. The Docker Environment must then define the daemon wrap hooks, or every Job whose
Sessions enter both is rejected. The proxy's command then runs in each Session's own image, so `license-proxy` must be
installed in every image that the queue's Jobs use, beside the licensed software that needs it. Attached before the
Docker Environment, the proxy would run on the host, where a Task in a container without host networking cannot reach
`127.0.0.1` of the host. So a queue-level daemon and a container wrapper work together in one of two ways, and this RFC
recommends the first: attach the daemon after the wrapper and install it in every image, which keeps each container's
network its own; or, where the images cannot all carry it, run the containers with host networking and attach the
daemon before the wrapper, so it runs on the host.

Each Session runs its own proxy, so a host that runs several Sessions at once has one license client for each. A proxy
that should be the license server's one client on a host for a Job is a `WITH_CONSUMERS` Service instead (form B),
which runs one instance on each host for each Job, shared by that Job's Sessions there.

### A detector in its own container beside a render

A render Step and a per-frame detector run on the same GPU host. They need different container images, which the queue's
Docker Environment provides through its `Image` Environment parameter, the name that [Environment Name
Conventions](../wiki/Environment-Name-Conventions.md) recommends. An `onDaemonRun` in one of the Step's Environments
would run in the render's container, so the detector is a `<Service>` instead, with `placement: WITH_CONSUMERS`: each
host that runs render Tasks gets its own detector instance, in a Service Session that enters the Docker Environment with
the detector's image. Only that host's Tasks, and the Environments there that read the detector, wait for it to be
READY.

```yaml
specificationVersion: "jobtemplate-2023-09"
extensions: [SERVICE, COLOCATED_SERVICE, ENV_PARAMS, EXPR]
name: "Render With Per-Host Detector"
parameterDefinitions:
  - name: FrameEnd
    type: INT
    default: 240

services:
  - name: Detector
    placement: WITH_CONSUMERS  # One instance on each host that runs Render Tasks.
    dependencies:
      # The queue's Docker Environment, configured for this Service's Sessions only.
      - environment: Docker
        parameters:
          Image: "example.com/detector:2.1"
          Gpus: "all"
    ports:
      - name: api
    healthCheck:
      type: TCP_CONNECT
      readinessTimeoutSeconds: 180
    restartPolicy:
      maxRestarts: 2
      completedTasks: KEEP  # A frame scored against an earlier instance is still valid.
    script:
      actions:
        onRun:
          command: detector
          args:
            - "serve"
            - "--listen"
            - "{{ join_host_port(Service.Detector.api.bindAddress, Service.Detector.api.port) }}"

steps:
  - name: Render
    dependencies:
      - service: Detector
      - environment: Docker
        parameters:
          Image: "example.com/render:5"
          Gpus: "all"
    parameterSpace:
      taskParameterDefinitions:
        - name: Frame
          type: INT
          range: "1-{{ Param.FrameEnd }}"
    script:
      actions:
        onRun:
          command: render-and-score
          args:
            - "--frame"
            - "{{ Task.Param.Frame }}"
            - "--detector"
            - "http://{{ join_host_port(Service.Detector.api.connectAddress, Service.Detector.api.port) }}"
```

The example needs a Docker Environment that lists `SERVICE`, defines RFC 0009's `onWrapService*` hooks, and makes a
Service's ports reachable, for example with host networking or by publishing `WrappedService.Ports` when it starts the
Service's container. The sample
[`docker-services-daemons.yaml`](../samples/v2023-09/environment_templates/docker-services-daemons.yaml) is one. It runs
a Service's `onRun` and `onHealthCheck` in a container of its own, defines RFC 0014's daemon hooks, which run a daemon
in a container that joins the network of the Session's container, and runs every other action of a Session in that one
container per Session. The sample
[`docker-detector-and-daemon.yaml`](../samples/v2023-09/job_templates/docker-detector-and-daemon.yaml) runs this example
under it with stand-in images, beside a form A daemon on the render's container's network. The repository's other Docker
sample, `samples/v2023-09/environment_templates/docker-env-params.yaml`, defines only RFC 0008's hooks and runs every
action with `docker exec` in one container per Session, so a queue that attaches it rejects this Job (§1.2.2 item 4).
Such a Docker Environment wraps the detector's actions with `onWrapServiceRun` and the render's with `onWrapTaskRun`. A
Docker Environment that derives a GPU amount from its `Gpus` parameter, as both Docker samples in this repository do,
adds one GPU to the combined host requirements of each side that sets it, and a host instance's amounts are reserved
apart from the render Session's, so each host needs two GPUs. To share one GPU, the template gives `Gpus` to one side
only and has the other reach the GPU some other way, which this specification does not provide. Each host runs at least
two containers (the sample runs four: the Service
Session's, the detector's, the render Session's and its daemon's), and the scheduler gives
each host's detector a `connectAddress` that the render's container reaches on that host.

### A driving simulator with both forms and RFC 0009 Services

This example runs a simulator built like [AlpaSim](https://github.com/NVlabs/alpasim) (see
[Motivation](#motivation)): one runtime per Task, which is a client of five gRPC servers. The servers' compute needs
differ widely, so the Job places them in three ways:

* The **controller** and **physics** servers are, in this example, cheap and installed in the runtime's image, so each
  is a form A daemon in a Step Environment of `Simulate`, one per Session, in the runtime's container.
* The **traffic** server is, in this example, also cheap but has an image of its own, so it is a form B Service with
  `placement: WITH_CONSUMERS`, one instance on each host that runs `Simulate` Tasks.
* The **renderer** and the **policy** (AlpaSim's driver) each need a GPU, so they are RFC 0009 Services with the
  default `ANY_HOST` placement: one instance each, on a GPU host the scheduler chooses, which every runtime of the Job
  reaches over the network.

The commands, image names, and flags below are illustrative, not AlpaSim's own; its wizard writes the real command
lines and a network configuration file for the runtime.

```yaml
specificationVersion: "jobtemplate-2023-09"
extensions: [SERVICE, COLOCATED_SERVICE, ENV_DAEMON, ENV_PARAMS, EXPR]
name: "Driving Policy Evaluation"
parameterDefinitions:
  - name: SceneDir
    type: PATH
    objectType: DIRECTORY
    dataFlow: IN
  - name: ShardCount
    type: INT
    default: 64

services:
  # The heavy servers: ANY_HOST, one instance each for the Job, on a GPU host.
  - name: Renderer
    dependencies:
      - environment: Docker
        parameters:
          Image: "example.com/sim-renderer:1"
          Gpus: "all"
    hostRequirements:
      amounts:
        - name: amount.worker.gpu
          min: 1
    ports:
      - name: grpc
    healthCheck:
      type: TCP_CONNECT
      readinessTimeoutSeconds: 600
    restartPolicy:
      maxRestarts: 2
      completedTasks: KEEP  # A finished rollout's logs stay valid.
    script:
      actions:
        onRun:
          command: renderer-server
          args:
            - "--listen"
            - "{{ join_host_port(Service.Renderer.grpc.bindAddress, Service.Renderer.grpc.port) }}"
            - "--scenes"
            - "{{ Param.SceneDir }}"
  - name: Policy
    dependencies:
      - environment: Docker
        parameters:
          Image: "example.com/sim-policy:1"
          Gpus: "all"
    hostRequirements:
      amounts:
        - name: amount.worker.gpu
          min: 1
    ports:
      - name: grpc
    healthCheck:
      type: TCP_CONNECT
      readinessTimeoutSeconds: 600
    restartPolicy:
      maxRestarts: 2
      completedTasks: KEEP
    script:
      actions:
        onRun:
          command: policy-server
          args: ["--listen", "{{ join_host_port(Service.Policy.grpc.bindAddress, Service.Policy.grpc.port) }}"]
  # A cheap server with an image of its own: one instance on each host that runs Simulate Tasks.
  - name: Traffic
    placement: WITH_CONSUMERS
    dependencies:
      - environment: Docker
        parameters:
          Image: "example.com/sim-traffic:1"
    ports:
      - name: grpc
    healthCheck:
      type: TCP_CONNECT
    restartPolicy:
      maxRestarts: 2
      completedTasks: KEEP
    script:
      actions:
        onRun:
          command: traffic-server
          args: ["--listen", "{{ join_host_port(Service.Traffic.grpc.bindAddress, Service.Traffic.grpc.port) }}"]

steps:
  - name: Simulate
    dependencies:
      - service: Renderer
      - service: Policy
      - service: Traffic
      - environment: Docker
        parameters:
          Image: "example.com/sim-runtime:1"
    parameterSpace:
      taskParameterDefinitions:
        - name: Shard
          type: INT
          range: "1-{{ Param.ShardCount }}"
    stepEnvironments:
      # The cheap servers that share the runtime's software: form A, one per Session, in its container.
      - name: Controller
        ports:
          - name: grpc
        variables:
          CONTROLLER_ADDRESS: "127.0.0.1:{{ Env.Port.grpc }}"
        healthCheck:
          type: COMMAND  # Not TCP_CONNECT: the Docker Environment wraps this daemon.
          readinessTimeoutSeconds: 60
        restartPolicy:
          maxRestarts: 2
        script:
          actions:
            onDaemonRun:
              command: controller-server
              args: ["--listen", "127.0.0.1:{{ Env.Port.grpc }}"]
            onDaemonHealthCheck:
              command: grpc-ready
              args: ["127.0.0.1:{{ Env.Port.grpc }}"]
      - name: Physics
        ports:
          - name: grpc
        variables:
          PHYSICS_ADDRESS: "127.0.0.1:{{ Env.Port.grpc }}"
        healthCheck:
          type: COMMAND
          readinessTimeoutSeconds: 60
        restartPolicy:
          maxRestarts: 2
        script:
          actions:
            onDaemonRun:
              command: physics-server
              args: ["--listen", "127.0.0.1:{{ Env.Port.grpc }}", "--scenes", "{{ Param.SceneDir }}"]
            onDaemonHealthCheck:
              command: grpc-ready
              args: ["127.0.0.1:{{ Env.Port.grpc }}"]
    script:
      actions:
        onRun:
          command: bash
          args:
            - "-c"
            - >-
              run-rollouts --shard "$1" --of "$2" --scenes "$3"
              --controller "$CONTROLLER_ADDRESS" --physics "$PHYSICS_ADDRESS"
              --traffic "$4" --renderer "$5" --policy "$6"
            - "run-rollouts"
            - "{{ Task.Param.Shard }}"
            - "{{ Param.ShardCount }}"
            - "{{ Param.SceneDir }}"
            - "{{ join_host_port(Service.Traffic.grpc.connectAddress, Service.Traffic.grpc.port) }}"
            - "{{ join_host_port(Service.Renderer.grpc.connectAddress, Service.Renderer.grpc.port) }}"
            - "{{ join_host_port(Service.Policy.grpc.connectAddress, Service.Policy.grpc.port) }}"
```

How the parts of the Job may depend on one another:

1. **A Step on a Service, of either placement.** `Simulate` lists all three Services, which puts it in each one's scope.
   A `Simulate` Session enters `Controller` and `Physics` only once the Renderer, the Policy, and the Traffic instance
   on its host are READY, and runs Tasks only once both daemons are READY too. Every dependency between this Job's
   Steps and Services is of this kind, since the simulator's servers send no requests of their own.
2. **A `WITH_CONSUMERS` Service on an `ANY_HOST` one.** This RFC allows it: if the traffic server called the renderer,
   `Traffic` could list `Renderer` in its own `dependencies`, and §9.1 would put every Step in Traffic's scope into
   Renderer's, so the Renderer is running whenever a Traffic host instance is.
3. **An `ANY_HOST` Service on a `WITH_CONSUMERS` one.** This RFC rejects it, because the host the scheduler chooses for
   the `ANY_HOST` Service need run no instance of the other (see [An `ANY_HOST` Service does not depend on a
   `WITH_CONSUMERS` one](#an-any_host-service-does-not-depend-on-a-with_consumers-one)).
4. **A Service on a form A daemon.** No Service is given the address of the `Controller` or `Physics` daemon: a
   daemon's ports are readable only in its own Environment, here a Step Environment of `Simulate`, which hands them on
   only to that Step's Sessions.

The example needs what the detector example's Docker Environment needs, and also that it makes the Renderer's and the
Policy's ports reachable from other hosts, since they are `ANY_HOST`, and that it runs each Session's wrapped daemons
and Tasks in one container, as §4.3.1 recommends, so the runtime reaches the daemons on `127.0.0.1`. Because it wraps
the two daemons, it must also list `ENV_DAEMON` and define the `onWrapDaemonRun` and `onWrapDaemonHealthCheck` hooks, or
the Job is rejected when it is created. Each daemon's health check is a `COMMAND`, here a small program that waits for a
gRPC channel to connect, because a wrapped daemon has no `TCP_CONNECT` probe (see [A wrapped daemon has no `TCP_CONNECT`
probe](#a-wrapped-daemon-has-no-tcp_connect-probe)). The Docker Environment must also make the `SceneDir` path visible
in each container.

Each Renderer and Policy instance serves every runtime of the Job at once, so each must accept several runtimes as
clients, where AlpaSim's own deployments give each server one runtime as its client. Several copies of the renderer,
across which a runtime balances its requests as AlpaSim's does, are close to RFC 0009's "Replicated Services" [Future
Work](0009-service.md#future-work): a `replicas:` count that gives each consumer a list of `connectAddresses`. Sharing
the servers across Jobs is outside both RFCs: each Job that uses a Service gets its own instance, even one a queue
supplies (see [Services from Environment Templates](../wiki/How-Jobs-Are-Run.md#services-from-environment-templates)).

### Execution order

For a Session of the asset cache example, with a queue's Conda Environment `C`, the Step Environment `AssetCache`, and
Tasks `T1` and `T2`:

```
C.onEnter
  AssetCache.onEnter
  AssetCache.onDaemonRun (starts)
  health probe: "openjd_service_ready" -> READY
    T1.onRun                  (onDaemonRun runs alongside)
    T2.onRun
  AssetCache.onDaemonRun (canceled, NOTIFY_THEN_TERMINATE)
  AssetCache.onExit
C.onExit
```

For the detector example on two hosts, each with one Session of `Render`:

```
Host A                                Host B
------                                ------
[Service Session: Detector]           [Service Session: Detector]
  Docker.onEnter (detector image)       Docker.onEnter (detector image)
  Detector.onRun -> READY               Detector.onRun -> READY
[Session: Render]                     [Session: Render]
  Docker.onEnter (render image)         Docker.onEnter (render image)
    T1.onRun -> Detector on A             T3.onRun -> Detector on B
    T2.onRun -> Detector on A             T4.onRun -> Detector on B
  Docker.onExit                         Docker.onExit
[Service Session: Detector]           [Service Session: Detector]
  Detector.onRun (canceled)             Detector.onRun (canceled)
  Docker.onExit                         Docker.onExit
```

Host B's Render Session may enter its Docker Environment before host B's Detector is READY, but enters no Step
Environment of Render and runs no Task until then, and host A's Tasks never wait for host B's Detector.

## Motivation

A Task often needs a process that outlives it but lives no longer than the work on its host. Examples from production
pipelines:

1. **Local caches.** An asset or texture cache that fetches each file from shared storage once and serves it to the
   Tasks of a Session, or a package cache that a Conda or pip install reads from.
2. **Loaded models and scenes.** An inference server that loads a model into GPU memory once, or a DCC or renderer in
   server mode that loads a scene once, queried by every Task that runs on the host. Loading takes tens of seconds to
   minutes, and a Task that does its work in seconds would spend most of its time loading.
3. **License proxies.** A local proxy for a floating license server, which keeps a license checked out across the
   Tasks it serves, or gives the license server one client per host for each Job.
4. **Telemetry.** A metrics or log shipper, or a GPU monitor, that records what the Tasks do.
5. **Session coordinators.** A process that several Tasks of a Session talk to over a local socket, such as a database
   of results built up across the Session's Tasks.

All of these exist today, and template authors write them by hand. The usual pattern starts the process in an
Environment's `onEnter` with `nohup` or `&`, records its process ID, in a file or with `openjd_env`, and kills it in
`onExit`. That pattern has four problems. Nothing waits for the process to be ready, so the first Task races it. Nothing
notices when it dies, so later Tasks fail one after another without a cause in the log. Nothing reliably stops it: an
`onExit` that stops it must find the process ID it recorded and hope it is current, and a process left behind by a
canceled or failed Session can outlive it. And its output is lost or mixed into `onEnter`'s, with no way to tell it
apart.

RFC 0009's `<Service>` solves these problems for a process that a Job's Tasks reach over the network: it is started
before the Tasks, probed for readiness and health, relaunched by a restart policy, and stopped with its scope. It is
the wrong shape for these examples, though. A Service has one instance for its scope, on a host the scheduler chooses,
so a cache or a loaded model on a different host from the Tasks does not save them the time or the transfer that it
exists to save. RFC 0009's Future Work names this gap as "Co-located Services": a daemon on the same host as the Tasks
that use it needs a different lifecycle and a different endpoint model from a Service's.

Two forms cover the examples. The first is the common one: the daemon uses the same software as the Tasks, and runs in
their Session. It can then share the Session's working directory with them, reach them over a Unix domain socket, and
amortize its start-up over every Task the Session runs, which is the reason `stepEnvironments` exist. An Environment
is already the place for "set up once per Session, tear down after", and RFC 0010 already decides which Sessions enter
an Environment. The daemon is one more action of the Environment.

The second form is for a daemon that needs software of its own. A render and a detector that run in different container
images cannot share a Session: a Docker Environment runs every action of a Session in one container. A Service Session
already enters Environments of its own, with its own Environment parameters, as RFC 0009 lets a Service ask for its own
software. What it lacks is a placement on the consumers' host. `placement: WITH_CONSUMERS` adds it.

Some applications are built from several daemons of different kinds, and need both forms and RFC 0009's Services at
once. [AlpaSim](https://github.com/NVlabs/alpasim), an open-source autonomous-vehicle simulator, is one runtime and a
set of gRPC server daemons (a renderer, a driver policy, a vehicle controller, a physics model, and a traffic simulator,
some of which a run may skip) whose only client is the runtime. The runtime drives the simulation loop over a batch of
rollouts and balances its requests across copies of each server
([DESIGN.md](https://github.com/NVlabs/alpasim/blob/main/docs/DESIGN.md)). Its repository configures them to run
together on one machine under Docker Compose, each in its own container, or on a cluster under Slurm. Its design ranks
their compute needs, in general, as policy, then renderer, controller, traffic, and physics. On a farm, the servers low
in that ranking belong beside each runtime, and the policy and the renderer on GPU hosts of their own. [A driving
simulator with both forms and RFC 0009 Services](#a-driving-simulator-with-both-forms-and-rfc-0009-services) shows such
a Job.

Robotics co-simulation has the same shape, with a protocol that finds its peers on its own. A robot work cell, such as
an arm that picks parts from a conveyor, is tested by running its physics simulator, its arm controller, models of its
PLC, camera, and conveyor, a test driver, and a recorder together as ROS 2 nodes that exchange messages each control
cycle, several of them in container images of their own. ROS 2's default middleware, DDS, discovers peers by multicast
within a numbered domain, so two such runs on one host or one subnet join each other's graph unless something keeps
them apart. [ROS 2 Co-simulation over DDS](#ros-2-co-simulation-over-dds) maps such a cell onto the two forms and RFC
0009, and shows the pattern that keeps runs apart.

### How common these needs are

Each of the five needs above is a pattern in common tools rather than one company's way of working: per-node caches such
as CernVM-FS, or the cache daemons of DCC asset systems; inference servers such as Triton or vLLM run beside batch
clients; FlexLM-style license proxies; node-local log shippers. Kubernetes added native sidecar containers in 1.28, and
Nomad added sidecar tasks, because the same need arose for every kind of workload (see [Prior Art](#prior-art)). In
OpenJD the need shows as Environments with `nohup` in their `onEnter`, such as the Step Environment of the
[job_env_daemon_process](https://github.com/aws-deadline/deadline-cloud-samples/tree/mainline/job_bundles/job_env_daemon_process)
sample in AWS Deadline Cloud's samples repository, which starts a Python daemon with `nohup ... &`, passes its process
ID to the Tasks and `onExit` with `openjd_env`, and kills it with `kill -9` in `onExit`.

## Specification

The normative text of these extensions is the wiki edits in this pull request: [Template
Schemas](../wiki/2023-09-Template-Schemas.md), [Expression Language](../wiki/2026-02-Expression-Language.md), and [How
Jobs Are Run](../wiki/How-Jobs-Are-Run.md). This section summarizes each change and links to the wiki section that holds
the formal text; where the two differ, the wiki governs. A section number (§) in this RFC refers to Template Schemas
unless another page is named.

### Terminology

| Term | Definition |
|------|------------|
| **Daemon** | The long-lived process of an Environment's `onDaemonRun` action, run in each Session that enters the Environment ([§4.6](../wiki/2023-09-Template-Schemas.md#46-environment-daemons-extension-env_daemon)). |
| **Instance** | One launch of `onDaemonRun`, as one launch of a Service's `onRun` is an instance of the Service. A relaunch creates a new instance. |
| **UNREADY / READY / UNHEALTHY / FAILED** | The states RFC 0009 defines for a Service ([Service lifecycle](../wiki/How-Jobs-Are-Run.md#service-lifecycle)), used for a daemon with the same meanings, except that a FAILED daemon fails its Environment and its Session ([§4.6](../wiki/2023-09-Template-Schemas.md#46-environment-daemons-extension-env_daemon) item 5). |
| **Placement** | Where the scheduler runs a Service: `ANY_HOST`, RFC 0009's one instance on a host it chooses, or `WITH_CONSUMERS`, an instance on each host that runs Tasks in the Service's scope ([§9.10](../wiki/2023-09-Template-Schemas.md#910-serviceplacement-extension-colocated_service)). |
| **Host instance** | For a `WITH_CONSUMERS` Service, its instances on one Worker Host, with their Service Sessions, state, and count of restarts. |
| **Form A, form B** | Used in this RFC only: the daemon of an Environment (`ENV_DAEMON`), and the Service placed with its consumers (`COLOCATED_SERVICE`). |

### Choosing a form

The two forms differ in where they live, form A in `<Environment>` and form B in `<Service>`, but an author's first
question is which one to use. Two things decide it. Does the daemon run the Tasks' own software, or a stack of its own?
And should a Job's Sessions on one host share one instance? Form A runs one daemon in each Session, so a host that runs
several Sessions of a Job at once runs one for each, while form B runs one instance on each host for each Job. A daemon
with software of its own is form B; so is one that the Sessions on a host should share, such as a license proxy that
should be the server's one client per host or a model that should be in a GPU's memory once, even when it could use the
Tasks' software, which its Service Session can enter too. Every other daemon is simpler in form A.

| How many instances | With the Tasks' software | With software of its own |
|---|---|---|
| One in each Session | Form A | None in this RFC (see [Future Work](#future-work)) |
| One on each host for each Job, shared by its Sessions there | Form B, whose Service Session enters the Tasks' Environments | Form B |
| One for the Job, on a host the scheduler chooses | RFC 0009 `ANY_HOST` Service | RFC 0009 `ANY_HOST` Service |

A Job can use all three rows at once, as the driving simulator example does, within the rules of [How the forms
combine with RFC 0009 Services](#how-the-forms-combine-with-rfc-0009-services).

### Extension names and the documents that list them

[§1.1](../wiki/2023-09-Template-Schemas.md#11-job-template) item 3 adds two extension names. `ENV_DAEMON` gives an
Environment a daemon, and requires `EXPR`. `COLOCATED_SERVICE` adds `placement` to a Service, and requires `SERVICE`,
and so `EXPR` and `ENV_PARAMS`. `ENV_DAEMON` does not require `SERVICE` or `ENV_PARAMS`: the health check object it
uses is defined in RFC 0009's §9.4, and is available with `ENV_DAEMON` alone (see [Two extensions, and form A without
`SERVICE`](#two-extensions-and-form-a-without-service)). As for every extension, a name applies to the document that
lists it: an Environment Template that defines a daemon lists `ENV_DAEMON`, and the Job Templates whose Sessions enter
it need not.

### Backward compatibility

Both extensions are additive and gated by their names under RFC 0002. No existing field changes meaning. Two
combinations of documents are newly rejected:

- A wrapping Environment (RFC 0008) without the `onWrapDaemonRun` and `onWrapDaemonHealthCheck` hooks, entered by a
  Session (of a Step, or of a Service with a non-empty scope) that enters, after it, an Environment with a daemon. The
  daemon would otherwise run outside the container that runs the Tasks, so the Job is rejected rather than run that way
  (see [Wrap hooks](#wrap-hooks)). A wrapper written before `ENV_DAEMON` keeps working for every combined Job whose
  Sessions enter no daemon's Environment after it, which includes every Job whose documents were all written before
  `ENV_DAEMON`.
- An Environment Template that supplies a `WITH_CONSUMERS` Service with a `BY_DEFAULT` client Environment, attached to a
  Job Template, or followed by a later Environment Template, with an RFC 0009 Service with a non-empty scope that does
  not decline that Environment. That Service enters the client Environment, and so depends on the `WITH_CONSUMERS`
  Service, which §9.10 rejects (see [An `ANY_HOST` Service does not depend on a `WITH_CONSUMERS`
  one](#an-any_host-service-does-not-depend-on-a-with_consumers-one)). How Jobs Are Run recommends an `ON_REQUEST`
  client Environment for such a Service.

### Form A: an Environment's daemon

[§4.3](../wiki/2023-09-Template-Schemas.md#43-environmentactions) items 7 and 8 add two actions to
`<EnvironmentActions>`: `onDaemonRun`, the long-lived action whose process is the daemon, and `onDaemonHealthCheck`,
the probe of a `COMMAND` health check. An Environment that defines `onDaemonRun` meets §4.3's rule that it defines
`onEnter` or `onExit`, so a daemon needs no other action. [§4](../wiki/2023-09-Template-Schemas.md#4-environment)
items 12 to 14 add three fields to `<Environment>`, each permitted only with `onDaemonRun`:

* *ports*, the daemon's named loopback ports, [§4.6.1](../wiki/2023-09-Template-Schemas.md#461-environmentdaemonport)
  `<EnvironmentDaemonPort>`: a name and a protocol, and no number, since the runtime allocates every number (see
  [Ports are allocated, on loopback, and read only by their
  Environment](#ports-are-allocated-on-loopback-and-read-only-by-their-environment)). The list is fixed in the
  template, with 1 to 10 entries (§4.6 constraint 3), so a daemon whose number of ports follows the host, such as one
  that runs a server for each CPU, today declares the most ports it may need, up to 10, chooses its own numbers, or
  serves everything on one port (see [Ports that scale with the host](#ports-that-scale-with-the-host)).
* *healthCheck*, RFC 0009's [§9.4](../wiki/2023-09-Template-Schemas.md#94-servicehealthcheck)
  `<ServiceHealthCheck>`, with its three probe types, defaults, and constraints, read for a daemon (see [The health
  check is RFC 0009's](#the-health-check-is-rfc-0009s)). §9.4 gains a note that a later change to it applies to
  daemons unless it says otherwise. Unlike a Service's, it is required and has no default (see
  [A daemon's health check is required](#a-daemons-health-check-is-required)), and a `TCP_CONNECT` check needs a TCP
  port. §9.4's limits on a `TCP_CONNECT` check's *ports*, 1 to 10 entries if given and no name twice, hold with the
  Environment's *ports* in place of the Service's.
* *restartPolicy*, [§4.6.2](../wiki/2023-09-Template-Schemas.md#462-environmentdaemonrestartpolicy)
  `<EnvironmentDaemonRestartPolicy>`: `maxRestarts` alone, with no `completedTasks` (see [A relaunch does not fail
  the running Task](#a-relaunch-does-not-fail-the-running-task)).

The new [§4.6](../wiki/2023-09-Template-Schemas.md#46-environment-daemons-extension-env_daemon) gives the daemon's rules
in eleven items: when it is launched and with which environment variables, how §9.4 is read for it and what it holds
back until READY, what is a failure, the restart in place and the re-entry with new port numbers that replaces it for a
daemon with ports that may have lost its port, what the runtime does with the processes and output that an exit of
`onDaemonRun` leaves behind, what FAILED does to the Session, how an exit of the daemon's own Environment, and only
that, cancels the daemon without waiting for it, which `openjd_*` messages count, the actions that now run at the same
time, several daemons in one Session, wrapping, and a daemon in a Service Session. Items 2, 3, 5, 6, and 11 also say how
a runtime orders the daemon's exit against the events near it: it acts on events in the order in which it learns of
them, and where it can ask the operating system whether `onDaemonRun`'s process has exited, it asks each time it acts on
an event of the daemon, the start of the exit included, at each decision of the gate of item 2, and at the end of each
Task, Chunk, or `onEnter`, so it may take an exit as earlier than it was but never as later; a Task, Chunk, or `onEnter`
whose end it takes after it has learned that the daemon is FAILED fails (see [A runtime orders a daemon's exit by when
it learns of it](#a-runtime-orders-a-daemons-exit-by-when-it-learns-of-it)). It ends with its constraints, and
[§4.6.3](../wiki/2023-09-Template-Schemas.md#463-wrapped-daemons) gives the wrapper check, which applies whatever the
wrapper's document declares, and the rule that a wrapped daemon has no `TCP_CONNECT` probe.
[§9.7.1](../wiki/2023-09-Template-Schemas.md#971-concurrency-of-onhealthcheck-with-onrun) now says that a daemon's
actions also run beside others. For a daemon in a Service Session, How Jobs Are Run's [Service
lifecycle](../wiki/How-Jobs-Are-Run.md#service-lifecycle) constraint 7 and [Service failure and
restart](../wiki/How-Jobs-Are-Run.md#service-failure-and-restart)'s failure definitions and steps 2, 3, and 8, the READY
definition, and the Services paragraph name a daemon that fails for good, step 6 names a daemon that survives on a host
that reappears, and §4.6 items 2, 6, and 11 read RFC 0009's end of probing, once a Service's scope has completed or the
end of its Service Session has been decided, as the Service Session's exit of the daemon's Environment. The new
[Daemons](../wiki/How-Jobs-Are-Run.md#daemons) section of How Jobs Are Run explains the same for template authors, with
the order of actions in a Session, and the [Sessions](../wiki/How-Jobs-Are-Run.md#sessions) section points to it.

[§5.3.2](../wiki/2023-09-Template-Schemas.md#532-cancelationmethodnotifythenterminate) writes no `cancel_info.json`
when the runtime cancels a daemon's action with `NOTIFY_THEN_TERMINATE`, since the Session's Tasks share the working
directory and may be reading that file for their own cancelation; the daemon is told only by the signal (§4.6 item 8).

The [§5](../wiki/2023-09-Template-Schemas.md#5-action) table of default timeouts gains `onDaemonRun` and
`onWrapDaemonRun`, with no timeout, and `onDaemonHealthCheck` and `onWrapDaemonHealthCheck`, with 30 seconds, as for a
Service's `onRun` and `onHealthCheck`, and a note that a timeout on `onDaemonRun` is measured from its launch, that its
expiry is a failure of the daemon unless the runtime has acted on the start of the Environment's exit (§4.6 items 3 and
6), and that each wrap hook has the default of the daemon action it wraps, as RFC 0009 says of its `onWrapService*`
hooks.

A template that starts a server in `onEnter` today, with the pattern that [Motivation](#motivation) describes, moves it
to `onDaemonRun` by running the server in the foreground, without `nohup`, `&`, `setsid`, or the server's own option to
put itself in the background, and by keeping the processes the server starts in its process group. The runtime takes the
exit of the process it launched for `onDaemonRun` as the daemon's exit, so a server that detaches looks like a daemon
that exited at once, and a process started with `setsid` leaves the process group that §4.6 item 4 has the runtime end
after that exit. How Jobs Are Run's [Daemons](../wiki/How-Jobs-Are-Run.md#daemons) section gives the steps for template
authors.

#### Reading a daemon's ports

A port's number is `Env.Port.<name>`, an `int`, readable only in the Environment that declares the port: its
*variables*, its script's `let`, its actions' *command* and *args*, and its embedded files. The Environment passes the
number to the Environments entered after it and to the Tasks through its *variables*, as the model server example shows.
[§4](../wiki/2023-09-Template-Schemas.md#4-environment) adds `Env.Port.*` to the format string scopes of an Environment
as item 10, the [§3.6.2](../wiki/2023-09-Template-Schemas.md#362-let-binding-scope-summary) table adds it to what an
`<EnvironmentScript>`'s `let` may read, [§7.3.2](../wiki/2023-09-Template-Schemas.md#732-env_params-scope-summary) adds
a row for the daemon's numbers resolved at Job creation and lists `Env.Port.*` among the values they may not read,
[§7.3.1](../wiki/2023-09-Template-Schemas.md#731-value-references) adds its row, and
[§7.4](../wiki/2023-09-Template-Schemas.md#74-template-processing-stages) adds it to the values unknown at Job creation
and known at task execution. The Expression Language adds an [Environment Daemon
Symbols](../wiki/2026-02-Expression-Language.md#environment-daemon-symbols) table.

#### Wrap hooks

Under `WRAP_ACTIONS`, a Docker or remote-launcher Environment wraps the actions of the Environments entered after it.
[§4.3](../wiki/2023-09-Template-Schemas.md#43-environmentactions) item 9 adds `onWrapDaemonRun` and
`onWrapDaemonHealthCheck`, which run instead of an inner Environment's `onDaemonRun` and `onDaemonHealthCheck`, so a
daemon runs in the same container as the Tasks. §4.3's `WRAP_ACTIONS` constraint 4 says that a wrapper's own daemon,
and that of an Environment entered before it, is not wrapped. Constraint 6, which RFC 0009 wrote for `SERVICE`, now
also replaces RFC 0008's all-or-nothing rule when `ENV_DAEMON` is declared, gains two rows in its table of actions and
hooks, and requires the two hooks of a wrapper only when a Session (of a Step, or of a Service with a non-empty scope)
that enters it enters a daemon's Environment after
it. That is a check of which Environments are entered, not of which kinds of Session are, since any Session can enter a
daemon's Environment (see [The wrapper check is over the Environments
entered](#the-wrapper-check-is-over-the-environments-entered)). The check applies to a wrapper from a document that
does not declare `ENV_DAEMON`, which cannot define the hooks, so the Job is rejected rather than run with the daemon
outside the container, as [§1.2.2](../wiki/2023-09-Template-Schemas.md#122-services-from-environment-templates) item 4
does for RFC 0009's hooks. A wrapper that defines the daemon hooks must tolerate concurrent invocation of all its hooks.
A wrapped `onDaemonRun`'s `openjd_fail` and `openjd_service_ready` lines are read from the wrap script's stdout.
[§4.3.1](../wiki/2023-09-Template-Schemas.md#431-wrap-hook-template-variables) makes `WrappedEnv.Name` and
`WrappedAction.*` available in the two hooks, and says that a wrapper that runs actions in a network namespace of
their own should run all of a Session's wrapped actions in one. A wrapped daemon may not have a `TCP_CONNECT` probe,
which connects from the Worker Host (see [A wrapped daemon has no `TCP_CONNECT`
probe](#a-wrapped-daemon-has-no-tcp_connect-probe)). §4's list of format string scopes extends the scope rule for
`WrappedEnv.*` to the new hooks.

#### Messages

The [Stdout/Stderr Messages](../wiki/How-Jobs-Are-Run.md#stdoutstderr-messages) section of How Jobs Are Run says that
`openjd_fail` from `onDaemonRun` is a failure of the daemon unless the runtime has acted on the start of its
Environment's exit, that `openjd_service_ready` from `onDaemonRun` makes the daemon READY or is its heartbeat when its
health check has type `STDOUT`, without the `SERVICE` extension, and that `openjd_progress`, `openjd_status`,
`openjd_env`, and `openjd_unset_env` are ignored from it, while an `openjd_redacted_env` value is still redacted.
Progress and status would describe the Task that is running, and only an `onEnter` sets variables. It adds
`onWrapDaemonRun` to the wrap scripts whose stdout is scanned.

### Form B: a Service placed with its consumers

[§9](../wiki/2023-09-Template-Schemas.md#9-service-extension-service) item 11 adds `placement` to `<Service>`, and the
new [§9.10](../wiki/2023-09-Template-Schemas.md#910-serviceplacement-extension-colocated_service) defines
`<ServicePlacement>`: `ANY_HOST`, the default and RFC 0009's behavior, or `WITH_CONSUMERS`. It defines a host instance,
says that every rule about a Service's instance, Service Session, state, and restarts applies to each host instance
separately, with the Tasks that run on its host in place of the scope's Tasks, and says that `Service.*` in a Session
are the values of the host instance on the Session's host. Its constraints reject an `ANY_HOST` Service that depends on
a `WITH_CONSUMERS` one, over the combined Job for an external Service, since the host chosen for it need run no instance
(see [An `ANY_HOST` Service does not depend on a `WITH_CONSUMERS`
one](#an-any_host-service-does-not-depend-on-a-with_consumers-one)), and a `WITH_CONSUMERS` Service that fixes a port
number (see [No fixed port numbers for form B](#no-fixed-port-numbers-for-form-b)).

The new [Services placed with their
consumers](../wiki/How-Jobs-Are-Run.md#services-placed-with-their-consumers) section of How Jobs Are Run gives the
runtime rules as eight differences from RFC 0009's [Service lifecycle](../wiki/How-Jobs-Are-Run.md#service-lifecycle)
and [Service failure and restart](../wiki/How-Jobs-Are-Run.md#service-failure-and-restart):

1. **Placement.** A host instance starts on a host before any Task of the scope runs there, and a Task of the scope
   goes only to a host that also satisfies the Service's combined host requirements, with the Service Session's amounts
   reserved apart from the Task Sessions', counting the amounts their Environments add on each side. When
   the Job is created, each Step's attribute requirements and those of every `WITH_CONSUMERS` Service whose scope
   includes it are checked together, so a Job whose combined attribute requirements contradict each other is rejected;
   amounts are not checked (§9.10).
2. **Readiness.** Only the host's own Tasks, and the Environments that list the Service, or are Step Environments of a
   Step that lists it, in Sessions on that host, and the Service Sessions of its `WITH_CONSUMERS` dependents there, wait
   for its host instance.
3. **Endpoint.** `connectAddress` need reach the service process only from the Sessions on its host, the Service
   Sessions of its `WITH_CONSUMERS` dependents there included, but from inside
   their wrapping Environments, so a loopback address does only where neither side has a network namespace of its own.
4. **Ending early.** A host instance may end when no Task of the scope is running on its host and the host gets no
   more, on RFC 0009's conditions
   for a suspension: `completedTasks: KEEP`, and no dependent with a Service Session there. As before a suspension, the
   scheduler first ends each Session on that host that holds the host instance's endpoint. A `RERUN` host instance
   stays until the scope completes, it fails, it is stopped under RFC 0009's steps 7 or 8, or the host is lost.
5. **Relaunch.** A relaunch is on the same host, and under `RERUN` returns only the Tasks that were running or completed
   on that host, with RFC 0009's exceptions for failed Steps and the scopes of FAILED Services. A Step that depends on a
   returned Step still returns on every host, by RFC 0009's step 7.
6. **Failed.** Each host has its own count of restarts, and when one host's instance fails with no restarts left the
   Service is FAILED and its scope fails on every host, as in RFC 0009 (see [Each host has its own restarts, and one
   host's failure fails the Service](#each-host-has-its-own-restarts-and-one-hosts-failure-fails-the-service)).
7. **Host loss.** It ends that host's instance, uses no restart, and under `RERUN` returns the Tasks that completed on
   that host, with the same exceptions and the same return of dependent Steps (see [Host loss uses no
   restart](#host-loss-uses-no-restart)). An omitted `completedTasks`, permitted with `maxRestarts: 0`, is read as
   `RERUN` there, and §9.5 adds host loss to the cases where the omission matters. [Item
   7](../wiki/How-Jobs-Are-Run.md#services-placed-with-their-consumers) also says when a loss returns none of the Tasks
   that completed there.
8. **Dependents.** A `WITH_CONSUMERS` Service uses the host instance on its own host of a `WITH_CONSUMERS` Service it
   depends on, and RFC 0009's handling of the dependents of a new Service Session applies per host.

### How the forms combine with RFC 0009 Services

What waits for what follows from rules that already exist: §4.6's gate, which holds back what a Session does after a
daemon's Environment until the daemon is READY, and How Jobs Are Run's [Service
lifecycle](../wiki/How-Jobs-Are-Run.md#service-lifecycle) constraint 3, which holds back the Environments that list a
Service, and the Step Environments of a Step that lists one, until the Service is READY. From the smallest case:

1. **A daemon after a daemon in the same Session.** The Environments entered after a daemon's, with their daemons, wait
   until it is READY, so the order of Environments orders daemons (§4.6 item 2).
2. **A daemon after a Service of either placement.** A daemon in an Environment that lists the Service, or in a Step
   Environment of a Step that lists it, starts only once the Service is READY, for a `WITH_CONSUMERS` Service its host
   instance on the Session's host (form B item 2). In a Task Session, a daemon in an Environment entered before any
   that lists the Service, such as a Job Environment entered before the Step's, is not held back. In a Service Session,
   no action begins until every Service that its Environments list is READY (lifecycle constraint 2), so every daemon
   there starts after them.
3. **A Service after a Service.** Through RFC 0009's `dependencies`. A `WITH_CONSUMERS` Service may depend on one of
   either placement, and uses the host instance on its own host of a `WITH_CONSUMERS` one (form B item 8). An
   `ANY_HOST` Service may not depend on a `WITH_CONSUMERS` one (§9.10).
4. **A Service after a daemon.** Only after a daemon in its own Service Session, whose gate holds back the Service's
   `onEnter` and `onRun`, or, through case 3, one in the Service Session of a Service it depends on. A Service is never
   given the address of a daemon in a Task Session, since a daemon's ports are read only in its own Environment, and
   nothing holds a Service Session back for such a daemon. Where a Service must start after such a process, the process
   is made a Service of a placement that the later Service may depend on, and the later Service lists it (case 3), or
   the later Service waits for it at run time. An `ANY_HOST` Service after a `WITH_CONSUMERS` one cannot be written at
   all.
5. **A Task after everything.** No Task of a Session starts until every daemon of the Environments it has entered,
   every Service whose scope includes the Task's Step, and every Service that an Environment it has entered lists, is
   READY.

[ROS 2 Co-simulation over DDS](#ros-2-co-simulation-over-dds) uses cases 1 to 3 and works around case 4.

### Validation

[§4.6](../wiki/2023-09-Template-Schemas.md#46-environment-daemons-extension-env_daemon) lists the constraints that
`ENV_DAEMON` adds and the stage at which each is checked: most at template validation, a format string `maxRestarts` or
health check number when the Job is created, and the wrapper check and the rule on a wrapped daemon's probe at template
validation where the template shows the Environments a Session enters, and otherwise at Job creation.
[§9.10](../wiki/2023-09-Template-Schemas.md#910-serviceplacement-extension-colocated_service) gives the constraints of
`COLOCATED_SERVICE` and their stages, and [§9.9](../wiki/2023-09-Template-Schemas.md#99-validation) indexes them with
the other Service rules. The conformance suite's [ENV_DAEMON README](../conformance-tests/2023-09/ENV_DAEMON/README.md)
and [COLOCATED_SERVICE README](../conformance-tests/2023-09/COLOCATED_SERVICE/README.md) describe the rules their
fixtures verify and list every fixture, and each COLOCATED_SERVICE job-run fixture's header names the rules it cannot
check on one host ([Prototype](#prototype)). The runner treats both extensions as unreleased, as it does `SERVICE`.

## Design Choice Rationale

The choices that concern both forms come first, then those of form A, then those of form B.

### For both forms

#### One RFC with two forms

An author's first question is which form to use, and [Choosing a form](#choosing-a-form) gives the answer. One RFC
answers that side by side, and lets both forms share RFC 0009's readiness and restart vocabulary. Putting them into RFC
0009 instead was rejected because RFC 0009 is close to final review, and a second lifecycle would touch most of its
sections.

#### Two extensions, and form A without `SERVICE`

Form A needs no change to a scheduler's placement: the worker runtime that runs a Session runs its daemon. A scheduler
that implements `SERVICE` also handles a daemon's failure in a Service Session and keeps Service ports apart from
daemon ports on a host (§4.6.1). Form B needs RFC 0009's
cross-host scheduler and changes where it places Service Sessions. A worker runtime should be able to support form A
without implementing Services, so the two forms have separate names, and `ENV_DAEMON` does not require `SERVICE`.

Form A still uses RFC 0009's `<ServiceHealthCheck>` and its `openjd_service_ready` message. RFC 0008, RFC 0009, and RFC
0010 each require the extension whose syntax they build on: `WRAP_ACTIONS` and `ENV_PARAMS` require `EXPR`, and
`SERVICE` requires `ENV_PARAMS`. Here the reuse is of a shape, not of the extension's semantics: a daemon has no scope,
no endpoint, and no Service Session, and nothing of `SERVICE`'s scheduling applies to it. Requiring `SERVICE` would also
require `ENV_PARAMS` and make every form A implementation accept, and so validate, Services. §4.6 therefore makes the
§9.4 object, its states, and the message available with `ENV_DAEMON` alone, and says how to read §9.4 for a daemon.
The cost is that §9.4 now serves two extensions, so a later change to it must say whether it applies to daemons.
`ENV_DAEMON` requires `EXPR`, as `WRAP_ACTIONS`, `ENV_PARAMS`, and `SERVICE` do. Templates use `Env.Port.<name>` as
a typed `int` in expressions, such as `"http://127.0.0.1:" + string(Env.Port.http)` in a `let` binding; the health
check's numeric fields follow §9.5.1's `int?` rules for a whole-field expression; and a daemon's command line, built
from ports and paths, is the kind that needs `repr_sh`.

#### The names

`onDaemonRun` names the action by the lifetime of its process. Plain `onRun` was rejected because in a Step it is a
Task's work, and a reader of an Environment with `onRun` would expect it to run once per Task. `onBackgroundRun` says
less about what the process is, and `onSessionRun` names the Session rather than the Environment, though a daemon's
lifetime is its Environment's: a Session that exits the Environment and enters it again runs a new daemon. The `COMMAND`
probe is `onDaemonHealthCheck`, after a Service's `onHealthCheck`, and the wrap hooks are `onWrapDaemonRun` and
`onWrapDaemonHealthCheck`, after RFC 0008's pattern of `onWrap` and the wrapped action.

`placement` names where a Service runs, and `WITH_CONSUMERS` names it by whom it is with rather than by how many
instances there are, so the value keeps its meaning if a later revision adds one instance per Session (see [Future
Work](#future-work)). `ANY_HOST` names RFC 0009's behavior. `ENV_DAEMON` follows `ENV_PARAMS` for an extension of
`<Environment>`, and `COLOCATED_SERVICE` takes RFC 0009's name for the gap it fills.

### For form A

#### A daemon is an action of the Environment

The daemon's command is the action `onDaemonRun` in `script.actions`, and its policy fields, `ports`, `healthCheck`,
and `restartPolicy`, sit on the Environment, as a Service's long-lived command is `onRun` in its `script.actions` and
its policy is on the `<Service>`. Being an Environment's action gives the daemon, without new rules:

* **Its place in the Session.** It starts after its Environment's `onEnter` and sees the variables of that Environment
  and of the ones entered before it, such as a Conda Environment, so it runs the Tasks' software. The Environments
  entered after it, and the Tasks, start only once it is READY.
* **Its lifetime.** It is stopped, by `<Action>`'s `cancelation`, before its Environment's `onExit`, so `onExit` can
  clean up after it and collect its logs.
* **Which Sessions run it.** RFC 0010 already decides which Sessions enter an Environment. A Step Environment gives
  every Session of its Step a daemon, unless its `enableIf` is false for the Step, a `BY_DEFAULT` Job Environment every
  Session, and an `ON_REQUEST` one only the Steps that ask for it.
* **Amortization.** A Session that runs many Tasks keeps one daemon, which is the reason `stepEnvironments` exist.
* **Files and wrapping.** It gets its script's `let` and embedded files, and a wrapper can wrap it with one new pair of
  hooks, as RFC 0009 added the `onWrapService*` hooks.

#### New wrap hooks rather than `onWrapTaskRun`

A wrapper's `onWrapTaskRun` already runs a command inside its container, and could in principle run a daemon too. This
RFC adds `onWrapDaemonRun` and `onWrapDaemonHealthCheck` instead, for three reasons. `onWrapTaskRun` describes a Task:
it has `WrappedStep.*`, for which a daemon of a Job or queue Environment has no value, and which for a Step
Environment's daemon would name a Step but no Task. A wrapper written before this RFC for Task Sessions has its hooks
invoked one at a time, because such a Session runs one action at a time, and nothing says it tolerates an invocation
that runs for the whole Session beside the Tasks' own (RFC 0009 asks that only of a wrapper that Service Sessions
enter); §4.6 item 10 requires that only of a wrapper that defines the daemon hooks. And a wrapper that was not written
for daemons must be detectable, so that a Job whose daemon it would wrap is rejected (see [Backward
compatibility](#backward-compatibility)) rather than run with the daemon outside the container or through a hook that
was not written for it. RFC 0009 likewise gives a Service's actions their own `onWrapService*` hooks rather than reusing
RFC 0008's.

#### The health check is RFC 0009's

A daemon has the same three questions as a Service: when is it ready, is it still healthy, and what happens when it
dies. RFC 0009's answers carry over: the three probe types cover the three places readiness can be observed, the
network, an external check, and the process's own output, and one probe serves both readiness and health. A second
vocabulary for the same questions would give authors two sets of field names and defaults to learn. The parts that do
not fit a daemon are read out in §4.6 item 2: a `TCP_CONNECT` probe connects to `127.0.0.1`, since a daemon's ports
are on loopback, and there is no `bindAddress`.

#### A relaunch does not fail the running Task

When a daemon fails while a Task runs, the Session relaunches it in place, and the Task keeps running, which is what
RFC 0009's `KEEP` does for a Service's running Tasks. If the Task needed the daemon during the outage it fails on its
own, and the ordinary Task retries take over; that failure also ends the Session, as any Task failure does, so the
relaunch helps the Tasks that do not touch the daemon during the outage and the ones that start after it. When the
restarts are used up, the Environment has failed, the running
Task is canceled and fails, and the Session ends as when an `onEnter` fails.

Failing the running Task at once was rejected. Many daemons are caches or proxies whose loss slows a Task without
breaking it, and a Task that does break fails by itself. A field choosing between the two was rejected too, because the
other choice is already available: `maxRestarts: 0`, the default, fails the Session at the daemon's first failure. That
is also the setting for a daemon whose state the running Task depends on throughout, such as a node of a co-simulation
that runs in step with the Task, which a relaunch would bring back out of step (see [A failure ends a lockstep
run](#a-failure-ends-a-lockstep-run)).

There is no `completedTasks`. RFC 0009 needs it because a Service's state can be shared by every Task of a scope across
hosts, and a lost coordinator invalidates results that later Steps consume. A daemon serves only the Tasks of one
Session, and a Task that completed against it produced its outputs then. A daemon whose state the Tasks' results depend
on beyond their own outputs, such as a coordinator that hands out work, should be a Service.

#### Ports are allocated, on loopback, and read only by their Environment

Several Sessions, of one Job or of several, share a Worker Host's loopback interface, so the runtime chooses every
number, and a port has no fixed number. A daemon whose program insists on its own number can use it without declaring a
port, at the risk of a collision. Ports are on `127.0.0.1` because the daemon serves only its own Session, which is on
the same host, and binding loopback keeps it off the network (see [Security
Considerations](#security-considerations)).

RFC 0009's lifecycle constraint 7 asks a scheduler not to give a Service's released port to another Service of the Job
on the same host while a Task may still hold the old endpoint. A daemon's number needs no such rule for itself: only its
Environment and what that Environment passes it to read it, and all of them have exited by the time the number is
released. §4.6.1 applies constraint 7 the other way, so a daemon is not given a number that a Service of the same Job
just released there.

The number is readable only in its own Environment, as `Env.Port.<name>`. A scope that a Step could read, such as
`Daemon.<EnvironmentName>.<port>`, would need Environment names that are identifiers and unique in a Job, and they are
neither: an Environment name may be any string of up to 64 characters, and two attached Environments may share one.
The Environment's *variables* already carry everything an Environment provides to the Tasks, such as a Conda
Environment's `PATH`, and they are written in the template, so a tool that reads it sees where the number goes. A Unix
domain socket or a file in `Session.WorkingDirectory` needs no port at all, and works on every operating system that
OpenJD supports except older Windows releases, which is why ports are offered as well.

#### The Session's exit does not wait for its daemon

A daemon holds back what could race it until it is READY. Its exit must not wait for it, or a daemon that never becomes
READY would hold a failed or canceled Session open, each readiness timeout counting as a new failure. Once a Session
begins to exit the daemon's Environment, a daemon that is not READY is canceled at once, and the events the runtime
learns of after it has acted on that are not failures. The trade-off is that the `onExit` of an Environment entered
after the daemon's may run without the daemon, if it was relaunching when the exit began, and should tolerate that. RFC
0009 makes the opposite choice for a Service, whose client Environments exit while it is still running, on every planned
stop (scope completion, suspension, a stop under RFC 0009's step 7 or 8), because a Service is shared and those stops
are planned; a daemon that is not READY when its Session ends may never become READY, and waiting for it would hold
every such Session open. The rule is about the daemon's own Environment, not the Session as a whole: under RFC 0010, a
Session can exit only the Environments entered after the daemon's and enter others in their place, and RFC 0009 has a
Session exit the Environments that list a Service whose scope has completed, with those entered after them. Where the
daemon's Environment is not among them, it stays entered, so the daemon stays supervised, and the Environments entered
next wait for it as the first ones did. Where it is among them, its daemon is stopped as for any exit.

The gate holds back only what could race the daemon: entering the next Environment and launching or relaunching its
daemon, the next Task, and a Service's `onEnter` and the launch or relaunch of its `onRun`. Everything else, such as the
probes of every daemon, the relaunches of earlier daemons, and the Session's exits, carries on, so one daemon's outage
does not deadlock the Session. A later daemon's relaunch waits, using no restart, because it may depend on the earlier
one, and relaunching it in a loop against a daemon that is down would use up its restarts for one outage. The wait uses
no restart and the relaunch uses one, so the outage costs the later daemon at most the one failure it caused.

#### A runtime orders a daemon's exit by when it learns of it

No runtime can order two events closer together than the time it takes to learn of each: a blocked thread or a loaded
Worker Host delays both, and the runtime then sees them together. So
[§4.6](../wiki/2023-09-Template-Schemas.md#46-environment-daemons-extension-env_daemon) items 2, 3, 5, 6, and 11 state
the order by when the runtime learns of each event, and require one more thing where the runtime can ask the operating
system whether `onDaemonRun`'s process has exited: it asks before it acts on an event of the daemon, the start of the
exit included, before it decides whether the daemon holds back an action, and when it takes the end of a Task, Chunk, or
`onEnter`. That keeps two guarantees the examples rely on: no Task starts beside a daemon the runtime knows has exited,
and a Task whose end is taken after its daemon is known to be FAILED fails. The cost is in the other direction: an exit
may be taken as earlier than it was, never as later. A daemon that exits just after the Session begins to exit its
Environment may then fail a Session that had done its work, and one that exits just after its readiness timeout, or just
after its `timeout`, may be re-entered rather than relaunched in place. That is the cautious direction for a daemon,
which is not expected to exit, and an author avoids it by letting the daemon run until it is canceled. A runtime that
cannot ask, such as one that runs the daemon through a helper process that records no process id, may take two such
events in either order.

A weaker rule, that any two events closer together than the runtime's latency may be taken in either order, was
rejected: it would keep neither guarantee in writing. How Jobs Are Run's lifecycle constraint 10 gives a Service a
matching rule, which a scheduler may apply. It asks the operating system at fewer moments, and does not take the exit
first at a Task's end, because a Service's Tasks usually run on other hosts.

#### A count of restarts per entry, with no rate window

`maxRestarts` counts relaunches for each time a Session enters the Environment, as RFC 0009 counts them for a Service,
with no window after which the count resets and no required delay between relaunches. systemd and Kubernetes
limit restarts by rate and back off between them, because their units run indefinitely. A daemon lives only as long as
its Session is inside its Environment, which is bounded by the work the Session runs, so a count is enough, and it
reads the same as a Service's. A daemon that crashes in a loop uses up its restarts quickly and fails its Session,
which is the outcome the author asked for with a small count. §4.6 lets a runtime wait briefly before a relaunch, which
is all a backoff would add here.

#### A daemon's policy is fixed for the Job

`maxRestarts` and the health check's numbers may be format strings, but they read only values fixed when the Job is
created: Job Parameters, `Job.Name` and `Job.EnvNames`, and in a Step Environment `Step.Name` and the Step's `let`
bindings, as its other fields may. They do not read an Environment parameter. An Environment's `hostRequirements` may
read its parameters because RFC 0010 resolves them for each Step, and a scheduler needs them per Step to place Sessions.
A daemon's policy is applied by the worker runtime, once per entry of the Environment, and nothing gains from its
varying by Step that a parameter of the daemon's own command line could not give. Allowing it later would not change
what a valid template means.

#### What a daemon leaves behind is its process group

[§4.6](../wiki/2023-09-Template-Schemas.md#46-environment-daemons-extension-env_daemon) item 4 case 5 gives each
instance of a daemon a process group of its own, which the runtime ends when the instance exits. RFC 0009 instead asks a
scheduler to terminate the descendants of `onRun` that it can find, and to begin a new Service Session when it cannot
([Service failure and restart](../wiki/How-Jobs-Are-Run.md#service-failure-and-restart) step 3). Case 5 is also stricter
than [§5](../wiki/2023-09-Template-Schemas.md#5-action), which leaves an Action's descendants to the host's
process-management policy, for the reasons below.

The runtime makes the group at the launch, so it can find what case 5 asks it to end, and the rule can be a requirement.
The group must be the instance's own because ending it must reach nothing else. Without that, a runtime that launched
its daemons in its own process group, or in one with the Session's Tasks, would meet "end what is left of the group" by
killing a running Task or itself. Leaving the grouping to the runtime was the alternative. It would save a runtime
little: [§5.3.1](../wiki/2023-09-Template-Schemas.md#531-cancelationmethodterminate) already has every runtime end an
action's whole process tree, and a group of its own for each action is a usual way to find that tree, as the prototype
does on POSIX for every action it launches, with `setsid` or, for a daemon run as another user, a new process group.

A process that leaves the group is out of the runtime's reach, and a daemon has no fallback like RFC 0009's new Service
Session: in a Task Session that would mean exiting and entering the Environment again, with its `onExit` and `onEnter`,
at every relaunch of a daemon whose children might have left the group. How Jobs Are Run's
[Daemons](../wiki/How-Jobs-Are-Run.md#daemons) section tells authors to keep the server's processes in the group
instead.

The group is ended before the Environment's `onExit`, where RFC 0009's lifecycle constraint 7 terminates the
descendants of `onRun` after the Service's `onExit`. A daemon's `onExit` runs after the daemon, to clean up after it or
collect its logs, and it should find the processes that held the daemon's files and ports gone. This RFC does not
change RFC 0009's order for a Service.

#### A daemon's output after its exit: a minimum to read

When `onDaemonRun` exits, some of its output may not yet have been acted on: a line the runtime has read but not taken,
and what is still in the pipe. Item 4's re-entry test depends on that output, since an `openjd_fail` in it makes the
daemon relaunch in place and an `openjd_service_ready` in it counts as its having been READY. The re-entry is required
and visible to a template (see the next section), so which of that output counts must not be left to the runtime.
[§4.6](../wiki/2023-09-Template-Schemas.md#46-environment-daemons-extension-env_daemon) item 4 cases 1 to 3 say which it
is, with a minimum the runtime must read; this section argues the minimum. Item 4 keeps `onDaemonRun`'s `timeout` in
force during that read, as [§5](../wiki/2023-09-Template-Schemas.md#5-action) and RFC 0009's [lifecycle constraint
10](../wiki/How-Jobs-Are-Run.md#service-lifecycle) do during a drain, except that it never ends reading the minimum.
Making a timeout that comes due then a relaunch in place was considered and rejected. It would change the outcome only
for a daemon that exits with no deciding line, the silent exit after a lost port that the re-entry exists for, and there
it would take an exit before the timeout as a timeout on a runtime that learns of the exit late or reads longer: an exit
taken as later than it was, which item 3 rules out, and not even monotonically in the runtime's latency. Whether the
minimum must also be read within §5's 10 seconds when the runtime learns of the exit late is not yet settled.

65,536 bytes is the default capacity of a pipe on Linux with 4,096-byte pages, 16 pages
([pipe(7)](https://man7.org/linux/man-pages/man7/pipe.7.html)), and the size at which the prototype caps a line. A
daemon that writes more than a pipe holds blocks until the runtime reads, so when a daemon that alone writes its output
exits, everything it wrote that the runtime has not yet read is in its pipe, and on such a pipe that fits in the
minimum. Its last line, often the one that decides, is then the instance's own output on every conforming runtime. At
most 65,536 lines fit in 65,536 bytes, so the work the minimum asks of the runtime at an exit is bounded, and what it
reads beyond the minimum is bounded by a time, as constraint 10 bounds a scheduler's reading, and ends with the drain
that [§5](../wiki/2023-09-Template-Schemas.md#5-action) allows after an Action's command exits. Three other bounds were
considered:

1. **A count of lines, such as 32, in place of the minimum.** The prototype takes at most 32 lines where it cannot count
   the bytes in the pipe. A count of lines does not follow the pipe's capacity: a daemon that writes a burst of short
   lines and then its deciding line, as two conformance fixtures do, leaves thousands of lines behind its last one, so
   the outcome would still depend on the runtime.
2. **A time alone, as RFC 0009's lifecycle constraint 10 has for a Service.** How much a runtime reads in a second
   depends on the load of the host, so the outcome would too. A scheduler's choice for a Service only affects the reason
   for a failure that constraint 10 gives; a daemon's affects whether `onEnter` runs again.
3. **Reading until the output closes.** A child that keeps the output open would hold the daemon's exit open for as
   long as it runs, which item 3 and constraint 10 both rule out.

A larger minimum, such as a megabyte, would also cover a pipe whose capacity the runtime or the daemon (`F_SETPIPE_SZ`)
has raised, and Linux's default pipe on a host with pages larger than 4 KiB (256 KiB with 16 KiB pages, 1 MiB with 64
KiB), but ask every runtime to read and filter that much at each exit, under load. That host is the weak point of this
choice: there a daemon that writes more than 65,536 bytes just before it exits can leave its deciding line beyond the
minimum, so the two conformance fixtures that test this case write less than that. A runtime can close that gap itself,
at no cost in reading, by setting the capacity of the pipe it reads a daemon from to 65,536 bytes where the operating
system lets it (`F_SETPIPE_SZ` on Linux, which rounds up to one page, or the buffer size `CreatePipe` takes on Windows);
this RFC does not require it, since not every system lets a runtime set it and a daemon can raise its own pipe again.
Measuring how long a loaded runtime takes to filter 1 MiB at an exit would settle whether to raise it. Some output can
still fall either side of the point where a runtime stops reading:

1. Output beyond the minimum, on a pipe of more than 65,536 bytes.
2. Output from a process that has left the daemon's group, which can write at any time.
3. Output from a process still in the group that writes after the daemon's own process has exited and before the runtime
   ends the group, which a prompt runtime ends sooner than a slow one. The work at an exit is bounded only if the
   runtime ends the group promptly.
4. A last line with no newline. Case 2 never counts it, but a runtime that reads the end of the output before it learns
   of the exit may act on such a line as the daemon's while the daemon still runs.

A template that wants a certain outcome prints its deciding line on stdout from the daemon's own process, ending with a
newline, before it exits, and not just after a burst larger than the minimum, as How Jobs Are Run's
[Daemons](../wiki/How-Jobs-Are-Run.md#daemons) section tells authors. Only a line written that way is required to count
the same on every runtime.

#### A daemon with ports that exits on its own before READY gets new ports

A daemon keeps its port numbers across relaunches, because the Environment's `variables` and every action after it have
read them. Before the daemon has been READY since the Session entered the Environment, though, nothing after the
Environment has started, and the most likely cause of a daemon that exits without becoming READY is that another process
took its port in the moment between allocation and bind. When the Environment declares ports and restarts remain, the
runtime then exits and re-enters the Environment, with new numbers, as RFC 0009 asks a scheduler to begin a new Service
Session with new ports when it suspects a port conflict. An instance that emitted `openjd_fail`, or that the runtime
canceled, is relaunched in place. Item 4's test counts a ready line or a probe success of an instance in whatever state
the runtime saw it: an instance that printed its ready line could use its port, whatever happened to it after. RFC 0009
differs here: what its scheduler acts on after it has learned that `onRun` has exited makes no instance READY, and an
`openjd_fail` read then only gives the failure's reason ([lifecycle constraint
10](../wiki/How-Jobs-Are-Run.md#service-lifecycle)), so in the same case a Service may get new ports where a daemon
keeps its own. Its port-conflict rule is a recommendation, while a daemon's re-entry is required (below). Both tests
look at one entry: RFC 0009 asks whether any instance of the current Service Session has been READY, and §4.6 whether
the daemon has been READY since the Session entered the Environment, which a re-entry starts again. Re-entering runs
`onEnter` again, and resolves the Environment's `variables` and embedded files again, since `onEnter` may have written
the old number into a file, and counts as a restart.

The re-entry is required rather than permitted. Whether `onExit` and `onEnter` run a second time is visible to a
template, for example as an `onEnter` that warms a cache for ten minutes, so two runtimes that chose differently would
run the same Job differently. RFC 0009's matching rule is a "should", and its scheduler has other remedies, such as
relocation (its step 5); a runtime has no other remedy, and nothing else decides it. The condition is exact, so a
daemon that is not READY for any other reason, or that declares no ports, is relaunched in place.

#### A wrapped daemon has no `TCP_CONNECT` probe

A `TCP_CONNECT` probe connects from the Worker Host to `127.0.0.1`. A wrapper that runs the daemon in a container
without host networking puts the daemon on the container's loopback interface, which the host's does not reach, so the
probe would fail every time, and the daemon would never be READY. RFC 0009 avoids this for a Service because a
Service's ports are published by the wrapper; a daemon's ports are not published at all, by design. A wrapped daemon
therefore uses `STDOUT`, which reads the wrap script's stdout, or `COMMAND`, whose probe runs through
`onWrapDaemonHealthCheck` in the same container as the daemon. Making the error depend on whether the wrapper uses host
networking was rejected, since the specification cannot see that. The cost falls on daemons that speak only TCP and
print nothing when ready: where they may be wrapped, they need a `COMMAND` probe. [Future Work](#future-work) lists ways
to lift this.

#### A daemon's health check is required

A Service's `healthCheck` defaults to a `TCP_CONNECT` probe of its TCP ports. A daemon's has no default. Because a
wrapped daemon may not use `TCP_CONNECT`, a daemon with a `TCP_CONNECT` check is valid on a queue without a container
wrapper and rejected on one whose Docker Environment wraps it. A default would hide that choice: a template with a port
and no health check would be rejected on some queues for a field it never wrote. A required field does not remove the
dependence on the queue, but it puts the choice in the template, where the author sees it, and How Jobs Are Run
recommends `STDOUT` or `COMMAND` for a daemon that may be wrapped. The cost is two lines in a template that would have
used the default, and more for a daemon with no port that prints nothing, such as a log shipper: it needs a `COMMAND`
probe that checks its work, or, at the least, one that succeeds while the daemon runs. A probe type that checks nothing
was not added, because a daemon that is never checked is the problem this RFC sets out to solve.

#### A daemon in a Service Session

A Service Session chooses its Environments by RFC 0010's rules, so it may enter one with a daemon, and the daemon then
runs there by the same rules. The alternative, a rule that keeps Service Sessions out of such Environments, would make a
Service's Sessions differ from a Step's for a reason the template does not state, as RFC 0009 found for its client
Environments. A FAILED daemon fails the Service's Session: a start failure before `onRun` is launched in that Service
Session, an instance failure after. The relaunch must begin a new Service Session, since the Session's Environment has
failed. RFC 0009 counts nothing observed in a Service Session as a failure once the Service's scope has completed or the
scheduler has decided to end that Service Session, and stops probing then. A daemon there follows the same moment: the
Service Session has begun to exit the daemon's Environment, so the daemon is no longer probed or relaunched, and a
failure the runtime learns of afterwards is not the Service's. Supervising the daemon until RFC 0009's lifecycle
constraint 7 begins, which can be later, while client Sessions exit, was rejected, for parity with RFC 0009, which stops
probing the Service at the same moment and counts nothing observed in that Service Session as a failure. The cost is the
one RFC 0009 accepts there: a daemon that is not READY at that moment is canceled, while the `onExit` of a client
Environment may still be reaching the Service. A daemon that becomes FAILED in a Service Session that has already had a
start failure, or where the Service's current instance failed, before a relaunch launches `onRun` again there, is no
further failure of the Service: the failure was already counted for that instance, and a relaunch decided for it, if one
follows, begins a new Service Session.

#### The wrapper check is over the Environments entered

RFC 0009 requires a wrapper's `onWrapService*` hooks whenever the Service Session of a Service with a non-empty scope
may enter it, because a Service Session
is a kind of Session that can be known from the template. A daemon is not a kind of Session: any Session may enter an
Environment with one. Requiring the daemon hooks of every wrapper would reject every Job on a queue whose Docker
Environment was written before `ENV_DAEMON`. The check is therefore over what a Session enters: a wrapper needs the
daemon hooks only when a Session that enters it enters a daemon's Environment after it. The two hooks go together, so a
wrapper either supports daemons or does not.

#### Syntaxes rejected

* **A `process` key on an Environment**, holding the daemon's command with its health and restart fields. It has no
  precedent: `<Service>` already puts the long-lived command in `script.actions`, with its policy on the entity, and
  an Environment's other commands are actions too.
* **A `placement: SESSION` mode on `<Service>` for form A.** Most of RFC 0009's rules do not fit a process inside the
  Task Session: scope, `completedTasks: RERUN`, cross-host endpoints, relocation, and Service Sessions with Environments
  of their own. Every one of them would need an "unless placement is SESSION" clause, and the daemon would still need
  rules for its place among the Environments, which an Environment's action gets for free.
* **A Step-level `sessionServices:` list.** It would need its own rules for where it sits among the Environments and
  for which Sessions run it. Attaching the daemon to an Environment gets both from the existing Environment order and
  from RFC 0010.

### For form B

#### Form B: one instance per host

A `WITH_CONSUMERS` Service runs one instance per host, which every Session of the Job on that host shares. This is the
natural reading of "on the same host", and it is what lets several Sessions share a loaded model or a cache. One
instance per Task Session was rejected for this RFC. It would cost a Service Session for each Task Session, and it
would need rules that none of this RFC's examples needs: a Service Session started and ended with each Task Session,
and a failure of either tied to the other. The examples that need software of their own, the detector and AlpaSim's
traffic server, are served by one instance per host. What is lost is a daemon with software of its own whose state
must belong to one Session, which has no form in this RFC: form A runs in the Tasks' software, in their container when
a Docker Environment wraps the Session, and form B is shared by the host's Sessions. One instance per Session can be
added later as another `placement` value. A field choosing between the two was rejected for the same reason.

#### Each host has its own restarts, and one host's failure fails the Service

Each host instance has its own count of restarts, because a fault on one host, such as a GPU in a bad state, should not
use up the restarts of the instances on other hosts. When one host's instance fails with no restarts left, the Service
is FAILED and its scope fails, as in RFC 0009. The alternative, to stop sending Tasks to that host and carry on
elsewhere, was rejected for this RFC because a scheduler cannot tell a bad host from a bad template: a detector image
that crashes on every host would then retry on each host in turn, and cost each host's instance its restarts, before the
Job failed. Failing at once bounds that cost. Excluding a host is [Future Work](#future-work).

#### An `ANY_HOST` Service does not depend on a `WITH_CONSUMERS` one

A Service that lists another reads its endpoint, and for a `WITH_CONSUMERS` Service that endpoint exists only on the
hosts that run its scope. The host the scheduler chooses for an `ANY_HOST` Service need not be one of them, so the
dependency is rejected. The alternative was to start a host instance on the host of every Service Session that depends
on the `WITH_CONSUMERS` Service, as on the host of every Task Session. It would remove the rejection of a queue's
`BY_DEFAULT` client Environment (see [Backward compatibility](#backward-compatibility)), at the cost of placement rules
that follow every chain of Services, and of host instances whose consumers are one Service each. This RFC keeps the
smaller rule; a queue that supplies a `WITH_CONSUMERS` Service makes its client Environment `ON_REQUEST`.

A `WITH_CONSUMERS` Service may depend on one of either placement: RFC 0009's scope rules put every Step in its scope
into the scope of a Service it depends on, so each of its hosts runs an instance of a `WITH_CONSUMERS` Service it lists.

#### No fixed port numbers for form B

A `WITH_CONSUMERS` Service runs on every host of its scope, beside other Jobs' Sessions and Services, and RFC 0009's
remedy for a fixed number that is taken, relocation to another host, does not exist for it. Two Jobs on one host that
fix the same number would leave one of them failing to start until that host's restarts, and so the Service, were used
up. The scheduler allocates every number instead.

#### Host loss uses no restart

RFC 0009 counts the loss of a Service host, apart from the exceptions of its step 6, as an instance failure, which uses
a restart, because the Service is then relaunched on another host. A host instance is not relaunched anywhere when its
host is lost: the host, its Tasks, and its instance are gone together, and the scope's Tasks go to other hosts, each
with its own host instance. Counting the loss against a restart budget would let a run of lost hosts, a common event on
preemptible capacity, fail a Service whose instances never failed. Under `RERUN`, the Tasks that completed on the lost
host are returned, as for any lost instance, apart from the cases [How Jobs Are
Run](../wiki/How-Jobs-Are-Run.md#services-placed-with-their-consumers) item 7 names.

The cost is that RFC 0009's bound on how often `RERUN` returns a Task, by `maxRestarts`, no longer holds across host
losses: §9.10 states the per-host bound, and a run of host losses can return Tasks without limit. Counting a loss
against the lost host's own restarts would not bound it either, since that host's count is never used again, and a
Service-wide count of losses would fail a Service for its hosts' preemption. A Task that a lost host's `RERUN` returns
would be lost anyway with any state of the instance it depended on, and the remedy for preemption is the same as for
any work that cannot survive it: require `attr.worker.preemptible` to be `false`, which How Jobs Are Run advises for
`RERUN` Services.

RFC 0009 lets a template omit `completedTasks` when `maxRestarts` is 0, and says how the omission is read in each case
where it matters. The loss of a host instance's host is the one case of form B that it does not cover. Under RFC 0009
the omission cannot matter on host loss, which is an instance failure apart from step 6's exceptions, in none of which
the omission matters, and with no restarts the Service is FAILED. Here the host instance is lost without the Service
failing, so the omitted value needs a reading. This RFC reads it as `RERUN`, as RFC 0009 reads an omitted value in the
other places where a new instance replaces the one the scope's Tasks ran against (when a Service it depends on begins a
new Service Session, and when a `RERUN` returns a Step it lists), and as the "Ending early" difference of [Form
B](#form-b-a-service-placed-with-its-consumers) already treats it as not `KEEP`. The alternative, reading it as `KEEP`,
would keep results that may depend on the lost instance's state, which RFC 0009 asks an author to declare with
`completedTasks: KEEP` rather than assume. The cost is borne by the shortest `WITH_CONSUMERS` template, which gives no
`restartPolicy`: it returns the Tasks that completed on a lost host, and its host instances are already never ended
early. An author whose results do not depend on the instance gives `completedTasks: KEEP`.

#### Ending a host instance early only under `KEEP`

A host may stop receiving Tasks of a scope long before the scope completes, and holding a Service Session there costs
its amounts. RFC 0009 already has a rule for ending a Service Session while its scope still has work, suspension, and it
allows it only under `KEEP`, since under `RERUN` a new instance discards what completed Tasks depend on. A host instance
follows the same rule, so this RFC adds no new condition. It also follows RFC 0009 in ending, before a suspension, each
Session on the host that holds the endpoint, rather than only exiting the Environments that read it as at scope
completion, since the host instance's next Service Session gets new ports and those Sessions' Tasks would keep the old
ones. Whether the scope has work is judged over the whole scope, not per host, so a `RERUN` host instance on a
host that gets no more Tasks is still supervised, and its failure still returns the Tasks that completed there.

#### No shared directory for form B in this RFC

An earlier draft of this RFC proposed a per-instance directory, `Service.<name>.Directory`, that a form B daemon and
its consumers could both read and write, with each side's container Environment mounting it. This RFC leaves it to
[Future Work](#future-work), for two reasons. First, the path of such a directory is known only
when the host instance is placed, while the way a Step or a Service tells its Docker Environment what to mount is an
Environment parameter, which RFC 0010 fixes when the Job is created, where `Service.*` is not in scope. Making it work
needs a new wrap-hook variable on both sides, for the wrapper of the Service Session and for the wrapper of the Task
Session. Second, every name of the form `Service.<name>.<x>` other than `File` can be a port name, so a new value there
needs a reserved name, and RFC 0009 keeps `Service.<name>.File.*` for values a Service publishes. A form B daemon and
its consumers talk over ports, or through shared storage that a `PATH` Job Parameter names; a daemon that shares files
with the Tasks through the Session's working directory is form A's case.

## ROS 2 Co-simulation over DDS

This section works through one application that uses both forms and RFC 0009's Services together: a robot work cell
whose parts are [ROS 2](https://docs.ros.org/en/jazzy/) nodes that talk over DDS. It is analysis, not normative text,
and it proposes no schema change. Its conclusion is that the ports, variables, daemons, and Services of RFC 0009 and
this RFC are enough to keep each run's nodes to themselves, through a pattern a queue can supply in one Environment
Template, so that a Job Template that uses it writes one line for each Step, or `WITH_CONSUMERS` Service, whose nodes
join the run. The facts about ROS 2, DDS, and Zenoh below are from the public pages linked beside them, read in December
2026; the template in [The pattern](#the-pattern) passes `openjd check` on the prototype, and its form A variant runs
under `openjd run` with a stand-in for the discovery server.

### The work cell

A work cell, such as a robot arm that picks parts from a conveyor, is tested in simulation before it is built. A
co-simulation runs the cell's parts as separate programs that exchange ROS 2 messages each control cycle: a physics
simulator, such as Gazebo, which publishes the arm's joint states and the camera images; an arm controller; a model of
the cell's programmable logic controller (PLC); models of the camera and the conveyor; a test driver that steps the
scenario the simulator is running; and a recorder, such as `ros2 bag record`, that writes every topic to a file for
later analysis. Each scenario is one Task. The parts often come from different vendors, in container images of their
own, and a scenario is valid only if every part ran from its start to its end in step with the others.

### How ROS 2 nodes find each other

ROS 2 runs over a middleware layer, by default Fast DDS
([ROS 2 middleware vendors](https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-Different-Middleware-Vendors.html)).
Under DDS:

1. **Discovery is by multicast, within a domain.** Nodes on the same `ROS_DOMAIN_ID` discover each other and nodes on
   different domains do not; every node uses domain 0 unless told otherwise
   ([The ROS_DOMAIN_ID](https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-Domain-ID.html)). By default a node
   tries to discover every node on its subnet that multicast reaches, and `ROS_AUTOMATIC_DISCOVERY_RANGE=LOCALHOST`
   narrows that to the same machine
   ([Improved Dynamic Discovery](https://docs.ros.org/en/jazzy/Tutorials/Advanced/Improved-Dynamic-Discovery.html)).
2. **The domain decides the ports.** The DDSI-RTPS standard derives each participant's default UDP ports from the
   domain ID `d` and a participant ID `p`: `7400 + 250d` for discovery multicast, `7410 + 250d + 2p` for discovery
   unicast, and `7401 + 250d` and `7411 + 250d + 2p` for user data
   ([Fast DDS well-known ports](https://fast-dds.docs.eprosima.com/en/latest/fastdds/transport/listening_locators.html)).
   So a domain takes a block of 250 ports, a 16-bit port allows domains 0 to 232, and on Linux, whose default ephemeral
   range is 32768 to 60999, domains 0 to 101 and 215 to 232 avoid it. One domain on one host holds about 120
   participants before their ports spill into the next domain's block (The ROS_DOMAIN_ID).
3. **A discovery server replaces multicast.** With `ROS_DISCOVERY_SERVER` set to a server's address, a Fast DDS node
   becomes a client of that server and uses no multicast; "only the DomainParticipants connected to the same server
   network discover each other", and once discovered, they exchange data directly, not through the server
   ([Fast DDS Discovery Server](https://fast-dds.docs.eprosima.com/en/latest/fastdds/discovery/discovery_server.html)).
   The server is one process, `fastdds discovery`, listening on a UDP address and port that the command line gives,
   by default 11811 ([environment variables](https://fast-dds.docs.eprosima.com/en/latest/fastdds/env_vars/env_vars.html),
   [ROS 2 tutorial](https://docs.ros.org/en/jazzy/Tutorials/Advanced/Discovery-Server/Discovery-Server.html)). The
   tutorial notes that ROS 2's command-line introspection tools may need a "Super Client" configuration to see the
   whole graph through a server.
4. **Shared memory needs the same host, as Fast DDS sees it.** Fast DDS sends data between participants on one host
   through shared memory, and decides that two participants share a host from their network interfaces. Two Docker
   containers therefore use shared memory when both run with `--network=host`, so they look like one host, and share an
   IPC namespace, the host's with `--ipc=host` or one container's, so they share the shared memory itself, and from Fast
   DDS Pro 3.7.0 each participant also sets the property `fastdds.shm.only_host_id_on_locators`. Without host networking
   they fall back to UDP; with host networking but separate IPC namespaces they take each other for the same host but
   cannot reach each other's memory, and do not communicate ([Fast DDS SHM in
   Docker](https://fast-dds.docs.eprosima.com/en/latest/docker/shm_docker.html)). A participant run by a more privileged
   user, such as root, can leave others unable to write its segments ([Shared Memory
   Transport](https://fast-dds.docs.eprosima.com/en/latest/fastdds/transport/shared_memory/shared_memory.html)).
5. **`rmw_zenoh` uses a router instead.** With ROS 2's Zenoh middleware, nodes find each other through a Zenoh router,
   `rmw_zenohd`, which listens on TCP port 7447 by default; a node connects to `tcp/localhost:7447`, multicast scouting
   is off, and `ZENOH_CONFIG_OVERRIDE` sets the endpoints. A router can connect to routers on other hosts. The domain
   ID is part of every key expression, so nodes of different domains do not talk even through one router
   ([rmw_zenoh](https://github.com/ros2/rmw_zenoh), [design](https://github.com/ros2/rmw_zenoh/blob/rolling/docs/design.md)).
   `ROS_AUTOMATIC_DISCOVERY_RANGE` does not apply to it (Improved Dynamic Discovery).

### How the work cell maps onto the forms

1. **The simulator** is the Task: one scenario each, with the scenario as a Task parameter.
2. **The arm controller, the test driver, and the recorder**, which can run in the simulator's own image, are form A
   daemons in Step Environments of the simulating Step, one set per Session.
3. **The PLC, camera, and conveyor models**, each in its own image, are form B Services with
   `placement: WITH_CONSUMERS`, one instance on each host that runs the simulator.
4. **A model that needs a GPU of its own**, such as a perception model, is an RFC 0009 `ANY_HOST` Service on a GPU host,
   which raises the question of DDS across hosts ([Across hosts](#across-hosts)). It is not given the address of a
   discovery server that is a `WITH_CONSUMERS` Service (§9.10 constraint 1), so a cell with such a part uses one
   discovery server for the Job, itself an `ANY_HOST` Service.
5. **Readiness** is `openjd_service_ready`, which a part's launch wrapper prints once the node has advertised its
   topics, read by a `STDOUT` health check. A ROS 2 node does not print it itself.

Which scenarios share a part follows from where each form runs ([Choosing a form](#choosing-a-form)). A form A daemon
serves every Task of its Session, one after another. A form B host instance serves every Session of the Job on its host
that uses it, at once and one after another, until the scope completes or, under `completedTasks: KEEP`, the host gets
no more of the scope's Tasks (form B item 4). An `ANY_HOST` Service serves every Session of the Job that uses it. So no
part but the Task itself is new for each scenario, and a part that keeps a scenario's state must reset itself when a
scenario starts, for example on a message from the test driver. A template keeps the scenarios that run at once on
different hosts by making each Session take something a host has only one of, such as the GPU in the pattern below. A
cell with an `ANY_HOST` part (item 4) needs a discovery server for the whole Job, whose graph joins the nodes of every
scenario, and keeping them apart is then left to the parts. One instance per Task Session, for a part with software of
its own that the Sessions on a host should not share, is [Future Work](#future-work).

RFC 0009 also requires every Service to declare at least one port, which a DDS node does not have, since DDS chooses its
own; the pattern's models declare a port for a status endpoint.

### Keeping two runs apart

If two Jobs run a co-simulation on one host, or on one subnet, their nodes in the default domain 0 discover each other
and join one graph: the PLC model of one run answers the simulator of the other. RFC 0014's ports do not help, because
DDS does not use a port the runtime gives it; it derives its ports from the domain. This is the one gap of the work cell
that is about the specification's mechanisms. Three ways to close it follow, judged by how little a ROS 2 template
writes and by whether the mechanism is of use beyond DDS.

#### Option 1: a discovery server for each run, as a daemon or a Service

The run's nodes find each other through a discovery server that the run starts, on a port the runtime or scheduler
allocates, and that only they are told about. A daemon or Service runs `fastdds discovery` on its allocated UDP port,
and an Environment sets `ROS_DISCOVERY_SERVER` to its address, so the server's clients are the processes that run
with that Environment's variables: the Tasks of a Session that enters it, and the daemons of the Environments the
Session enters after it. A process that is not given the address, such as a daemon of an Environment entered earlier,
keeps to multicast discovery in its domain and is in no run's graph. A client of a server
uses no multicast, and only the participants connected to the same server network discover each other (Fast DDS
Discovery Server), so two runs with servers of their own stay apart whatever domain each uses. Which form runs the
server decides which processes are given its address:

1. **Form A, in an Environment a Session requests.** One server for each Session that requests it. No Service is
   given its address, because a daemon's port is read only in its own Environment.
2. **Form B, a `WITH_CONSUMERS` Service with a client Environment.** One server for each Job on each host, whose
   address goes to the Job's Sessions there that request the client Environment, and to the Service Sessions there of
   its `WITH_CONSUMERS` Services that request it. An `ANY_HOST` Service may not request it (§9.10 constraint 1).
3. **An `ANY_HOST` Service.** One server for the whole Job, whose address any part can be given, which needs the
   networking of [Across hosts](#across-hosts). Its graph joins the nodes of every scenario of the Job (see [How the
   work cell maps onto the forms](#how-the-work-cell-maps-onto-the-forms)).

The same shape serves `rmw_zenoh`: the daemon or Service runs `rmw_zenohd` listening on an allocated TCP port, and the
Environment sets `ZENOH_CONFIG_OVERRIDE` to connect to it. Since nodes meet only through their router, two runs with
separate routers do not meet.

* **What a ROS 2 Job Template writes:** where a queue attaches the Environment Template of [The pattern](#the-pattern),
  `ENV_PARAMS` and `EXPR` in its extensions and one `- environment: RosGraph` line in each Step, or `WITH_CONSUMERS`
  Service, whose nodes join. Where no queue supplies it, the template carries the same 34 lines itself.
* **Use beyond DDS:** none of it is specific to DDS. It is the general pattern of a rendezvous process whose
  address the parts of a run read: the same as a Zenoh router, a message broker, or the coordinator of RFC 0009's
  examples.
* **New mechanism:** none.
* **Weak points:** `ROS_DISCOVERY_SERVER` is Fast DDS's variable. ROS 2's own `ROS_STATIC_PEERS` adds unicast peers for
  every DDS middleware, but does not restrict discovery to them, so it does not keep runs apart (Improved Dynamic
  Discovery). Other DDS implementations' own unicast peer settings have not been checked. Introspection tools, and a
  recorder of every topic, need a Super Client, which Fast DDS's `ROS_SUPER_CLIENT` variable gives ([environment
  variables](https://fast-dds.docs.eprosima.com/en/latest/fastdds/env_vars/env_vars.html)); the pattern's recorder sets
  it. The nodes of every run on a host still bind the unicast ports of their domain, so a host with many nodes in domain
  0 can run out of that domain's block, which a template may avoid by also setting `ROS_DOMAIN_ID`, probably for the
  server too, since a server and its clients are participants of a domain; that only spreads the ports, is not needed
  for isolation, and has not been tried. It is one more process for each graph.

#### Option 2: a value the runtime allocates from a range the template declares

A general mechanism: an Environment, or a Service, declares a named value and a range, such as `0-101`, and the runtime
or scheduler gives it a number from the range that no other live allocation of the same name on the host holds, read
like a port as `Env.Value.<name>` or `Service.<name>.Value.<name>`. A ROS 2 template uses it as the domain ID. Written
out:

```yaml
# Not part of this RFC: a sketch of Option 2 on an Environment.
values:
  - name: RosDomain   # Allocations of the same name on a host never share a number.
    range: "0-101"
variables:
  ROS_DOMAIN_ID: "{{ Env.Value.RosDomain }}"
  ROS_AUTOMATIC_DISCOVERY_RANGE: LOCALHOST
```

* **What a ROS 2 Job Template writes:** about six lines, and no extra process, where no queue supplies it.
* **Use beyond DDS:** some. Any number a process must have to itself on a host, such as an X display number for a
  virtual frame buffer, could use it.
* **New mechanism:** a new field, scope, and allocator, with rules for the scope of a value (Session or Job), for the
  name space of value names across documents and Jobs, and for running out of the range.
* **Why it does not isolate on its own:**
  1. A domain is unique only on the host that allocated it. Under the default discovery range, multicast reaches every
     host on the subnet, so two hosts that each give their run domain 5 join one graph, and the template must also set
     `LOCALHOST`, as above, after which it can reach no other host without a second mechanism, such as
     `ROS_STATIC_PEERS`, which adds the peers it names but restricts nothing.
  2. A domain is also a block of 250 ports that the runtime knows nothing about. Its allocator could give one of them
     to a daemon's port, and a process outside OpenJD could hold one. Keeping the block free would need a rule about
     DDS's port formula, which a general value cannot carry.
  3. Containers on different container networks do not receive each other's multicast, so for them the domain neither
     separates nor joins; they meet only with host networking, or through a unicast address such as a discovery
     server's.
  4. Under `rmw_zenoh` the domain separates only nodes that share a router; it does not stop a node from reaching one.

#### Option 3: leave it to each template

A template picks a domain ID itself, at random or from a hash of something unique to the run, and sets `LOCALHOST`. The
Expression Language has neither a random nor a hash function, so this is a few lines of `onEnter` script that print the
choice as `openjd_env`; it needs nothing new, but nothing stops two runs from choosing the same number. With the 102
domains below Linux's ephemeral range, two runs on a host clash with probability about 1%, four with about 6%, and eight
with about 25%, by the birthday arithmetic of choosing independently. A hash of the Job's name is worse: the same Job
submitted twice always clashes. And not every one of the 102 is as good as another: on Linux, domain 101 holds at most
54 processes on a host before their ports reach the ephemeral range (The ROS_DOMAIN_ID).

#### Recommendation

Option 1, which needs no change to this RFC or RFC 0009. It isolates by construction rather than by a number that must
be unique on a subnet, it works with host networking, and it is the only one of the three that also reaches across
hosts, with an `ANY_HOST` server (item 3), whose graph joins every scenario of the Job. Its cost against Option 2, about
34 lines and one process, falls once on the queue's Environment Template rather than on each Job Template. What Option 2
would give, a number with no process, is worth having for a use that has no rendezvous process to run; it is [Future
Work](#future-work), written out above with the rules it would still need. This recommendation should be revisited if a
ROS 2 middleware that matters to OpenJD users has no discovery server or router, or if a second use of host-unique
values appears. NVIDIA OSMO's ROS 2 cookbook uses Option 1 across hosts (see [Prior Art](#prior-art)).

### The pattern

A queue attaches this Environment Template, which supplies a discovery server for each Job on each host and a client
Environment that tells a process where it is. The server's port is UDP, so its health check is a `COMMAND`; `ss` is one
way to ask whether the port is bound.

```yaml
specificationVersion: "environment-2023-09"
extensions: [SERVICE, COLOCATED_SERVICE, ENV_PARAMS, EXPR]
services:
  # One Fast DDS discovery server for each Job on each host that runs its Tasks.
  - name: RosDiscovery
    placement: WITH_CONSUMERS
    ports:
      - name: ds
        protocol: UDP
    healthCheck:
      type: COMMAND  # The server binds UDP only, so the default TCP_CONNECT probe has nothing to connect to.
    restartPolicy:
      maxRestarts: 0  # A discovery server that dies has lost the graph; fail at once.
    script:
      actions:
        onRun:
          command: fastdds
          args:
            - "discovery"
            - "--server-id"
            - "0"
            - "--udp-address"
            - "{{ Service.RosDiscovery.ds.bindAddress }}"
            - "--udp-port"
            - "{{ Service.RosDiscovery.ds.port }}"
        onHealthCheck:
          command: bash
          args: ["-c", "ss -Hlun \"sport = :$1\" | grep -q .", "probe", "{{ Service.RosDiscovery.ds.port }}"]
environment:
  # Requested by name by each Step or WITH_CONSUMERS Service whose processes join the Job's ROS 2 graph.
  name: RosGraph
  activation: ON_REQUEST
  dependencies:
    - service: RosDiscovery
  variables:
    ROS_DISCOVERY_SERVER: "{{ join_host_port(Service.RosDiscovery.ds.connectAddress, Service.RosDiscovery.ds.port) }}"
```

The client Environment is `ON_REQUEST`, as How Jobs Are Run recommends for a `WITH_CONSUMERS` Service's client, so a
Job's `ANY_HOST` Services do not enter it. The discovery server requests no Docker Environment, so it runs on the Worker
Host, which needs `fastdds` and `ss` installed; a queue whose hosts lack them has the Service request its Docker
Environment with a ROS 2 image. A Job Template then joins each part to the run's graph by requesting
`RosGraph`. The model commands below are illustrative, and the queue also attaches a Docker Environment, as in the
detector example, that defines RFC 0009's Service wrap hooks and the daemon wrap hooks of [Wrap hooks](#wrap-hooks).

```yaml
specificationVersion: "jobtemplate-2023-09"
extensions: [SERVICE, COLOCATED_SERVICE, ENV_DAEMON, ENV_PARAMS, EXPR]
name: "Work Cell Co-simulation"
parameterDefinitions:
  - name: ScenarioCount
    type: INT
    default: 20
  - name: BagDir
    type: PATH
    objectType: DIRECTORY
    dataFlow: OUT

services:
  # Hardware models, each in its own image, one instance on each host that runs Simulate Tasks.
  - name: Plc
    placement: WITH_CONSUMERS
    dependencies:
      - environment: RosGraph
      - environment: Docker
        parameters:
          Image: "example.com/cell-plc-model:1"
    ports:
      - name: status  # RFC 0009 requires a port; DDS chooses its own, so this one serves the model's status.
    healthCheck:
      type: STDOUT  # The model's launch wrapper prints "openjd_service_ready" once its topics are advertised.
    script:
      actions:
        onRun:
          command: plc-model
          args: ["--status", "{{ join_host_port(Service.Plc.status.bindAddress, Service.Plc.status.port) }}"]
  - name: Conveyor
    placement: WITH_CONSUMERS
    dependencies:
      - service: Plc  # Starts only once the host's PLC model is READY.
      - environment: RosGraph
      - environment: Docker
        parameters:
          Image: "example.com/cell-conveyor-model:1"
    ports:
      - name: status
    healthCheck:
      type: STDOUT
    script:
      actions:
        onRun:
          command: conveyor-model
          args: ["--status", "{{ join_host_port(Service.Conveyor.status.bindAddress, Service.Conveyor.status.port) }}"]

steps:
  - name: Simulate
    dependencies:
      - service: Plc
      - service: Conveyor
      - environment: RosGraph
      - environment: Docker
        parameters:
          Image: "example.com/cell-simulator:1"
          Gpus: "all"
    hostRequirements:
      amounts:
        - name: amount.worker.gpu  # On one-GPU hosts, this runs one scenario at a time on each host.
          min: 1
    parameterSpace:
      taskParameterDefinitions:
        - name: Scenario
          type: INT
          range: "1-{{ Param.ScenarioCount }}"
    stepEnvironments:
      # Form A daemons in the simulator's own image, one per Session, entered once both models are READY.
      - name: Recorder
        healthCheck:
          type: STDOUT
        script:
          actions:
            onDaemonRun:
              # One recorder per Session, for every scenario it runs. It needs all of the server's
              # discovery data, so only it is made a Super Client.
              command: env
              args: ["ROS_SUPER_CLIENT=TRUE", "cell-recorder", "--out", "{{ Param.BagDir }}"]
      - name: ArmController
        healthCheck:
          type: STDOUT
        script:
          actions:
            onDaemonRun:
              command: arm-controller
    script:
      actions:
        onRun:
          command: cell-simulator
          args: ["--scenario", "{{ Task.Param.Scenario }}", "--lockstep"]
```

Where every part of a scenario can run in the Session, as form A daemons, and each Session should have a server of its
own, the queue supplies a form A server instead, and a Step requests `RosSessionGraph` in the same way. Where a Docker
Environment wraps the Session and the queue attaches `RosSessionGraph` after it, the daemon and its probe run in the
Session's container, so its image needs `fastdds` and `ss`, and `127.0.0.1` reaches the Tasks where the wrapper runs a
Session's wrapped actions in one network namespace, as §4.3.1 says it should:

```yaml
specificationVersion: "environment-2023-09"
extensions: [ENV_DAEMON, ENV_PARAMS, EXPR]
environment:
  # One discovery server for each Session that requests it, for the processes that run with these variables.
  name: RosSessionGraph
  activation: ON_REQUEST
  ports:
    - name: ds
      protocol: UDP
  variables:
    ROS_DISCOVERY_SERVER: "127.0.0.1:{{ Env.Port.ds }}"
  healthCheck:
    type: COMMAND
  script:
    actions:
      onDaemonRun:
        # The daemon sees this Environment's variables, so it unsets the one meant for the server's clients.
        command: env
        args: ["-u", "ROS_DISCOVERY_SERVER", "fastdds", "discovery", "--server-id", "0",
               "--udp-address", "127.0.0.1", "--udp-port", "{{ Env.Port.ds }}"]
      onDaemonHealthCheck:
        command: bash
        args: ["-c", "ss -Hlun \"sport = :$1\" | grep -q .", "probe", "{{ Env.Port.ds }}"]
```

### Containers, shared memory, and users

The Docker Environment the work cell uses decides whether the parts meet at all. Each part in a container of its own
reaches a loopback `connectAddress` only where neither side has a network namespace of its own (form B item 3), and Fast
DDS uses shared memory between containers when they have host networking and a shared IPC namespace, and that can fail
where a part runs as a more privileged user than the others. So a queue whose co-simulations should use shared memory
needs a Docker Environment that can run a Session's and a Service Session's containers with host networking, the host's
IPC namespace, and one user. The Docker sample in this repository runs its containers as one user, but offers neither
host networking nor the host's IPC namespace. Without host networking the parts still meet through the discovery
server's host address, which a scheduler gives when it cannot tell, but send their data over UDP. Host networking
without the host's IPC namespace is worse: Fast DDS then fails to deliver between containers. So the two modes go
together, or the template turns Fast DDS's shared memory transport off. None of this changes the specification: it is a
property of the queue's Docker Environment, which Environment Name Conventions could name in a later revision with
parameters for the network and IPC modes.

### Start order

A co-simulation often needs its parts up in an order, such as the PLC model before the conveyor that it drives. [How the
forms combine with RFC 0009 Services](#how-the-forms-combine-with-rfc-0009-services) lists the orders that can be
written. In the pattern, the conveyor lists the PLC model, the Step's daemons wait for both models, and the controller's
Environment, entered after the recorder's, waits for the recorder. Two orders cannot be written. A form B Service cannot
start after a daemon of a Task Session: a Service is never given such a daemon's address and is not held back by it. And
an `ANY_HOST` Service, such as the perception model, cannot start after a `WITH_CONSUMERS` one. Where a part must start
after another, both are made Services, the later one of a placement that may depend on the earlier, and the later lists
the earlier, as the conveyor lists the PLC model; or the later part waits at run time; DDS discovery is dynamic, so a
node that starts early finds the others when they appear, and only the simulator's first step needs every part present,
which it can wait for on its topics.

Daemons of one Session start in the order of their Environments, each READY before the next Environment is entered
([§4.6](../wiki/2023-09-Template-Schemas.md#46-environment-daemons-extension-env_daemon) item 9), even when none of them
uses another. A daemon that knows when it is ready can print its ready line then and use a `STDOUT` check, which makes
it READY at that line, rather than at the first successful probe of a `COMMAND` or `TCP_CONNECT` check, which
[§9.4](../wiki/2023-09-Template-Schemas.md#94-servicehealthcheck) runs at launch and then *readinessIntervalSeconds*
after each probe ends. After READY a `STDOUT` check sees only heartbeat lines, and only when *healthIntervalSeconds* is
given (§9.4), so a daemon that hangs while still running is caught by its health check only through a heartbeat it stops
printing. No field says that two daemons are independent; [Daemons that start
independently](#daemons-that-start-independently) in Future Work sketches one.

### A failure ends a lockstep run

A scenario that loses a part partway through is invalid even if the part comes back, since the part restarts out of
step. For a form A part that is what `maxRestarts: 0`, the default, already gives: the daemon's first failure fails its
Environment and cancels the running Task (§4.6 item 5), and the scheduler's ordinary Task retries run the scenario again
in a new Session, with every form A part started again.

A failure before the daemon is first READY uses a restart too, so with `maxRestarts: 0` a part whose start fails now and
then fails its Session, though no Task has run against it. A part whose start is flaky therefore retries it inside
*onDaemonRun*, in a supervisor that stays in the foreground as [How Jobs Are Run](../wiki/How-Jobs-Are-Run.md#daemons)
asks, for example by starting a server again that does not answer within a few seconds, and makes its health check
succeed only once every server it runs answers, for example by printing its ready line then under a `STDOUT` check, all
within its *readinessTimeoutSeconds*. That cannot fix a conflict with a process that keeps the port: a retry inside
*onDaemonRun* binds the same numbers, and only the runtime allocates new ones
([§4.6.1](../wiki/2023-09-Template-Schemas.md#461-environmentdaemonport)), when
[§4.6](../wiki/2023-09-Template-Schemas.md#46-environment-daemons-extension-env_daemon) item 4 re-enters the
Environment, which needs a restart. With `maxRestarts: 0` a conflict at start still fails the Session. For a part that
keeps restarts, and so accepts a relaunch after READY, a daemon whose bind fails, or whose supervisor sees a server's
bind fail, should exit at once with a non-zero status without printing `openjd_fail`, as [How Jobs Are
Run](../wiki/How-Jobs-Are-Run.md#daemons) says, so that item 4 can re-enter the Environment with new numbers rather than
relaunch the daemon in place; a daemon that keeps retrying until its *readinessTimeoutSeconds* elapses is never
re-entered. Such a part does not use a `TCP_CONNECT` check, whose probe can succeed against the process that holds the
port. The runtime watches one process for each daemon, so each process that must be supervised either gets its own
Environment, at the cost of starting them one at a time ([Start order](#start-order)), or runs in a daemon that
supervises its server processes itself and exits when one dies after it has reported ready, so that the runtime sees the
failure. [A start retry count](#a-start-retry-count) in Future Work sketches a field that would let the runtime retry a
start instead.

A form B part costs more. With no restarts, one host instance's failure makes the Service FAILED and fails its scope on
every host (form B item 6), so one model's crash fails every scenario of the Job that has not completed. Restarts do not
help much: under `completedTasks: KEEP` a relaunch cancels no running Task, so the scenario goes on against a part that
is out of step, and under `RERUN` a relaunch does run the affected scenario again, but returns every scenario that
completed on that host with it. A part whose failure should cost only one scenario therefore runs in form A, and resets
itself when a scenario starts; for one with software of its own, that needs one instance per Task Session, which is
[Future Work](#future-work). The pattern gives no part a `restartPolicy` other than the default, and its discovery
server states `maxRestarts: 0` only to show the choice.

### Across hosts

A part on another host, such as a GPU model in an `ANY_HOST` Service, gets from RFC 0009 one thing: an address and a
port of its own, which its consumers read as `Service.<name>.<port>.*`. That is enough for the discovery server: an
`ANY_HOST` discovery server is reachable from every host of the Job, so every part can be its client, which is what
OSMO's cookbook does with `{{host:discovery-server}}`. It is not enough for the data. Once discovered, DDS participants
send data directly to each other, on ports they choose themselves and to addresses they announce themselves, in both
directions. RFC 0009 gives neither side's data ports, since DDS does not use declared ports, and gives a Service no
address of its consumers. So across hosts the participants must reach each other's announced addresses directly: on
the hosts' own network, which means host networking for any part in a container, and with no firewall between the
hosts on the ports DDS derives. With `rmw_zenoh` the cross-host path is a router-to-router connection on one TCP
endpoint, which matches RFC 0009's endpoint: each host's router, a `WITH_CONSUMERS` Service, lists an `ANY_HOST`
router Service and connects to its `connectAddress` and port, which this RFC has not run. A way for a template to
state that its parts need host networking, which is not specific to DDS, is [Future Work](#future-work).

### A Windows component

A part that runs only on Windows, such as a vendor's controller software, beside Linux simulators cannot be a
`WITH_CONSUMERS` Service, which runs on the consumers' host. It is an `ANY_HOST` Service whose host requirements ask
for Windows, and it reaches the Linux parts across hosts as above. This needs nothing more of this RFC.

### What this section has not checked

No co-simulation has run under the prototype. The prototype runs a `WITH_CONSUMERS` Service only as the host instance of
its one host, no Docker wrapping Environment has been run with one (see the endpoint under a wrapping Environment, among
the items left open in [Prototype](#prototype)), and `fastdds` is not installed where it was checked. The pattern's
templates pass `openjd check` with a Docker Environment Template that defines the wrap hooks, and an `ANY_HOST` Service
that requests `RosGraph` is rejected for §9.10 constraint 1, as the pattern says. The form A variant runs under
`openjd run` with a Python process that binds the UDP port in place of `fastdds`: the daemon becomes READY through the
`ss` probe, and the Task reads `ROS_DISCOVERY_SERVER` with the allocated port, while the server runs without it. DDS
implementations other than Fast DDS, and the Zenoh router setups described, have not been tried. Each pattern starts its
server with `--server-id 0`, as the ROS 2 tutorial does, so two Jobs' servers on a host have the same server identity;
that they stay apart then has not been tested, and current Fast DDS documents the flag as deprecated.

## Security Considerations

### Who can reach a daemon

A daemon's ports are bound on `127.0.0.1`, which any process on the Worker Host can connect to, including the Tasks of
other Jobs and processes of other users. The loopback interface keeps the ports off the network, not away from other
local users. A Unix domain socket in the Session's working directory is reachable only by users who can reach that
directory, which on a worker that runs each Session as its own user is a stronger boundary. A template author should
prefer a socket where the daemon supports one, and enable the daemon's own authentication where it has one.

### A form B daemon's endpoint

A `WITH_CONSUMERS` Service's endpoint needs reaching only from its own host, so a scheduler should keep its ports from
being reachable from other hosts where the wrapping allows it, for example by binding `127.0.0.1` when it knows that
neither side runs in a network namespace of its own. A scheduler that cannot tell gives a non-loopback address of the
host, which the containers on it reach, at the cost of a port that other hosts may reach too unless a firewall stops
them. RFC 0009's [Security Considerations](0009-service.md#security-considerations) apply
otherwise: there is no authentication of clients and no isolation between Jobs, and `Service.*` values are not secrets.

### Logs

A daemon's output goes to the Session's log with the Tasks' output. A daemon that prints credentials or the data it
serves puts them there. `openjd_redacted_env` from a daemon sets nothing but its value is still redacted.

### A ROS 2 graph

The discovery server of [ROS 2 Co-simulation over DDS](#ros-2-co-simulation-over-dds) keeps runs apart, but not
securely: any process that can reach the server's port can join the graph, and DDS without its own security plugins
authenticates no participant. A server in a form A daemon is on `127.0.0.1`, reachable by every local process (see [Who
can reach a daemon](#who-can-reach-a-daemon)), and one in a `WITH_CONSUMERS` Service is reachable as [A form B daemon's
endpoint](#a-form-b-daemons-endpoint) says. A Job that must keep other users out of its graph needs DDS Security or
host isolation, as any DDS deployment does.

## Prior Art

* **Kubernetes native sidecar containers** (introduced in 1.28, on by default since 1.29): an init container with
  `restartPolicy: Always` starts before the pod's main containers, which wait for its `startupProbe` or readiness, keeps
  running beside them, is restarted in place without restarting them, and is stopped after they exit. It shares the
  pod's network namespace, so `localhost` reaches it, and its volumes, such as an `emptyDir`. This is form A's design:
  the pod is the Session, readiness gates the main containers, a restart does not fail them, and the stop comes after
  them. Sidecars start in the order listed, and each one's startup probe holds back the next container, which is the
  Environment order of several daemons (§4.6 items 2 and 9).
* **Kubernetes pods.** The containers of a pod share one network namespace, an IP address and port space, and can use
  SystemV semaphores or POSIX shared memory with each other
  ([Pods](https://kubernetes.io/docs/concepts/workloads/pods/)). That is the same-host path both forms rely on, and for
  DDS it is the arrangement Fast DDS's shared memory needs: one network stack and one IPC namespace for every
  participant. A pod gives it by construction, where an OpenJD Docker Environment must be configured for it (see
  [Containers, shared memory, and users](#containers-shared-memory-and-users)).
* **Kubernetes DaemonSets** run one pod on each node that matches a selector, such as a node-local cache or log shipper,
  with probes and restarts like any pod. Form B is a DaemonSet restricted to the nodes that run one Job's scope, started
  when the first Task there needs it, rather than on every node of the cluster.
* **Argo Workflows daemon steps and sidecars.** A step with `daemon: true` keeps running in the background while the
  workflow goes on, and is destroyed when the workflow leaves the template scope that started it; a `readinessProbe`
  holds back the steps after it until it is ready, later steps reach it as `{{steps.<name>.ip}}` or
  `{{tasks.<name>.ip}}`, a `retryStrategy` retries it, and a daemon that dies fails its template
  ([Daemon Containers](https://argo-workflows.readthedocs.io/en/latest/walk-through/daemon-containers/)). That is RFC
  0009's Service with its scope, readiness gate, endpoint, and restarts, in one pod that Kubernetes places like any
  other, so it corresponds to `ANY_HOST`. Its endpoint is an IP address, with the port left to the template, where RFC
  0009 allocates and names each port. An Argo sidecar runs in the same pod as a step's main container, so they share
  `localhost`, but the order in which they start is random, and the main container must poll for it
  ([Sidecars](https://argo-workflows.readthedocs.io/en/latest/walk-through/sidecars/)): form A's placement without its
  readiness gate. This RFC takes Argo's scope-bounded daemon unchanged from RFC 0009, and adds the readiness gate to
  the same-pod case.
* **NVIDIA OSMO groups.** An [OSMO](https://github.com/NVIDIA/OSMO) workflow's group is a set of tasks that are
  gang-scheduled, starting together on one node or several, that can reach each other by the token `{{host:<task>}}`,
  which resolves to a running task's host name or address; each group has exactly one `lead: true` task, and by default
  the group's status depends only on the lead's ([Parallel
  Workflows](https://nvidia.github.io/OSMO/main/user_guide/tutorials/parallel_workflows/index.html), [Workflow
  Lifecycle](https://nvidia.github.io/OSMO/main/user_guide/workflows/lifecycle/index.html)). OSMO calls groups whose
  tasks need different hardware, such as a simulator on a GPU host and a controller on an embedded board, heterogeneous
  gang scheduling ([Hardware In The
  Loop](https://nvidia.github.io/OSMO/main/user_guide/tutorials/hardware_in_the_loop/index.html)). Its ROS 2 cookbook
  runs `fastdds discovery` as one task of a group, and the other tasks set `ROS_DISCOVERY_SERVER` to the address of
  `{{host:discovery-server}}`, so they find each other without multicast
  ([ros2_comm.yaml](https://github.com/NVIDIA/OSMO/blob/main/cookbook/ros/comm/ros2_comm.yaml), [ROS 2: Multi-Node
  Communication](https://nvidia.github.io/OSMO/release/6.0/user_guide/how_to/ros2_comm.html)), and its
  hardware-in-the-loop cookbook uses the same server between a simulator and a board on different networks
  ([README](https://github.com/NVIDIA/OSMO/blob/main/cookbook/hil/README.md)). This is the precedent for [Option
  1](#option-1-a-discovery-server-for-each-run-as-a-daemon-or-a-service), with the server as an `ANY_HOST` Service and
  `{{host:...}}` as its `connectAddress`. An OSMO group differs from form B in what it places: a group is a fixed set of
  tasks started together wherever each fits, while a `WITH_CONSUMERS` Service follows its consumers, an instance on each
  host where the scheduler happens to run the scope's Tasks, started before the first of them and with no start together
  across hosts. OpenJD has no gang scheduling of Tasks; RFC 0009 lists co-scheduled Steps as separate future work. The
  lead's role, ending the group when its own work ends, is the role of the Tasks of a scope, whose completion ends the
  Service.
* **Nomad** tasks with a `lifecycle` block of `hook = "prestart"` and `sidecar = true` run beside a task group's main
  tasks, restarted under the group's restart policy, and Nomad's `system` jobs run on every node. They are the same two
  forms.
* **systemd** units with `BindsTo=` or `PartOf=` a session or another unit are started and stopped with it. A
  `Type=notify` service tells systemd it is ready with `sd_notify("READY=1")`, which is what the `STDOUT` probe and
  `openjd_service_ready` do. `Restart=on-failure` relaunches a unit after `RestartSec=`, and `StartLimitBurst=` limits
  how many starts may happen within `StartLimitIntervalSec=`, a rate rather than the lifetime count that `maxRestarts`
  is.
* **Slurm** runs a per-node `Prolog` and `Epilog` around each job's steps on a node, which sites use to start node-local
  daemons. A prolog has no readiness check and no supervision: a daemon it starts is the `nohup` pattern this RFC
  replaces, and its failure is noticed only when a job step fails.
* **Dask and Ray** start a worker or raylet per node beside a client, and Dask's nanny process restarts a dead worker.
  Their workers are shared by every task on the node, as a form B host instance is shared by every Session of the Job on
  its host.
* **Ray placement groups and actors.** A placement group reserves a set of resource bundles atomically, which Ray calls
  gang scheduling, and its `STRICT_PACK` strategy puts every bundle on one node or fails, where `PACK` only tries
  ([Placement Groups](https://docs.ray.io/en/latest/core/scheduling/placement-group.html)). An actor is a long-lived
  process that tasks call; `max_restarts`, 0 by default, restarts it, and its lifetime is its creator's unless it is
  detached, when it outlives the job
  ([Actor fault tolerance](https://docs.ray.io/en/latest/core/fault-tolerance/actors.html),
  [Actor lifetimes](https://docs.ray.io/en/latest/core/actors/named-actors.html#actor-lifetimes)). An actor in a
  `STRICT_PACK` group beside the tasks that call it is close to a form B host instance, with the same restart count
  and default; a detached actor is closer to a Service shared across Jobs, which neither RFC has. Ray expresses all of
  this in the program that the driver runs, with Python or Java calls, where OpenJD expresses it in a template that a
  scheduler reads before anything runs.
* **Docker Compose** has no per-host placement, but `network_mode: "service:<name>"` makes one container share
  another's network namespace, so they reach each other on `localhost`, which is the arrangement a form A daemon has
  inside a Docker Environment.

None of these ties a daemon's failure to the results of completed work, which is why form A has no `completedTasks`,
and form B uses RFC 0009's.

### What these systems already do, and what this RFC adds

Kubernetes covers form A for one pod, with native sidecars, and a per-node daemon for a whole cluster, with DaemonSets;
it has no per-Job, per-node instance that follows where a Job's pods land. Argo adds RFC 0009's scope-bounded Service
on top of Kubernetes, and a sidecar without a readiness gate. Ray covers co-location, long-lived processes, and
restarts, inside one Ray program. OSMO covers a gang of tasks that start together and find each other's hosts, which is
how its cookbooks run a ROS 2 discovery server. A Job built on any one of them can do what this RFC's examples do, by
the means of that system. What this RFC adds is the same behavior written once in a template that does not depend on
the scheduler: the same Job runs under `openjd run` on one workstation and on any farm whose scheduler implements the
extensions, and its daemons run with the Environments that a queue already supplies, such as a Conda or Docker
Environment, and amortize their start over the Tasks of a Session.

## Prototype

The prototype is the [`service-daemons-prototype`](https://github.com/mwiebe/openjd-rs/tree/service-daemons-prototype)
branch of [mwiebe/openjd-rs](https://github.com/mwiebe/openjd-rs), developed alongside this RFC. It is built on the
[`service-extension`](https://github.com/mwiebe/openjd-rs/tree/service-extension) branch, which implements RFC 0009 (see
[its Prototype section](0009-service.md#prototype)). At this RFC's head, the prototype is at
[`56362753`](https://github.com/mwiebe/openjd-rs/commit/56362753be43700518918cdd50797f8102fa3f96), on
`service-extension` [`bd04e402`](https://github.com/mwiebe/openjd-rs/commit/bd04e402c4a49c0d900ae5e3ebb9d2d3b6c7ddc4).
It implements `ENV_DAEMON` in `openjd-model`, `openjd-sessions`, and `openjd-cli`: template validation and Job creation
of §4.6 to §4.6.3, and daemons in Task Sessions and Service Sessions, which `openjd run` runs. On Linux, its
`openjd check` and `openjd run` pass all 113 tests under `conformance-tests/2023-09/ENV_DAEMON` (67 job templates, 3
environment templates, and 43 jobs), and still pass all 425 under `conformance-tests/2023-09/SERVICE` and all 481 under
`conformance-tests/2023-09/ENV_PARAMS` that run there. For `COLOCATED_SERVICE` it implements template validation and Job
creation of [§9.10](../wiki/2023-09-Template-Schemas.md#910-serviceplacement-extension-colocated_service) in
`openjd-model`, including the dependency check over the combined Job and the combined attribute check, and keeps each
Service's placement in the Job. `openjd run` is one host that runs one Task Session at a time, and runs a
`WITH_CONSUMERS` Service as the host instance of that host, through the same code as an `ANY_HOST` one, as [How Jobs Are
Run, *Services placed with their consumers*](../wiki/How-Jobs-Are-Run.md#services-placed-with-their-consumers) describes
for each host. On Linux, its `openjd check` and `openjd run` pass all 30 tests under
`conformance-tests/2023-09/COLOCATED_SERVICE` (16 job templates, 2 environment templates, and 12 jobs, 7 of which run a
`WITH_CONSUMERS` Service), and each invalid one is rejected for the rule it tests. On one host those 7 pass on a runner
that gives a `WITH_CONSUMERS` Service the behavior of an `ANY_HOST` one on loopback. They do not show what sets form B
apart, which needs a scheduler with more than one host, or one that runs several Sessions at once. In the numbering of
that section, what they do not show includes:

1. readiness per host (item 2);
2. a count of restarts per host (the section's opening paragraph, item 7), and one host's failure with no restarts left
   failing the scope on every host (item 6);
3. ending a `KEEP` host instance early (item 4);
4. host loss, and a host that reappears (item 7);
5. placing Tasks only on hosts that meet the Service's host requirements, with its amounts reserved apart (item 1);
6. several Sessions of the Job on one host using one host instance at the same time, a reason [Choosing a
   form](#choosing-a-form) gives to choose form B;
7. every rule's difference between this host and the others, such as a port kept from other hosts (item 3), a failure
   that returns only this host's Tasks (item 5), and a dependent that uses its own host's instance (item 8).

These parts of the proposal changed while the prototype was developed alongside it:

1. **A limit on a `TCP_CONNECT` check's `ports`.** The prototype's audit found that nothing bounded the list a health
   check probes. RFC 0009 then limited a Service's to 1 to 10 entries with no name repeated, and a daemon's check
   follows the same rule ([§4.6](../wiki/2023-09-Template-Schemas.md#46-environment-daemons-extension-env_daemon)
   constraint 4).
2. **Job-run fixtures and samples.** The 43 job fixtures under `conformance-tests/2023-09/ENV_DAEMON/jobs`, most of
   which the first draft listed as fixtures to add and the rest of which reviews and audits of this RFC asked for, the
   asset-cache sample `samples/v2023-09/job_templates/daemon-asset-cache.yaml`, and the Docker samples of the [detector
   example](#a-detector-in-its-own-container-beside-a-render) were written against the prototype.

These were hard to implement or are left open:

1. **A daemon beside the Session's actions.** The existing Session runs one action at a time. Each daemon instance, and
   each invocation of its `onDaemonHealthCheck`, runs with its own cancelation and log tag, so it runs while the Session
   enters later Environments and runs Tasks. A value a daemon redacts with `openjd_redacted_env` goes on one list for
   the Session, which every running action reads line by line, so it is redacted from the next line any of them prints.
2. **A daemon's exit is not the end of its output, and comes with other events.** A daemon may redirect its output and
   go on running, and a child it starts may hold its output open after it exits. The prototype watches the daemon's
   process apart from its output, and when the process exits, the probes stop, the Session starts no Task until a
   relaunch is READY, and a daemon with no restarts left fails the running Task. Its first runtime decided on the exit
   in several places, each of which learned of it at its own time, and its audits kept finding orderings in which a slow
   runtime, seeing the exit together with another event, decided wrongly. Each daemon now has one owner task, which asks
   the operating system whether the process has exited at each step, before the event or batch of messages the step
   takes, and decides with one state machine; every other part of the runtime reads the daemon's state through one
   function that runs the same machine with its own check, apart from a Service Session's `onRun` driver, which the
   Session's record of a daemon's failure wakes, and the Session's last read of the state the owner leaves when it ends.
   Its tests block the runtime across the exit and each other event, and check that the exit is taken first. This
   experience is the reason for [§4.6](../wiki/2023-09-Template-Schemas.md#46-environment-daemons-extension-env_daemon)
   items 2, 3, 5, 6, and 11's rule on how a runtime orders an exit (see [A runtime orders a daemon's exit by when it
   learns of it](#a-runtime-orders-a-daemons-exit-by-when-it-learns-of-it)), and for item 4's rule on what an exit
   leaves behind. On POSIX the prototype launches every action, a daemon's included, in a process group of its own, with
   `setsid`, or with a new process group for a daemon run as another user, as item 4 case 5 requires. When a daemon
   exits, the prototype ends the rest of its process group (on Windows, its process tree) and then reads the output as
   [§4.6](../wiki/2023-09-Template-Schemas.md#46-environment-daemons-extension-env_daemon) item 4 cases 1 to 4 say. The
   read stops at the bytes the pipe held when the group was ended, counted with `FIONREAD` on POSIX and with
   `PeekNamedPipe` on Windows, so output written after the count never counts as the instance's own. On Windows a
   daemon's pipe is read on a thread that reads only bytes the pipe reports waiting and hands each chunk on as it reads
   it, and it looks again at most 16 ms after it finds the pipe empty. At the exit the prototype reads the pipe dry
   once, the bytes it reports then, behind what that thread has handed on, so the read takes all of them without
   waiting, as on POSIX. The bytes that thread has already handed on are in hand, as item 4 case 1 says, and the
   65,536 bytes of case 2 are counted past them. Where the bytes cannot be counted (on Windows, when the pipe cannot be
   made), it reads the lines that come without a pause of 50 ms, for at most 5 s.

   One difference on Windows is not settled. If `PeekNamedPipe` counts the data of a write still in progress when its
   writer was ended, a read of those bytes waits until the pipe gets more data or closes: for as long as a process
   outside the tree holds the pipe open, or a process in it has not yet finished ending, since the prototype does not
   wait for that. What the wait holds up depends on when it happens:
   1. While the daemon runs, a wait by that thread holds up only the daemon's output. The runtime still acts on the
      daemon, and once the daemon has exited, the next case applies.
   2. At the exit, the count waits for the thread's read to end, or waits in its own read, and the exit read waits
      with it, so neither *onDaemonRun*'s *timeout* nor a cancel ends the wait. Item 4 case 2 reads without waiting.
      For a daemon run as the same user, the count runs on a thread of the async runtime and blocks it, so on a
      runtime with one thread every Session it runs stops too.

   The prototype has not been run on Windows to find out. At the exit it reads at most 65,536 bytes of the pipe,
   whatever `PeekNamedPipe` reports, after those the thread has already handed on.

   A child that leaves the group survives (item 4 below). The messages in the output the prototype takes as the
   instance's own count as item 4 case 3 says. For the re-entry test, a probe's success counts too, including one whose
   result is waiting when the runtime takes the exit or an `openjd_fail`. Two cases do not count:

   1. At the exit, a probe still in progress is discarded, as §4.6 item 8 says of an `onDaemonHealthCheck` in progress
      when `onDaemonRun` exits, including one whose check process has exited before its result reached the runtime.
   2. When it decides a failure (an `openjd_fail`, a timeout, UNHEALTHY), the prototype stops probing at once, so a
      probe in progress then does not count even if it would succeed while the runtime cancels the instance. This
      differs from item 4.

   A daemon that runs as another user goes through a helper process, which takes the exit when the process exits (on
   POSIX it watches the process; on Windows it asks every 50 ms or so, while the runtime reads its output promptly),
   then ends the group or tree and reads as above. On Windows the helper gives the daemon a stderr pipe of its own, and
   as §4.6 item 4 says of such a pipe, no line of it is taken as a message. Its exit read is tested on Linux. The
   Windows paths, same user and through the helper, are built and checked for Windows with `clippy` on Linux, and their
   tests that run only on Windows have not been run on a Windows host (item 4 below).

3. **The cancel of every action.** Making a daemon's cancel follow its cancelation method changed how `openjd-sessions`
   cancels any action, in two ways its base does not have: after a `NOTIFY_THEN_TERMINATE` cancel the action's output is
   read until the end of its notify period rather than for 1 s after the cancel, and a later and shorter cancel still
   applies. So when such a cancel comes after the command has exited while a process outside its process group still
   holds its output, the action ends at most 5 s after the exit, where the base ends it 1 s after the cancel.
4. **Processes left behind.** Cleaning up a Session kills each daemon's process group, including when the Session is
   dropped without cleanup, but a child that leaves the group, such as one started with `setsid`, is not killed. A
   daemon that runs as another user, and the same paths on Windows and macOS, are not yet tested on those hosts.
5. **Choices the specification leaves to implementations.** The prototype waits 250 ms before each relaunch of a
   daemon, which item 4 allows; `openjd run` backs off a Service's relaunches (none before the first, then 250 ms,
   doubling to at most 30 s), but not a daemon's. One record of the port numbers in use on the host is shared by
   `openjd run`'s Service ports and the daemons' ports, so a daemon is never given a number a Service holds or has
   released (§4.6.1). The prototype still redacts an `openjd_redacted_env` value that `onDaemonHealthCheck` prints,
   though item 7 honors no message from it; which of the two the specification means is open.
6. **A `WITH_CONSUMERS` Service's endpoint under a wrapping Environment.** `openjd run` cannot tell whether a wrapping
   Environment gives its actions a network namespace of their own. It gives a `WITH_CONSUMERS` Service the loopback
   `bindAddress` and `connectAddress` it gives an `ANY_HOST` one, also when a wrapping Environment may be entered by
   the Service's own Service Session or by a consumer's Session. This differs from item 3 of [Services placed with
   their consumers](../wiki/How-Jobs-Are-Run.md#services-placed-with-their-consumers). A wrapper with host networking
   reaches the endpoint, and one with a network namespace of its own does not reach it. For that case
   `openjd run` logs a line, after the Service's endpoints, that names the Service and the wrapping Environments that
   may be entered on each side. The [detector example](#a-detector-in-its-own-container-beside-a-render)'s Docker
   samples, run on Linux with Docker 25.0, show what each network gives:

   1. The form A daemon, in a container that joins the render Tasks' container's network, is reached on its loopback
      port with that container on Docker's default bridge network and with host networking.
   2. The detector's container uses host networking, because its `bindAddress` is loopback, and its `TCP_CONNECT`
      check passes. A render Task whose container uses host networking reaches it. One whose container is on the
      default bridge network has a loopback interface of its own, and its connection to the `connectAddress` is
      refused.
   3. With the Docker bridge's gateway address as the `bindAddress` and `connectAddress`, given by hand to the
      sample's Service wrap script outside `openjd run`, the detector's container uses host networking and binds that
      address. A container on the default bridge network reaches it there, and so does a TCP connection from the host,
      and it is not reachable on the host's loopback address. The bridge's gateway is an address of the host that both
      sides reach, as item 3 asks. Other hosts do not route to it by default, but the host accepts traffic to it on any
      interface, so keeping the port from other hosts where it can, as item 3 also asks, takes a firewall rule. The
      prototype does not give it, because it cannot tell that the wrapper is Docker on the default bridge.

## Implementation Impact

- **Rust (openjd-rs)**: For `ENV_DAEMON`, `openjd-model` gains the new fields, actions, and scope, and the validation of
  §4.6. Most of the work is in `openjd-sessions`. Its Session runs one action at a time today; a daemon runs beside the
  Session's other actions, and its health check runs beside both, so the Session needs a slot per daemon with its own
  cancelation and log attribution, a probe loop that outlives readiness, and the restart logic. RFC 0009's prototype
  added a second action slot for a Service's `onHealthCheck`, which this can build on. For `COLOCATED_SERVICE`, a
  single-host runner such as `openjd run` has one host, so a `WITH_CONSUMERS` Service behaves as an `ANY_HOST` one on
  that host, with the endpoint that [item 3](../wiki/How-Jobs-Are-Run.md#services-placed-with-their-consumers) asks for
  (the prototype differs under a wrapping Environment, among the items left open in [Prototype](#prototype)); the model
  needs the new field and the checks of §9.10.
- **Python (openjd-model-for-python, openjd-sessions-for-python)**: As for RFC 0009 and RFC 0010, the Python packages
  would get both extensions through their Rust-backed bindings to openjd-rs, extended to the new model fields and the
  daemon's Session behavior. The pure-Python pydantic model would need the same model changes as `openjd-model`.
- **Worker runtimes**: Form A is a change to the program that runs a Session, such as a worker agent. It must allocate
  loopback ports, run the daemon and its probes concurrently with the Tasks, relaunch it, and stop it in order. A
  scheduler needs no change to placement, but what validates a submission must add two checks that need the combined
  Job: the wrapper's daemon hooks and the rule against a wrapped `TCP_CONNECT` check (§4.6.3).
- **Schedulers**: Form B changes placement. A scheduler must start a host instance on a host before the scope's first
  Task there, place the scope's Tasks only on hosts that can also hold the Service Session, keep a state and a count of
  restarts per host, and apply `RERUN` per host. For `ENV_DAEMON` with `SERVICE`, a daemon that fails for good in a
  Service Session is a start or instance failure of the Service, except in the cases §4.6 item 11 names, and any
  relaunch after it begins a new Service Session (How Jobs Are Run, Service failure and restart, steps 2, 3, and 8), and
  Service ports are allocated apart from daemon ports on a host (§4.6.1).

Neither extension is harder in one language than another. There are no evaluation performance implications:
`Env.Port.*` is a handful of values resolved when a Session enters an Environment.

## Rejected Ideas

### Starting the daemon from `onEnter`

The status quo, a background process started in `onEnter`, was rejected for the four reasons in
[Motivation](#motivation): no readiness, no failure detection, no reliable stop, and no attribution of output. A rule
that the runtime tracks the processes an `onEnter` leaves behind would have to tell a process meant to serve the Tasks
from one left behind by mistake, and still would not say when the process is ready or that it has died. `onDaemonRun`
names the process, so the runtime knows what to probe, relaunch and stop.

### A Service with `placement: WITH_CONSUMERS` for form A

A `WITH_CONSUMERS` Service could cover form A's examples, at the cost of a Service Session for each daemon. It would not
share the Session's working directory or its software without entering the same Environments again, would not
amortize the start-up over a Session's Tasks any better, and needs a scheduler that implements Services. Form A is the
simpler tool for the common case, and form B exists for the daemon that needs software of its own.

### `Service.<name>.Directory` for form B

See [No shared directory for form B in this RFC](#no-shared-directory-for-form-b-in-this-rfc).

## Future Work

* **A shared directory for form B.** A per-host-instance directory that a `WITH_CONSUMERS` Service and its consumers can
  both reach, with the wrap-hook variables that both sides' container Environments need to mount it, and a reserved
  name for it under `Service.<name>`.
* **Excluding a host.** For a `WITH_CONSUMERS` Service, an option to stop sending Tasks to a host whose instance has no
  restarts left and carry on on other hosts, with a bound on how many hosts may fail before the Service is FAILED.
* **One instance per Task Session.** Another `placement` value, for a daemon that needs software of its own and state
  that no other Session may share, such as a model in a co-simulation that keeps one Session's state.
* **Probing a wrapped daemon's ports.** A wrapped daemon may not use a `TCP_CONNECT` probe today. A runtime could run
  the probe through the wrapper, or a wrapper could be given the daemon's ports, as `WrappedService.Ports` gives a
  Service's, to forward them, and the rule could then be lifted.
* **IPv6-only hosts.** Ports are on `127.0.0.1`. A host without IPv4 loopback would need an address value, such as
  `Env.LoopbackAddress`.
* **Monitoring for every Environment action.** [Issue
  #133](https://github.com/OpenJobDescription/openjd-specifications/issues/133) asks for monitoring of Environment
  actions in general. The daemon's health check is one form of it, and should share its vocabulary with whatever that
  issue becomes.
* **Values allocated from a range.** A named value that an Environment or Service declares with a range, which the
  runtime or scheduler allocates so that no two live allocations of the name on a host share a number, read as
  `Env.Value.<name>` or `Service.<name>.Value.<name>`. A ROS 2 template could use it as its domain ID, and any program
  that needs a number to itself on a host, such as an X display number, could use it too. [Option
  2](#option-2-a-value-the-runtime-allocates-from-a-range-the-template-declares) writes it out and says why this RFC
  recommends a discovery server instead.
* **Host networking as a requirement.** A way for a template to say that a Service or Step needs host networking, so
  that parts on different hosts can reach each other on ports they choose themselves, as DDS participants do, without
  a router (see [Across hosts](#across-hosts)).
* **Container network and IPC modes.** Parameters in [Environment Name
  Conventions](../wiki/Environment-Name-Conventions.md) for a Docker Environment's network and IPC modes, so that a
  template can ask for host networking and a shared IPC namespace together, which DDS shared memory needs (see
  [Containers, shared memory, and users](#containers-shared-memory-and-users)).
* **Ports that scale with the host.** A port group, a port with a `count` that may be a format string, read as a
  `list[int]` `Env.Port.<name>`, for a daemon that runs a server for each CPU. [Ports that scale with the
  host](#ports-that-scale-with-the-host) writes it out and compares it with raising the cap and with the pattern that
  works today.
* **A start retry count.** A *restartPolicy* field, *startRetries*, that lets the runtime retry a daemon's failed start
  without using a restart. [A start retry count](#a-start-retry-count) writes it out.
* **Daemons that start independently.** A field on a Job or Step Environment, *daemonWaitsFor*, that names the earlier
  daemons the Environment waits for, so that independent daemons start together. [Daemons that start
  independently](#daemons-that-start-independently) writes it out.

### Ports that scale with the host

A daemon that runs one server for each CPU needs a port for each server, and hosts have different numbers of CPUs. An
Environment's *ports* is a list of 1 to 10 names written in the template
([§4.6](../wiki/2023-09-Template-Schemas.md#46-environment-daemons-extension-env_daemon) constraint 3), so it cannot
follow the host. Take a daemon, such as a soft PLC that runs one PLC runtime for each CPU, that starts four servers,
each with a data port and a control port: it declares eight ports. On a 16-vCPU host the same daemon would start 16
servers and need 32 ports, which no template can declare. A co-simulation run in lockstep declared 20 ports across three
Environments: 8 for each of two such soft PLC daemons of four runtimes and 4 for a controller, each count fixed in the
template whatever the host's size. The options below are compared against three constraints:

1. **The fixed list.** A template is written once and runs on hosts of different sizes.
2. **Clashes between Sessions.** Several Sessions, of one Job or of several, share a host's loopback interface, and only
   the runtime knows every number it has allocated there (see [Ports are allocated, on loopback, and read only by their
   Environment](#ports-are-allocated-on-loopback-and-read-only-by-their-environment)).
3. **Health checks.** A `TCP_CONNECT` check probes ports by their names in *ports*, by default every TCP port, and
   succeeds when each one accepts a connection ([§9.4](../wiki/2023-09-Template-Schemas.md#94-servicehealthcheck)). It
   cannot probe a number that the runtime does not know.

#### Option (a): raise the cap

Permit more than 10 entries, for example 64. Nothing else changes: the template declares the most ports it may need,
`data0` to `data15` and `ctl0` to `ctl15`, and the daemon, which runs on the host and can read its CPU count, starts as
many servers as the host has CPUs, up to that ceiling, on the first ports, and leaves the rest unbound.

* **The fixed list:** follows the host up to the ceiling, with no new symbol, and no further. A host larger than the
  ceiling gets no more servers. Every port is written out, 32 entries for the example, and a 4-vCPU host has all 32
  numbers allocated to use 8.
* **Clashes:** none. The runtime allocates every number.
* **Health checks:** the default `TCP_CONNECT` check probes every TCP port, and the ports a smaller host leaves unbound
  never accept, so the daemon never becomes READY there. To become READY on every host, a check must give *ports* and
  name only ports that every host binds, at most 10 (§4.6 constraint 4), or be a `COMMAND` or `STDOUT` check that
  knows how many servers the host runs.

#### Option (b): a port group

A port with a `count` is a group of that many ports under one name. `count` may be a format string. The declaring
Environment reads the group's numbers as `Env.Port.<name>`, a `list[int]` in place of an `int`, and indexes it as
`Env.Port.<name>[i]`, or passes the list on through its *variables*, joined into a string as below.

```yaml
# Not part of this RFC: a sketch of a port group. OpenJD has no Session.Vcpus symbol today.
# Amounts are floats (§3.3.1), and int() fails on a fractional allocation.
ports:
  - name: data
    count: "{{ int(Session.Vcpus) }}"
  - name: ctl
    count: "{{ int(Session.Vcpus) }}"
variables:
  SERVER_DATA_PORTS: "{{ [string(p) for p in Env.Port.data].join(',') }}"
healthCheck:
  type: TCP_CONNECT
  ports: [ctl]   # Names the group: a probe succeeds when every member accepts a connection.
script:
  actions:
    onDaemonRun:
      command: start-servers
      args:
        - "--data-ports={{ [string(p) for p in Env.Port.data].join(',') }}"
        - "--control-ports={{ [string(p) for p in Env.Port.ctl].join(',') }}"
```

It would need these rules:

1. **When `count` is resolved.** A literal `count` is checked at template validation. A format string that reads only
   the values a daemon's `maxRestarts` may read (see [A daemon's policy is fixed for the
   Job](#a-daemons-policy-is-fixed-for-the-job)) is resolved and checked at Job creation, as §4.6 constraint 5 says for
   `maxRestarts`. One that reads a value fixed for the Session but known only once the Session is placed, such as the
   vCPUs allocated to it ([§3.3.1](../wiki/2023-09-Template-Schemas.md#331-amountrequirement)), sketched above as
   `Session.Vcpus`, is resolved when the Session enters the Environment, before the runtime allocates its numbers (§4.6
   item 1), and a value that fails to resolve or is out of range is then a failure to enter the Environment. A `count`
   never reads `Env.Port.*`, since it decides what is allocated. Whether it may read the Environment's parameters, which
   that list leaves out, is left to the RFC that adopts the group; they would let each Step set `count` to match the
   vCPUs that Step asks for.
2. **Range and cap.** A `count` is an integer from 1 to a cap for each group, and the members of every group and the
   single ports of one Environment count against one total cap, so that what the runtime allocates at each entry, and
   connects to at each probe, stays bounded. The caps are for implementers to set by measuring allocation and probe
   time on a loaded host; 256 is a placeholder.
3. **Relaunch and re-entry.** A relaunch in place keeps the count and every number (§4.6 item 4). Item 4's re-entry
   resolves `count` again with the rest of the Environment. Every value that `count` may read is fixed for the
   Session, so the re-entry gets the same count.
4. **Names and indices.** A group's name is one of the distinct names of *ports*. Its members have indices, from 0, and
   no names of their own. Whether a port gives `count` decides whether `Env.Port.<name>` is an `int` or a `list[int]`,
   so a template's types are known when it is validated. The group's size is known when the Session enters the
   Environment, so the runtime resolves then every format string of the Environment that reads a group, directly or
   through a `let` binding, its actions' *command* and *args* included, and an index past the group's size is a failure
   to enter the Environment, not a failure of the daemon.
5. **Health checks.** A `TCP_CONNECT` check's *ports* may name a group, which stands for every member, and the default
   check probes every member of every TCP group. The limit of 1 to 10 entries counts names; the caps of rule 2 bound
   the connections of one probe. A `COMMAND` check reads the list itself.

Against the constraints:

* **The fixed list:** follows the host only when `count` reads a value of the Session's placement, and OpenJD has
  none today. Without one, `count` reads a Job parameter, which follows the Job, and a daemon that still follows the
  host's CPUs itself is then in the position of Option (a), with a ceiling that the submitter chooses. Following the
  host needs a second addition, such as a symbol for the Session's allocated vCPUs. That value suits a host that runs
  several Sessions better than the host's whole CPU count, with which each Session would start a server for every
  CPU.
* **Clashes:** none. The runtime allocates each member as it allocates any port.
* **Health checks:** a `TCP_CONNECT` check probes every member by the group's name. It passes on every host when the
  daemon starts a server for each member, which it does when `count` is the number it runs. A daemon that runs fewer
  servers than `count` on a small host leaves members unbound, and fails the default check there as in Option (a).
* **Cost:** a new field, a `list[int]` form of `Env.Port.<name>`, and the five rules above.

#### Option (c): the pattern that works today

The daemon declares the ports it needs whatever the host, or none, and either:

1. **chooses its own numbers** for the servers, which
   [§4.6.1](../wiki/2023-09-Template-Schemas.md#461-environmentdaemonport) permits for a number the daemon declares no
   port for, at the risk that another Session on the host uses the same number (see below). It may pick them in
   *onEnter*, or have *onDaemonRun* bind port 0 so that the operating system picks them; or
2. **serves every server through one declared port**, with a protocol that names the server in each request, such as a
   path or header in HTTP, or a front-end process that routes each connection.

A number that the daemon chooses for itself can clash with one that the runtime allocated to another daemon on the
host, or the scheduler to a Service Session (§4.6.1). A bind to port 0 never takes a number that is bound at that
moment, but can take one that the runtime allocated, or another daemon chose, and that is not yet bound, or that is
unbound while its daemon is relaunched. The runtime never takes a number it has allocated, but can take one that a
daemon chose for itself and has not yet bound. A daemon that then fails to bind its number fails as any daemon does
if it exits or its health check fails, and §4.6 item 4 decides
what follows: a re-entry, which allocates new numbers and runs *onEnter* again, or a relaunch in place, which keeps
every number, one that *onEnter* picked included, and fails again for as long as the other process holds it, until
the daemon is FAILED and its Session fails (§4.6 item 5). Either side can be the one that fails: the daemon that chose
its own numbers, or the one that the runtime allocated a number to.

* **The fixed list:** follows the host, with no new schema.
* **Clashes:** the runtime does not know the numbers the daemon chooses for itself, so it can allocate one of them
  that is not bound at that moment to another daemon, and the daemon can take one the runtime allocated, as above.
  The single port has no clash.
* **Health checks:** a `TCP_CONNECT` check cannot probe a number the runtime does not know, so a daemon that chooses its
  own numbers checks its servers with a `COMMAND` or `STDOUT` check of its own. With one port, a `TCP_CONNECT` check
  probes only the front end.
* **Hand-off:** numbers that *onEnter* picks reach the daemon and the Tasks as variables it sets with `openjd_env`
  (§4.6 item 1), with the clash window then running from *onEnter* to the bind. Numbers that the daemon picks after it
  is launched cannot, since the runtime ignores `openjd_env` from *onDaemonRun* (§4.6 item 7), so the daemon writes
  them to a file in `Session.WorkingDirectory` for the Tasks to read. Either way they are not in the template's
  *variables*, and a tool that reads the template does not see where they go.

#### Recommendation

Option (b), as the general mechanism to adopt later, with Option (c) as the pattern until then. The [design
tenets](../wiki/Design-Tenets.md) ask for features that are general in nature rather than tailored to one use. A port
group is one rule for any daemon whose number of listeners depends on where it runs, and keeps the shape that the rest
of this RFC gives a daemon's ports: the runtime allocates, the Environment reads, and its *variables* hand the numbers
on. Against the constraints:

* Option (a) follows the host only up to a ceiling written in the template, which a later, larger host exceeds, and
  allocates every number on every host. Its default health check never passes on a host smaller than the ceiling, and
  a check that works everywhere probes at most the 10 ports every host binds or is a `COMMAND` or `STDOUT` check.
* Option (c) follows the host today, but the daemon that chooses its own numbers can clash with another Session's
  daemon, and either of them can fail for good; it gives up `TCP_CONNECT` probes of its servers, checking them with a
  check of its own; and it moves the hand-off out of the template's *variables*.
* Option (b) meets clashes, and meets the fixed list and health checks once OpenJD has a value of the Session's
  placement for `count` to read. Without one it is no better than Option (a) on the fixed list or health checks for a
  daemon that follows the host itself, apart from one entry in place of a written-out list.

It is not in this RFC because it adds schema and a second type for `Env.Port.<name>`, and because it follows the host
only with that value, which is an addition of its own with other uses, such as a thread count for a Task. Until
then a daemon that scales with the host and chooses its own numbers gives up the runtime's allocation for its
servers' ports, `TCP_CONNECT` probes of them, and the hand-off through *variables*, and keeps everything else of form
A; one that serves through one port keeps the allocation and *variables*, and its `TCP_CONNECT` check probes only the
front end. A soft PLC with four runtimes fits
in eight declared ports; to follow the host it needs Option (c). This should be revisited when templates that need more
ports than the host-independent list allows appear, or when OpenJD gains a value such as a Session's allocated vCPUs,
which lets Option (b) follow the host with no further addition.

### A start retry count

A daemon's failure before it has been READY since the Session entered its Environment uses a restart, as any failure
does ([§4.6.2](../wiki/2023-09-Template-Schemas.md#462-environmentdaemonrestartpolicy)), so a lockstep part with
`maxRestarts: 0` fails its Session when its start fails ([A failure ends a lockstep
run](#a-failure-ends-a-lockstep-run)). A separate count would let the runtime retry the start:

```yaml
# Not part of this RFC: a sketch of a start retry count.
restartPolicy:
  maxRestarts: 0
  startRetries: 2
```

It would need these rules, where "item" is an item of
[§4.6](../wiki/2023-09-Template-Schemas.md#46-environment-daemons-extension-env_daemon):

1. **What uses a start retry.** A failure of the daemon when no instance has been READY since the Session entered the
   Environment, by item 4's test of that, uses a start retry while one remains, and a restart only after that.
2. **Relaunch or re-entry.** Whether a start retry is a relaunch in place or a re-entry is item 4's choice, reading
   every condition on remaining restarts in items 3, 4 and 5 as "a start retry or a restart remains", and the restart
   that items 2 and 4 say a relaunch or re-entry uses as the count that rule 1 gives.
3. **When the retries lapse.** Once an instance has been READY since the entry, by the same test, the unused start
   retries lapse, and later failures use *maxRestarts* only.
4. **Counting.** Both counts are kept for each entry of the Environment, as *maxRestarts* is (item 5), and no re-entry
   by item 4 starts either count again.
5. **Range and default.** *startRetries* is an integer from 0 to 5, which may be a format string resolved and checked as
   *maxRestarts* is, at Job creation, and defaults to 0, so a template that does not give it means what it means today.
   Each retry can cost a whole *readinessTimeoutSeconds*, and a re-entry runs *onExit* and *onEnter* again too; a later
   RFC can raise the maximum without making a valid template invalid, which lowering it would.

Rules 1 and 3 use item 4's own test, so any ready line counts for both decisions or for neither. No Task has run against
the daemon before it is READY, since item 2 starts none while it is not, so no Task is running when a start retry ends
an instance. For a daemon that never becomes READY, the worst time from its first launch to a failed Session grows from
about (*maxRestarts* + 1) × *readinessTimeoutSeconds* to (*startRetries* + *maxRestarts* + 1) ×
*readinessTimeoutSeconds*, plus the cancelation of each instance, the *onExit* and *onEnter* of each re-entry, and any
wait before a relaunch: with `maxRestarts: 0`, `startRetries: 3` and a *readinessTimeoutSeconds* of 1800, about 2 hours.
A daemon's *maxRestarts* would then count only the start failures beyond *startRetries*, where a Service's counts every
one ([§9.5](../wiki/2023-09-Template-Schemas.md#95-servicerestartpolicy) item 1). That departs from the rationale [A
count of restarts per entry, with no rate window](#a-count-of-restarts-per-entry-with-no-rate-window), which keeps the
count reading as a Service's: a lockstep part needs no restart after READY but may need one before it, which one count
cannot say. Adopting it would change §4 item 14, §4.6 constraint 5 and items 2 to 5, §4.6.1, §4.6.2 item 1, How Jobs Are
Run's [Daemons](../wiki/How-Jobs-Are-Run.md#daemons) section, the `ENV_DAEMON` conformance README, this RFC's [A failure
ends a lockstep run](#a-failure-ends-a-lockstep-run), and the rationales [A daemon with ports that exits on its own
before READY gets new ports](#a-daemon-with-ports-that-exits-on-its-own-before-ready-gets-new-ports) and [A count of
restarts per entry, with no rate window](#a-count-of-restarts-per-entry-with-no-rate-window).

It is not in this RFC because a daemon can retry its own start today ([A failure ends a lockstep
run](#a-failure-ends-a-lockstep-run)), and nobody has measured how often a farm's Worker Hosts see the two cases that,
for a lockstep part, only the field covers: a port conflict that makes the daemon exit before READY, and a start fault
that the daemon cannot retry itself. Until then, each author of a lockstep part whose start is flaky writes the retry,
and the runtime's log shows only what the daemon prints about it. A measured rate of either case on loaded Worker Hosts
that a lockstep run would notice, found for example by counting failed binds (`EADDRINUSE`) over many starts, would make
the field worth adopting. Adding it later, with a default of 0, changes no valid template.

### Daemons that start independently

While a daemon is not READY, [§4.6](../wiki/2023-09-Template-Schemas.md#46-environment-daemons-extension-env_daemon)
item 2 holds back, among other things, three that order the daemons: entering an Environment after it, a launch or
relaunch of a later Environment's daemon, and the *onEnter* of another daemon's re-entry. So the daemons of one Session
start one at a time, in the order of their Environments, even when none of them uses another ([Start
order](#start-order)). The order keeps a rule that any change to it must keep too: an Environment's *onEnter* can read
an earlier daemon's ports, through that daemon's Environment's *variables*, and the numbers it reads are the ones the
daemon uses. A field could name the earlier daemons that an Environment waits for:

```yaml
# Not part of this RFC: a sketch of daemonWaitsFor. Each Environment runs a daemon; scripts are omitted.
stepEnvironments:
  - name: PlcA
  - name: PlcB
    daemonWaitsFor: []       # waits for no earlier daemon of this list
  - name: Controller
    daemonWaitsFor: [PlcA]   # waits for PlcA only
```

It would need these rules, where "item" is an item of §4.6:

1. **Where.** The field is permitted only on an entry of *jobEnvironments* or of a Step's *stepEnvironments*, where
   names are unique ([§4](../wiki/2023-09-Template-Schemas.md#4-environment) item 1), on an Environment with or without
   a daemon of its own, and names only earlier entries of the same list that define *onDaemonRun*, which template
   validation checks. An attached Environment is in neither list, may share a name with another Environment, and cannot
   give the field.
2. **Absent.** Without the field, everything item 2 holds back for the Environment waits for every earlier daemon, as
   today.
3. **Given.** With it, the three things item 2 holds back for this Environment, its entry, its daemon's launches and
   relaunches, and its re-entry's *onEnter*, wait only for the daemons it names. A named Environment that the Session
   does not enter, for example because of its *enableIf*, holds nothing back. The daemons of Environments entered before
   the list, such as a Job Environment's for a Step Environment, still hold it back.
4. **Tasks.** A Task still waits for every daemon of its Session, and in a Service Session the Service's actions wait as
   they do today (item 11).
5. **Ports.** A daemon that, in the template, some later entry of the same list does not wait for is never re-entered:
   every failure that item 4 would make a re-entry is a relaunch in place, in every Session that enters its Environment,
   since that later Environment may have read its numbers before the runtime learns of the failure. The rule is
   conservative: it gives up item 4's remedy also where the later entry is not entered, or could not have read the
   numbers first because an entry between them waited for the daemon. The alternative, exiting the later Environments
   and entering them all again, runs their *onExit* and *onEnter* again and resets their daemons, which costs more and
   is visible to the template.
6. **Stop.** The stop order is unchanged: the reverse of entry (item 6).

The rule the order keeps holds: a named daemon is READY before *onEnter* runs, and for the others the numbers are final
by rule 5, though the daemon may not be READY yet, which the template declared it does not need. Rule 5 gives up item
4's remedy for a port conflict for those daemons, item 2 gains a case for each pair of daemons, and item 9 and How Jobs
Are Run's [Daemons](../wiki/How-Jobs-Are-Run.md#daemons) section, which restate the order, need rewording, as do §4
*Environment*, which gains the field, §4.6's constraints and this RFC's [Validation](#validation), §4.6 item 4, whose
re-entry rule 5 overrides, §4.6.1, which says that such a daemon is re-entered by item 4, and the rationale [A daemon
with ports that exits on its own before READY gets new
ports](#a-daemon-with-ports-that-exits-on-its-own-before-ready-gets-new-ports), which relies on nothing after the
Environment having started, the rationale [The Session's exit does not wait for its
daemon](#the-sessions-exit-does-not-wait-for-its-daemon), which says a later daemon's relaunch waits because it may
depend on the earlier one, this RFC's [How the forms combine with RFC 0009
Services](#how-the-forms-combine-with-rfc-0009-services) case 1 and [Start order](#start-order), and the `ENV_DAEMON`
conformance README. If [A start retry count](#a-start-retry-count) is adopted too, rule 5 keeps a start retry of such a
daemon in place as well.

It is not in this RFC because the order's measured cost is small. In one run of three daemons that used none of each
other, on one host that is not a farm's Worker Host, the order took 3.5 s from the first launch to the last READY, where
the slowest of the three took about 1.3 s from its own launch to READY, so it cost about 2.3 s per Session, 2.9% of that
Session, if the three start as fast together as alone. A daemon that boots for a minute, and holds every later one for
that minute, is assumed, not measured; with *n* such daemons the order would take *n* minutes per Session where a start
together takes one. A `STDOUT` check can shorten the order's wait today ([Start order](#start-order)). A boot of tens of
seconds or more measured on a farm's Worker Host, with two or more such daemons in one Session, or Sessions short enough
that the sum of the boots is a large share of them, would make the field worth adopting. Adding it later, with its
absence meaning today's order, changes no valid template.

## Copyright

This document is placed in the public domain or under the CC0-1.0-Universal license, whichever is more permissive.
