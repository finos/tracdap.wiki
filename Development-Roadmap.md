We are working hard to release all the major capabilities of the platform in the open source edition of TRAC. This list is an overview of the major capabilities that have been released so far, as well as those that are in progress and planned for the near future.

* 0.1: Metadata Service ✓
* 0.2: Model Runtime for Python ✓
* 0.3: Data Service ✓
* 0.4: Local execution, TRAC D.A.P. moves to FINOS ✓
* 0.5: Orchestrator, gateway & authentication ✓
* __0.6: Cloud storage & data enhancements ←__
* 0.7: Policy service, fine-grained access control
* 0.8: Advanced analytics

You can get up to date information from our [high level milestones](https://github.com/finos/tracdap/milestones)

As well as these functional areas, we are constantly working on deployment patterns, developer experience, documentation, compliance and enterprise readiness. Our goal is to make the platform as easy to use and deploy as possible, and answer most enterprise compliance requirements out of the box.


### Metadata Service

Read, write and search the TRAC metadata. This allows app developers to start prototyping web-apps that will be built on the TRAC platform. The capabilities for tagging, searching, updates and temporality, including a fully consistent point-in-time view, are largely complete. Definitions of individual object types will evolve as the capabilities using those objects are built in other components.

### Model Runtime for Python

Includes the TRAC model API for Python and the runtime execution engine. This allows model developers to start building models against the TRAC APIs and execute them in a local sandbox environment. The initial implementation includes the full graph execution engine, long-lived sessions and dev-mode job translation (infers job definitions from local models, for easy sandbox development). Generation of model metadata will also be supported in the initial version.

### Data Service

Read, write and query data from the data layer according to TRAC metadata. This will allow data to be stored and retrieved in apps built against the TRAC web API. The initial implementation will provide read and write capabilities and a local backend for the data plugin API. Query will be added later.

### Orchestrator

Orchestrate jobs on the platform, using the TRAC metadata to build instructions for the model runtime. Combined with the previous three components, this will allow an end-to-end run, where data and models are loaded into the platform and a job is submitted to use those models and data in the execution of a flow. The results will be available in the data API. The initial implementation will include an implementation of the executor plugin API for local execution. It will also include the API for coordinating jobs between orchestrator instances, also with a local implementation.

### Platform Gateway

Request translation and routing, the current implementation supports gRPC, gRPC-Web, REST/JSON, HTTP proxy and HTTP 1 -> 2 framing.
Web sockets support will be added in 0.6, for gRPC client-streaming uploads. The gateway provides authentication using a provider mechanism that intercepts incoming requests. Providers can be added using the TRAC plugin mechanism, results from the provider are assembled into JWT which is used in the core platform services.

_In live deployments some capabilities of the gateway may be provided by cloud services or standard infrastructure offerings - routing, load balancing etc. It is fine to use some capabilities of the TRAC gateway and not others._

### Cloud Platform Plugins

Implementation of the platform plugins allows TRAC to use the native services of each platform for data/compute tasks, as well as providing integration into other platform services (e.g. secret management).

### Policy Service

Object-level access control, sign-off, resource allocation and business vocabulary are all managed by the policy service. All these features are configured using policy objects and processed through a generic policy engine, to separate application workflow from the TRAC platform. Separation between applications can be achieved using either logical "applications" in the policy service (which can share resources according to their access control policies) or physically separated tenants (which must import / export resources and use separate service accounts for communicating with back-end resources).

### Advanced Analytics

Dynamic SQL push down allows optimized querying over all data held in the TRAC platform, using query capabilities of the underlying technology stack (Big Query, Athena, Data Lake Analytics, HIVE). In-chain overlays allow models or SQL fragments to be inserted into a calculation chain as part of a model run.

### Deployment and compliance

Deployable packages for the platform and core plugins are published with every release of TRAC. Packages for model and app developers are available on PyPI and NPM and the platform libraries are available in Maven. Each release also includes a compliance report, with outputs from the compliance scans on all platform components, available on the GitHub releases page.