.. _sdk-architecture:

ML SDK architecture
===================

The ML SDK for Vulkan® provides tools and libraries for converting ML models into
deployment assets and executing ML workloads through Vulkan®. It connects an
offline asset pipeline to an application's Vulkan® execution environment.

This document explains component boundaries and developer workflows. Component
API references and implementation documents provide the deeper detail. Platform
support and version compatibility are maintained in the :ref:`Platforms` table
and the :doc:`compatibility guide </compatibility>`.

.. contents:: On this page
   :local:
   :depth: 2

System boundaries
-----------------

The SDK contains five components: Emulation Layer, Model Converter, Scenario Runner,
VGF Library, and Workload Library.

There are three principal boundaries:

* **Model preparation:** a framework-specific exporter produces TOSA input.
  Framework training and export tools are outside the SDK.
* **Deployment assets:** Model Converter produces VGF content containing code,
  constants, and the metadata needed to construct an execution sequence.
* **Vulkan® execution:** a runtime consumer creates resources and pipelines,
  records commands, and submits work to a Vulkan® implementation. The SDK's
  emulation layers can implement ML extensions using Vulkan® compute.

The application remains responsible for choosing an integration path and
connecting workload execution to its input data, output consumers, and rendering
or compute schedule. Native acceleration and available operations depend on the
target Vulkan® implementation and its advertised capabilities.

Components and relationships
----------------------------

Asset flow and VGF Library dependencies are shown separately below. Vulkan®
calls and Emulation Layer integration are covered under
:ref:`Vulkan® implementation and emulation`.

The VGF asset is shared by three runtime integration choices.

.. figure:: assets/diagrams/sdk-components.svg
   :name: sdk-components
   :align: center
   :alt: Model Converter writes a VGF asset, which can be consumed by Scenario Runner, Workload Library, or an application using VGF directly.
   :width: 617.484375px

   One converted VGF asset can feed three runtime integration paths.

.. figure:: assets/diagrams/sdk-vgf-dependencies.svg
   :name: sdk-vgf-dependencies
   :align: center
   :alt: Model Converter uses VGF Library encoding. Scenario Runner and direct VGF applications use decoding. Workload Library uses decoding when VGF support is enabled.
   :width: 696px

   VGF API users: encoding during conversion and decoding during consumption.

Workload Library uses VGF decoding only when its VGF support is enabled; it can
also prepare standalone workloads without that dependency.

.. list-table:: Component responsibilities
   :header-rows: 1
   :widths: 20 45 35

   * - Component
     - Responsibility
     - Main interfaces and artifacts
   * - :doc:`Emulation Layer </emulation-layer/docs/in/architecture>`
     - Implements graph and tensor extension behavior through Vulkan® layers,
       translating supported workloads into compute operations.
     - Vulkan® entry points; graph and tensor layer manifests.
   * - :doc:`Model Converter </model-converter/docs/in/architecture>`
     - Transforms supported TOSA input into SPIR-V™ graphs and VGF execution
       metadata, including compute-shader segments for supported custom shaders.
     - Command-line tool; TOSA FlatBuffer or MLIR input; VGF output.
   * - :doc:`Scenario Runner </scenario-runner/docs/in/architecture>`
     - Constructs and executes scenarios, manages resources and commands, and
       collects results and diagnostics.
     - JSON/CLI workflow, C++ and Python APIs; VGF, shaders, graph inputs, and data.
   * - :doc:`VGF Library </vgf-lib/docs/in/architecture>`
     - Encodes and decodes deployment assets. Exposes modules, sequences,
       resources, bindings, and constants without creating Vulkan® objects.
     - C/C++ encoder and decoder APIs, Python bindings, VGF Dump and Updater tools.
   * - :doc:`Workload Library </workload-lib/docs/in/architecture>`
     - Provides application integration for VGF and standalone compute or
       data-graph workloads, with resource inspection and execution management.
     - C++ API; application-owned or library-owned Vulkan® context and resources.

