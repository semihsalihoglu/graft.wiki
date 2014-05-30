Under construction.


### Context Replication
The context of Computation.compute() or MasterCompute.compute() functions are replicated at the user's machine by generating a Mockito-based JUnit test case. Specifically, Mockito is used to mock the GiraphConfiguration, the GraphState and the input arguments on which the compute() functions were run. Together, these objects form the context of the compute() function and allows the user to perform debugging with the same context the compute() was run on the cluster. 

Furthermore, we also use Mockito's mock object (technically, a WorkerClientRequestProcessor mock object) to capture the actions of the compute() function on the underlying graph (e.g. send a message to other nodes). Thus, our test case also includes codes to verify the outputs of the compute() function. However, since we do not know the desirable outputs, the validation code is generated using the actual output of the compute() function and commented out. The user could uncomment these codes and provide their own desirable results for testing.

To perform code generation, Graft leverage Apache Velocity which uses template-based code generation model. We believe such template-based model improves both readability and extensibility.

Required library to execute our test cases:
- The user's code.
- Giraph + Hadoop
- JUnit 4
- Mockito

Limitations: Since our code generation is executed at the server with minimal user input, we lack capability to fully understand the user's machine configuration and current testing environment which leads to a few limitations. First, the user needs to manually add the required libraries into their build path. Second, the user needs to provide a package for the generated test case and put it into the corresponding directory in their code base. 