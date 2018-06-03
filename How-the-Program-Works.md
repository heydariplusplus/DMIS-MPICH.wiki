Luby's algorithm consists of a while loop. 
 
![lubysalgorithm](https://user-images.githubusercontent.com/39858314/40889396-1def80f0-677b-11e8-8161-3cffa89753cb.png)

The while loop of Luby's algorithm is implemented with a while loop in Run method of MisAlgorithm class.

![runmethod](https://user-images.githubusercontent.com/39858314/40889630-9ecafb2e-677f-11e8-8939-1921ea3acec1.jpg)

The while loop calls six methods- Round1, Round2, ..., and Round6. In Round1 method, the node generates a random number and sends it to all of its neighbors.

![round1](https://user-images.githubusercontent.com/39858314/40889765-b3759da2-6781-11e8-97fb-fba2dbb7f774.jpg)

In Round2 method, the node receives the generated random numbers of neighbors and find the maximum of them.

![round2](https://user-images.githubusercontent.com/39858314/40889780-ccfc2048-6781-11e8-8de4-da63c84fe23c.jpg)

In Round3 method, if the random number of the node is greater than all of the neighbors' random numbers, the status of the node changes to Mis 

![round3](https://user-images.githubusercontent.com/39858314/40889812-1af92340-6782-11e8-9270-cdb22ff8d54a.jpg)

