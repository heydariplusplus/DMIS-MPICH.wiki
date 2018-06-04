Luby's algorithm consists of a while loop. 
 
![lubysalgorithm](https://user-images.githubusercontent.com/39858314/40889396-1def80f0-677b-11e8-8161-3cffa89753cb.png)

The while loop of Luby's algorithm is implemented with a while loop in Run method of MisAlgorithm class.

![runmethod](https://user-images.githubusercontent.com/39858314/40889995-b2a87630-6784-11e8-8852-e73f753f4a3d.jpg)

The while loop calls six methods- Round1, Round2, ..., and Round6. In Round1 method, the node generates a random number and sends it to all of its neighbors.

![round1](https://user-images.githubusercontent.com/39858314/40902041-cd7b94f2-67e7-11e8-8bdc-056415b345cb.jpg)

In Round2 method, the node receives the generated random numbers of neighbors and find the maximum of them.

![round2](https://user-images.githubusercontent.com/39858314/40902042-cdb7495c-67e7-11e8-9575-e70b2eece82a.jpg)

In Round3 method, if the random number of the node is greater than all of the neighbors' random numbers, the status of the node changes to Mis. After that, the node sends its status to all of its neighbors to inform them if its status is changed or not.

![round3](https://user-images.githubusercontent.com/39858314/40902043-cdf28a30-67e7-11e8-98b7-2b65f51019ea.jpg)

In Round4 method, each node receives the sent messages that contains the status of its neighbors. 
If there is at least one neighbor with status Mis, then the status of the node will be ComMis.

![round4](https://user-images.githubusercontent.com/39858314/40902044-ce30b756-67e7-11e8-9222-f640978ee87b.jpg)

In Round5 method, if the status of a node is ComMis, then it sends its Id to its neighbors. The reasen of this task is explained 
in the explanation of the next method.

![round5](https://user-images.githubusercontent.com/39858314/40902047-ce6e3b3a-67e7-11e8-94c9-8b7a9da7a77b.jpg)

In Round6 method, if the status of the node is Unknown, it updates the list (vecNeiId) that contains the neighbors Ids. 
In the update task, the node deletes the Ids of all ComMis neighbors from vecNeiId.
It should be noted that the nodes with status Mis or ComMis are deactivate at the end of each iteration. 
The update task is necessary because if it is not done, in the next iteration, the node waits for receiving messages from the deactivate neighbors. 

![round6](https://user-images.githubusercontent.com/39858314/40902048-cf0fa5c4-67e7-11e8-8928-cce72f4f9059.jpg)

Nodes with status Unknown continue to run the while loop until their statuses are changed.