Model Converter and Scenario Runner depend on VGF Library. Workload Library
uses it when VGF support is enabled and can also be built for standalone
workloads without that support. Scenario Runner also uses Workload Library
to prepare direct compute, standalone graph, optical-flow and eligible VGF dispatches,
including the experimental standalone graph-binary path. Workload Library records
prepared executions into Scenario Runner's command buffers and owns internal
resources for imported VGF workloads. Scenario Runner retains external resources,
records surrounding commands and submits the buffers. VGF dispatches with inferred
source overrides, shared tensor/image resource groups or backing shared with
deferred alias resources retain direct segment execution. Executor selection precedes
resource setup; failures do not switch execution paths.
Emulation Layer is selected through Vulkan®
layer discovery and activation; runtime consumers reach it through Vulkan® calls.

Model conversion and the deployment asset
-----------------------------------------

.. figure:: assets/diagrams/sdk-conversion.svg
   :name: sdk-conversion
   :align: center
   :alt: Model Converter transforms and partitions TOSA, uses established upstream LLVM/MLIR lowering and new experimental downstream lowering, and packages the result through VGF Library.
   :width: 675px

   Model-to-VGF flow with upstream LLVM/MLIR lowering and Model Converter's experimental downstream changes.

The normal model deployment flow begins with framework export to TOSA. Model
Converter accepts TOSA FlatBuffer or MLIR input, including MLIR bytecode. The
TOSA Tools dependency supplies FlatBuffer-to-MLIR translation. Conversion then
uses the MLIR pass manager to transform that representation.

The pipeline coordinates normalization, canonicalization, type narrowing,
constant folding, model partitioning, resource planning, and serialization.
Its VGF dialect represents execution sequences and segments, including the
boundaries between graph segments and custom compute-shader segments. Options
and input content determine which transformations apply.

The established lowering is implemented upstream in LLVM/MLIR. In particular,
``TosaToSPIRVTosa`` lowers TOSA operations to the SPIR-V™ graph/TOSA
representation, working with the SPIR-V™ dialect's graph and tensor support.
LLVM/MLIR also supplies constant, type, ABI, and capability transformations.
Model Converter assembles these passes with its partitioning, VGF dialect,
resource handling, and packaging logic.

Model Converter carries new experimental lowering in ``patches/llvm.patch``,
including changes for block-scaled tensors and the experimental ``TOSA.1x.1``
import. Those downstream changes are planned for upstreaming once all required
Vulkan® and SPIR-V™ extensions are public. The converter's
``--target-tosa-version`` option caps TOSA import selection for VGF output.

See the :doc:`Model Converter architecture </model-converter/docs/in/architecture>`
for the detailed conversion pipeline.

The resulting VGF asset contains:

* A **module table** containing graph or compute modules and their entry points.
* A **sequence table** describing ordered execution segments and their bindings.
* A **resource table** describing inputs, outputs, intermediates, and constants,
  including applicable shapes, strides, formats, and alias relationships.
* A **constants section** containing payloads needed by the workload.

VGF combines FlatBuffers metadata with a fixed header and a constants section.
It can carry SPIR-V™ code and GLSL/HLSL source modules. For VGF compute modules,
Scenario Runner includes GLSL compilation and optionally enables HLSL. Workload
Library has separately optional GLSL and HLSL compilers. The format supports
shader placeholders and an experimental external graph-binary marker. The
runtime consumer supplies the corresponding shader or binary. Experimental
block-scaled resources carry separate scale metadata. Execution depends on the
selected runtime path, its build, and the target device's capabilities. The
component architecture pages describe those requirements.

VGF can be distributed as a file or embedded in application packaging. Its
decoder exposes views over supplied content, so the consumer must respect the
backing storage lifetime. The format carries execution descriptions; Vulkan®
pipeline creation and resource allocation happen in the runtime consumer.
See the :doc:`VGF format specification </vgf-lib/docs/in/file_format>` for the
binary layout and compatibility rules.

Runtime integration
-------------------

Applications and exploration tools can consume the same deployment asset at
different integration levels.

