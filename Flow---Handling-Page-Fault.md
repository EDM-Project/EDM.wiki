## Top view - resolving page fault in EDM

Sequence diagram to show the interactions between modules in the sequential order.

![image](https://user-images.githubusercontent.com/62066172/187531236-7ca4a5b0-208d-4fe5-be00-6c8d8b22e09d.png)

## Notes:
* The diagram is divided into user space and kernel space. The userfaultfd participant in the diagram refers to userfaultfd mechanism in the kernel. DM-Handler refers to the monitoring thread that calls to ioctls (of userfaultfd).

* The diagram doesn't contain the validations, connections, error handlings, etc., and is meant to explain the big picture of the flow of the interaction between modules in EDM.