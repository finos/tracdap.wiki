The major components of the platform will be released in sequence as they are ready. Here is the expected sequence:

* 0.1: Metadata Service ✓
* 0.2: Model Runtime for Python ✓
* 0.3: Data Service ✓
* 0.4: Local execution, TRAC D.A.P. moves to FINOS ✓
* __0.5: Orchestrator ←__
* 0.6: Policy Service
* 0.7: Platform Gateway (early implementation, 50% complete)
* 0.8: Hadoop plugins
* 0.9: AWS plugins
* 0.10: GCP plugins

Nobody has asked us for an Azure backend yet, please get in touch if you'd like to help with that!

The initial version of each component will include the core functionality needed to make it work and local implementations of the backend plugin APIs. A key milestone occured at release 0.4, when it became possible to run a model end-to-end in a local environment. Release 0.5 will expand this with the capability to run multi-model workflows.

### Metadata Service

Read, write and search the TRAC metadata. This allows app developers to start prototyping web-apps that will be built on the TRAC platform. The capabilities for tagging, searching, updates and temporality, including a fully consistent point-in-time view, are largely complete. Definitions of individual object types will evolve as the capabilities using those objects are built in other components.

### Model Runtime for Python

Includes the TRAC model API for Python and the runtime execution engine. This allows model developers to start building models against the TRAC APIs and execute them in a local sandbox environment. The initial implementation includes the full graph execution engine, long-lived sessions and dev-mode job translation (infers job definitions from local models, for easy sandbox development). Generation of model metadata will also be supported in the initial version.

### Data Service

Read, write and query data from the data layer according to TRAC metadata. This will allow data to be stored and retrieved in apps built against the TRAC web API. The initial implementation will provide read and write capabilities and a local backend for the data plugin API. Query will be added later.

### Orchestrator

Orchestrate jobs on the platform, using the TRAC metadata to build instructions for the model runtime. Combined with the previous three components, this will allow an end-to-end run, where data and models are loaded into the platform and a job is submitted to use those models and data in the execution of a flow. The results will be available in the data API. The initial implementation will include an implementation of the executor plugin API for local execution. It will also include the API for coordinating jobs between orchestrator instances, also with a local implementation.

### Platform Gateway

Request translation and routing, the current implementation supports gRPC, gRPC-Web, REST/JSON, HTTP proxy and HTTP 1 -> 2 framing. Development of the core functionality was brought forward to support development of client applications.

Once the first four components are complete, this will be extended to support protocol negotiation and the full matrix of HTTP 1 and 2 clients and servers, as well as plugins for authentication hooks and role-mapping into JWT tokens. Initial support for load balancing (using gRPC LB protocol) may not be included, as infrastructure-level solutions are easy to configure on all major cloud platforms.

### Policy Service

Object-level access control, sign-off, resource allocation and business vocabulary are all managed by the policy service. All these features are configured using policy objects and processed through a generic policy engine, to separate application workflow from the TRAC platform. Separation between applications can be achieved using either logical "applications" in the policy service (which can share resources according to their access control policies) or physically separated tenants (which must import / export resources and use separate service accounts for communicating with back-end resources).

### Hadoop & Cloud Platform Plugins

Implementation of the platform plugins allows TRAC to use the native services of each platform for data/compute tasks, as well as providing integration into other platform services (e.g. key management).