Workload Library
^^^^^^^^^^^^^^^^

An application loads VGF content or constructs a standalone workload, inspects
resource requirements, and creates or wraps a Vulkan® context. It creates a
session, supplies module implementations where required, and configures the
session. It then binds resources and prepares execution. Shared compiled state
can reuse pipelines across sessions.

The library can allocate resources or use application-owned Vulkan® resources.
Prepared execution can either record into an application command buffer or
record, submit, and wait through the library's ``run()`` operation. With an
application command buffer, the application controls submission and
synchronization with surrounding work. Borrowed contexts, resources, and source
data must remain valid for the lifetimes specified by the API.

Scenario Runner
^^^^^^^^^^^^^^^

A developer describes resources and commands in JSON or constructs a scenario
through the C++ or Python API. Scenario Runner resolves those descriptions,
loads data and modules, creates Vulkan® execution state, records commands, and
runs the scenario. A scenario can mix VGF dispatches with other supported
commands, including compute and graph dispatches. Output files, downloaded
resources, profiling information, and diagnostics support exploration.

For VGF exploration, VGF Dump can generate a scenario template. The developer
supplies the intended resource data and execution configuration before running
it. The :doc:`VGF execution tutorial </vgf_run_tutorial>` describes this workflow.

Direct VGF integration
^^^^^^^^^^^^^^^^^^^^^^

An application can use the VGF decoder directly and translate its metadata into
Vulkan® objects and commands. In this path the application manages resource
allocation, descriptor bindings, graph and compute pipelines, graph sessions,
recording, synchronization, and submission. VGF Library supplies the decoded
asset representation and makes no Vulkan® API calls.

Vulkan® implementation and emulation
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

This figure illustrates the native-feature path. Layers may still exist in the
loader chain; native ML features do not require SDK emulation.

.. figure:: assets/diagrams/sdk-runtime.svg
   :name: sdk-runtime
   :align: center
   :alt: Applications and Scenario Runner call Vulkan® through the loader to an implementation that provides the required ML features.
   :width: 696px

   Runtime consumers reach native ML features through Vulkan®.

The Vulkan® loader dispatches calls through enabled layers to the underlying
implementation. A target can provide the required ML features itself. The
SDK's Emulation Layer provides an alternative implementation of supported
features using graph and tensor layers:

* ``VK_LAYER_ML_Graph_Emulation`` implements data-graph pipelines and sessions.
  It processes supported graph instructions and constructs compute operations,
  with session memory planning for intermediate data. TOSA and Motion Engine
  instruction sets and optical-flow workloads use this graph infrastructure.
* ``VK_LAYER_ML_Tensor_Emulation`` implements tensor objects, views, descriptor
  handling, and related operations. A SPIRV-Tools pass lowers tensor-using compute
  shaders directly in SPIR-V™, for both graph-generated and application-supplied
  shaders. See :doc:`emulation-layer/docs/in/architecture` for supported constructs
  and limitations.

In the current SDK, **graph emulation requires the tensor emulation layer**.
Enable the graph layer before the tensor layer in the Vulkan® layer chain.
Tensor emulation can also be used on its own.

The underlying Vulkan® implementation/driver is also called an installable
client driver (ICD).

.. figure:: assets/diagrams/sdk-runtime-emulation.svg
   :name: sdk-runtime-emulation
   :align: center
   :alt: Graph emulation requires the tensor emulation layer. The Vulkan® loader can also dispatch calls directly to the tensor layer or ICD.
   :width: 696px

   Graph emulation uses tensor emulation; other calls can bypass layer handling.

The diagram shows representative paths through the enabled layers.
Graph-layer tensor calls use the tensor layer; compute and supporting calls
reach the underlying implementation. The underlying implementation must
provide the features not supplied by the enabled layers.

Both layers depend on an underlying Vulkan® implementation to execute work.
Emulation is useful for development and functional exploration; its execution
strategy and performance should be distinguished from a target's native ML
implementation. Enabled extensions, operations, data types, and resource formats
must be supported by the selected execution path.

