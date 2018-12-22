# Writing your AUTO code
When writing your AUTO code, it needs to be enclosed in the following 
```java
String gameData;
gameData = DriverStation.getInstance().getGameSpecificMessage();
if(gameData.charAt(0) == 'L') {
			//Put left auto code here
     } else {
			//Put right auto code here
     }
```
