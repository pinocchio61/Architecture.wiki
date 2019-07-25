Since security is a big concern in our system design, we conducted a threat model analysis when the initial design is consolidated. We have adopted the [STRIDE model](https://en.wikipedia.org/wiki/STRIDE_(security)) by following the steps below:

0. Identify the security objectives

* Ensure the data integrity, especially for the organizers' credential, voting results and voted transcriptions
* No identity spoofing in the system
* The system should be available

1. Sketch and refine the Data Flow Diagram in our system;
2. Identify the highly vulnerable components(marked red);
![](https://github.com/pinocchio61/Architecture/blob/master/images/ThreatModel.png)