Developer workflows
-------------------

.. figure:: assets/diagrams/sdk-user-workflow.svg
   :name: sdk-user-workflow
   :align: center
   :alt: Export a model, convert it to VGF, inspect the asset, select an execution environment, and explore execution with Scenario Runner.
   :width: 345.265625px

   Prepare and explore a VGF workload with Scenario Runner.

Choose native support or the required emulation layers for the target environment.
VGF Dump generates a template; the scenario can also be constructed through the API.
See the :doc:`VGF execution tutorial <vgf_run_tutorial>` for supplying inputs and comparing results.

For an existing model, export TOSA, convert it to VGF, and inspect the resulting
modules and resource requirements. Use Scenario Runner to explore execution
and compare results with the expected outputs. Select compatible SDK/component
versions and a Vulkan® execution environment before investigating differences.

.. figure:: assets/diagrams/sdk-application-workflow.svg
   :name: sdk-application-workflow
   :align: center
   :alt: Integrate a VGF asset through Workload Library or direct decoding, then connect resource lifetimes and synchronization to the application.
   :width: 645.265625px

   Two integration levels for the same VGF asset.

For application integration, use Workload Library's samples to establish a
resource and command-buffer integration strategy, or implement the direct VGF
path when the application needs to manage that translation itself. Package the
asset and connect execution to the application's resource lifetimes and
synchronization.

A workload can also start from existing SPIR-V™ modules or a programmatic
description. Standalone compute and data-graph workloads can be constructed
through Workload Library or Scenario Runner without model export or VGF
generation. Workload Library also exposes a standalone optical-flow factory.
VGF Library's encoder is available when a tool needs to package
modules, resources, and sequences directly.

The :ref:`faq-sample-models-vgfs-workloads` guidance links to model tutorials,
scenario examples, and Workload Library integration samples.

Technology and dependency roles
-------------------------------

.. list-table:: Concepts used across the SDK
   :header-rows: 1
   :widths: 25 75

   * - Technology
     - Role
   * - MLIR and TOSA
     - MLIR supplies extensible IR and pass infrastructure. TOSA represents
       tensor operations and their semantics. Model Converter uses TOSA,
       SPIR-V™, and VGF dialects during conversion.
   * - SPIR-V™ graphs and tensors
     - ``SPV_ARM_graph`` and ``SPV_ARM_tensors`` represent graphs and tensors.
       ``TOSA.001000.1``, experimental ``TOSA.1x.1``, and
       ``Arm.MotionEngine.100`` identify extended instruction sets used by
       graph workloads. Emulation of ``TOSA.1x.1`` requires the experimental
       ``VMEL_ENABLE_TOSA_1X`` build option.
   * - Vulkan® tensors
     - ``VK_ARM_tensors`` exposes tensor resources, views, memory bindings, and
       descriptors so workloads can exchange tensor data through Vulkan®.
   * - Vulkan® data graphs
     - ``VK_ARM_data_graph`` exposes graph pipelines, sessions, and dispatch.
       ``VK_ARM_data_graph_instruction_set_tosa`` and
       ``VK_ARM_data_graph_optical_flow`` add operation-specific support.
   * - Vulkan® compute and synchronization
     - Compute pipelines execute custom shaders and emulated operations.
       Command buffers, descriptor sets, barriers, queues, and fences connect
       execution to the rest of the application.

LLVM/MLIR and TOSA Tools support model conversion; FlatBuffers supports asset
metadata and TOSA serialization. SPIRV-Tools supports SPIR-V™ processing and
tensor shader lowering, while glslang supports GLSL compilation. Optional DXC
support enables HLSL compilation in supported runtime consumers. The Vulkan®
headers supply API declarations; a Vulkan® loader and implementation are separate
runtime requirements. JSON, argparse, and pybind11 support configuration,
command-line tools, and Python bindings.

Detailed feature support and extension links are maintained in the SDK
introduction, :doc:`FAQ </faq>`, and component documentation. These descriptions
should be read alongside the selected component versions and device capability
queries.
