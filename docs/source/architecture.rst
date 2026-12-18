.. _sdk-architecture:

ML SDK architecture
===================

The ML SDK for Vulkan® provides tools and libraries for converting ML models into
deployment assets and executing ML workloads through Vulkan®. It connects an
offline asset pipeline to an application's Vulkan® execution environment.

This document explains component boundaries and developer workflows. Component
API references and implementation documents provide more detail. For platform
support and version compatibility, see the :ref:`Platforms` table and the
:doc:`compatibility guide </compatibility>`.

.. contents:: On this page
   :local:
   :depth: 2

System boundaries
-----------------

The SDK contains five components: Emulation Layer, Model Converter, Scenario Runner,
VGF Library, and Workload Library.

The workflow has three main stages:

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

The following figures show asset flow and VGF Library dependencies. Vulkan®
calls and Emulation Layer integration are covered under
:ref:`Vulkan® implementation and emulation`.

The VGF asset is shared by three runtime integration choices.

.. figure:: assets/diagrams/sdk-components.svg
   :name: sdk-components
   :align: center
   :alt: Model Converter writes a VGF asset. Scenario Runner, Workload Library, or an application using VGF directly reads it.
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

Model Converter and Scenario Runner depend on VGF Library.

Scenario Runner and Workload Library divide execution responsibilities as follows:

* Scenario Runner uses Workload Library to prepare direct compute, optical-flow,
  eligible VGF, and standalone graph dispatches. Standalone graph dispatches
  include the experimental graph-binary path.
* Workload Library records prepared executions into Scenario Runner's command
  buffers and owns internal resources for imported VGF workloads.
* Scenario Runner retains external resources, records surrounding commands, and
  submits the command buffers.

VGF dispatches with inferred source overrides, shared tensor/image resource
groups, or backing shared with deferred alias resources use direct segment
execution. Executor selection precedes resource setup, and failures do not
switch execution paths.

Runtime consumers reach Emulation Layer through Vulkan® calls after Vulkan® layer
discovery and activation.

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
Model Converter's VGF dialect represents execution sequences and segments,
including the boundaries between graph segments and custom compute-shader
segments. Conversion options and input content determine which transformations
apply.

Upstream LLVM/MLIR implements the established lowering. The ``TosaToSPIRVTosa``
pass uses the SPIR-V™ dialect's graph and tensor support to lower TOSA operations
to the SPIR-V™ graph/TOSA representation. LLVM/MLIR also supplies constant, type,
application binary interface (ABI), and capability transformations. Model
Converter combines these passes with its partitioning, VGF dialect, resource
handling, and packaging logic.

Model Converter carries new experimental lowering in ``patches/llvm.patch``,
including changes for block-scaled tensors and the experimental ``TOSA.1x.1``
import. Those downstream changes are planned for upstreaming once all required
Vulkan® and SPIR-V™ extensions are public. For VGF output,
``--target-tosa-version`` sets the highest TOSA import version Model Converter
can select.

See the :doc:`Model Converter architecture </model-converter/docs/in/architecture>`
for the detailed conversion pipeline.

The resulting VGF asset contains:

* A **module table** containing graph or compute modules and their entry points.
* A **sequence table** describing ordered execution segments and their bindings.
* A **resource table** describing inputs, outputs, intermediates, and constants,
  including applicable shapes, strides, formats, and alias relationships.
* A **constants section** containing payloads needed by the workload.

VGF combines FlatBuffers metadata with a fixed header and a constants section.
It can carry SPIR-V™ code, OpenGL Shading Language (GLSL) source modules, or
High-Level Shading Language (HLSL) source modules.

.. list-table:: Shader compilation for VGF compute modules
   :header-rows: 1

   * - Runtime consumer
     - GLSL compilation
     - HLSL compilation
   * - Scenario Runner
     - Included
     - Optional
   * - Workload Library
     - Application-supplied callback
     - Application-supplied callback

