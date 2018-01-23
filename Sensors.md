Description

***
Sensors are used to calculate certain things such as, distance from a wall or post, if we have a cube and other things. Methods that are used are methods that return Boolean values, true or false. One example is a photoelectric sensor that tells the driver if we have a cube or not. Commands that rely on this is the readData command that return values to the smartDashboard that the driver reads. When making the subsystem, you must take the actuators and take it from the robotMap.

Actual Code

***
    private final DigitalInput photoelectricSensor = RobotMap.sensorsPhotoelectricSensor;
    private final Ultrasonic ultrasonicSensor = RobotMap.sensorsUltrasonicSensor;
    private final DigitalInput limitswitch1 = RobotMap.sensorsLimitSwitch1; 
    private final DigitalInput limitswitch2 = RobotMap.sensorsLimitSwitch2; 
    //METHODS

***

    public Sensors(){
    	ultrasonicSensor.setAutomaticMode(true);
    	// Actviates ultrasonicSensor 
    	}
    
    public boolean hasCube(){
    	return photoelectricSensor.get();
    	// Tells if there is cube
    }
    public double getDistance(){ 
    	return ultrasonicSensor.getRangeInches(); 
    	// Tells how far it is from object
    }
    public boolean getLimitSwitch1(){
    	return limitswitch1.get(); 
    	//Construction needs to tell us bruh
    }
    public boolean getLimitSwitch2(){
    	return limitswitch2.get(); 
    	//We don't know yet 
    }
}


`