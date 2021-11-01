# 1. Write FleXR Kernel
## 1.1 Concept
In FleXR, a kernel is a unit for parallel expansion and offloading. FleXR kernels are implemented on RaftLib kernel, and it is possible to activate kernel ports for remote/local communication and duplicate output ports for multiple downstream kernels at runtime. The FleXR system consists of pipelined kernels, but the FleXR design makes kernel development and deployment phases completely transparent to each other. So, developers do not need to consider how their kernels are used in distributed pipelines at the deployment phase.

Kernels are classified into Source, Sink, and Intermediate by their input/output ports. Source and Sink are the kernels for Device I/O; the source kernel is only with output ports while the sink kernel has only input ports without any output. The intermediate kernel is a kernel having both input and output ports. In FleXR, all kernels to be offloaded are intermediate kernels.


## 1.2. Kernel Directory
Basically, FleXR can be installed on the host system, and it is possible to write kernels separately. However, for simplicity, this guide describes how to add and build a new kernel in the FleXR directory.
A kernel should be added under the directory `flexr/flexr_kernels`, and the directory structure of `flexr_kernels` is below.
```
flexr_kernels
|-- include
|   |-- intermediate
|   |-- sink
|   |-- source
|   `-- yaml
|       |-- intermediate
|       |-- sink
|       |-- source
|       `-- yaml_parser.h
`-- source
    |-- intermediate
    |-- sink
    |-- source
    `-- yaml
        |-- intermediate
        |-- sink
        `-- source
```


## 1.2. Example Kernel Template
### Kernel Header
```
/* flexr_kernels/include/intermediate/example_kernel.h */
# pragma once
#ifdef __FLEXR_KERNEL_KERNEL_NAME__

#include <flexr_core/include/core.h>

namespace flexr
{
  namespace kernels
  {
    class ExampleKernel: public FleXRKernel
    {
      public:
        ExampleKernel(std::string id);
        raft::kstatus run() override;
    }
  }
}

#endif
```
`__FLEXR_KERNEL_KERNEL_NAME__` is a macro to selectively build the kernel with its dependencies. The initial setup to run the kernel is done in the constructor, and the kernel execution logic is implemented in the `run` function.


### Kernel Body
```
/* flexr_kernels/source/intermediate/example_kernel.cc */
#ifdef __FLEXR_KERNEL_KERNEL_NAME__

#include <flexr_kernels/include/intermediate/example_kernel.h>

namespace flexr
{
  namespace kernels
  {
    ExampleKernel::ExampleKernel(std::string id): FleXRKernel(id)
    {
      setName("ExampleKernel");
      portManager.registerInPortTag("input_a", flexr::PortDependency::BLOCKING);
      portManager.registerInPortTag("input_b", flexr::PortDependency::NONBLOCKING);
      portManager.registerOutPortTag("output_c", utils::sendLocalBasicCopy<int>);
    }

    raft::kstatus ExampleKernel::run()
    {
      types::Message<int> *inputA  = portManager.getInput<types::Message<int>>("input_a");
      types::Message<int> *inputB  = portManager.getInput<types::Message<int>>("input_b");
      types::Message<int> *outputC = portManager.getOutputPlaceholder<types::Message<int>>("output_c");

      if(inputB != nullptr) outputC->data = inputA->data + inputB->data;
      else outputC->data = inputA->data + 10;

      portManager.sendOutput("output_c", outputC);
      portManager.freeInput("input_a", inputA);
      portManager.freeInput("input_b", inputB);

      return raft::proceed;
    }
  }
}

#endif
```
All kernels are implemented by inheriting FleXRKernel. The constructor must have an id parameter at least, which is used to differentiate kernels of the same name. In the constructor of ExampleKernel, two inputs and one output tag are registered by portManager. `input_a` is of the `BLOCKING` dependency and `input_b` has `NONBLOCKING`. These dependencies of `BLOCKING` and `NONBLOCKING` indicate the primary and optional relationship of input ports. `output_c` is registered with `sendLocalBasicCopy<int>`, a function copying the output message for the case where the output of kernel is sent to multiple downstream kernels.

In the `run` function of ExampleKernel, two inputs, `inputA` and `inputB` of the `flexr::types::Message<int>` type, are retrieved. `outputC` is the memory buffer of the output message as a placeholder to send. The kernel logic is C = A+B when optional `inputB` is available, or C = A+10 when optional `inputB` is not received. `outputC` is sent via portManager, and input messages are freed as the kernel logic is done.

# 2. Connect the new kernel with the YAML interface