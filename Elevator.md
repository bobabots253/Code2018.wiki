The purpose of the elevator is to lift the cube high enough and sweep it on to the Scale/Switch, but for the exchange zone we only need to use the sweeper. 

//We have 2 methods to lift the elevator up and down and 3 methods to sweep the cube off the elevator.
 
//We have set a value for Spark and Talon to set the speed and direction of the elevator/sweeper.

    public void lift(){
    	ElevatorSpark.set(.5);
    }
    public void lower(){
    	ElevatorSpark.set(-.5);
    
    }
    public void sweepForward(){
    	talon1.set(.5);
    }
    public void sweepBackward(){
    	talon1.set(-.5);
    }
    public void sweepStop(){
    	talon1.set(0);
    }
   
    public void eleStop(){
    	ElevatorSpark.set(0);
    	
    }
	
//The elevator is controlled by Spark and Sweeper is controlled by Talon.

    private final Spark ElevatorSpark = RobotMap.ElevatorSpark;
    private final SpeedController talon1 = RobotMap.elevatorTalon; 
	