Applications using the Workload Library register a compiler callback through
``SessionOptions::sourceCompiler`` to compile GLSL or HLSL source into SPIR-V™.
Modules that already contain SPIR-V™ do not require a callback.

The VGF format supports shader placeholders and an experimental external
graph-binary marker. The runtime consumer supplies the corresponding shader or
binary. Experimental block-scaled resources carry separate scale metadata.
Execution depends on the selected runtime path, its build configuration, and
the target device's capabilities. The component architecture pages describe
these requirements.

You can distribute VGF as a file or embed it in application packaging. Its
decoder exposes views over supplied content, so the consumer must respect the
backing storage lifetime. The format carries execution descriptions. The runtime
consumer creates Vulkan® pipelines and allocates resources.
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
It provides two ways to execute prepared work:

* Record commands into an application command buffer. The application controls
  submission and synchronization with surrounding work.
* Call ``run()`` to record commands, submit them, and wait for completion.

Keep borrowed contexts, resources, and source data valid for the lifetimes
specified by the API.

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

.. note::

   Graph emulation requires the tensor emulation layer. Enable the graph layer
   before the tensor layer in the Vulkan® layer chain. You can also use tensor
   emulation on its own.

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
Emulation supports development and functional exploration. When comparing it
with the target's native ML implementation, consider differences in execution
strategy and performance. The selected execution path must support the enabled
extensions, operations, data types, and resource formats.

Developer workflows
-------------------

.. figure:: assets/diagrams/sdk-user-workflow.svg
   :name: sdk-user-workflow
   :align: center
   :alt: Export a model, convert it to VGF, inspect the asset, select an execution environment, and explore execution with Scenario Runner.
   :width: 345.265625px

   Prepare and explore a VGF workload with Scenario Runner.

Before you begin, select compatible SDK and component versions. For a released
SDK, use the tagged manifest listed in the :doc:`compatibility matrix </compatibility>`.

To prepare and explore an existing model:

1. Export the model to TOSA.
2. Convert the TOSA model to VGF.
3. Inspect the resulting modules and resource requirements.
4. Select a Vulkan® execution environment with native support or the required
   emulation layers.
5. Generate a scenario template with VGF Dump or construct the scenario through
   the API.
6. Supply the input data and execution configuration.
7. Run the scenario with Scenario Runner.
8. Compare the results with the expected outputs and investigate differences.

See the :doc:`VGF execution tutorial </vgf_run_tutorial>` for supplying inputs and
comparing results.

.. figure:: assets/diagrams/sdk-application-workflow.svg
   :name: sdk-application-workflow
   :align: center
   :alt: Integrate a VGF asset through Workload Library or direct decoding, then connect resource lifetimes and synchronization to the application.
   :width: 645.265625px

   Two integration levels for the same VGF asset.

Choose an application integration path:

* **Integrate through Workload Library.** Use its samples to see how your
  application can manage resources and command buffers.
* **Integrate VGF directly.** Use the VGF decoder and have your application
  translate the metadata into Vulkan® objects and commands.

Package the asset and integrate execution with your application's resource
lifetimes and synchronization.

You can also create workloads from existing SPIR-V™ modules or programmatic
descriptions. Use Workload Library or Scenario Runner to construct standalone
compute and data-graph workloads without model export or VGF generation.
Workload Library also provides a factory for standalone optical-flow workloads.
Tools can use the VGF Library encoder to package modules, resources, and
sequences directly.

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
tensor shader lowering. Scenario Runner uses glslang to compile GLSL and
optionally DXC to compile HLSL. The Vulkan® headers supply API declarations.
A Vulkan® loader and implementation are separate runtime requirements. JSON,
argparse, and pybind11 support configuration, command-line tools, and Python
bindings.

The SDK :doc:`introduction </introduction>`, :doc:`FAQ </faq>`, and component
documentation describe feature support and link to extension specifications.
Check this information against the component versions you selected and the
capabilities reported by your device.
