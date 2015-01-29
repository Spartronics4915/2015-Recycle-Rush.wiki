    //

Double currentPosition //current position, relative to initialization
Double changeInTime //change in time since last call

//first element of all of the lists is the value last time trackPosition was called.
//second element if all lists is the value in the current iteration of track position
List acceleration (0,0)  
List velocity (0,0)
List times (get.systemclock, get.systemclock)

//method for getting change in position and velocity
trackPosition(){


times1 = times2
times2 = get.systemclock
changeInTime = times2-times1

acceleration1 = acceleration2
acceleration2 = get acceleration

velocity1 = second element
velocity2 = (acceleration2-acceleration1)*changeInTime

curreentPosition = (velocity2-velocity1)*changeInTime

}