# How to use ChopShopLib Commands 
* See ChopShopLib’s [Github repo](https://github.com/chopshop-166/chopshoplib) and [javadoc](https://jitpack.io/com/github/chopshop-166/chopshoplib/2019.0.0-alpha6/javadoc/index.html) for more info.

***

## Adding ChopShopLib to the repo
Add this to the build.gradle file:

    repositories {
        maven { url 'https://jitpack.io' }
    }

    dependencies {
        compile group: 'com.chopshop166', name: 'chopshoplib', version: '2019.0.0-alpha6'
    }

***

## Commands that run other Commands

Link to [`javadoc`](https://jitpack.io/com/github/chopshop-166/chopshoplib/2019.0.0-alpha6/javadoc/com/chopshop166/chopshoplib/commands/CommandUtils.html).

| Command constructor | What does it do? |
|--------------|-------------|
| repeat(int numeberOfTimesToRun, Command commandToRepeat) | Repeats given command given times. |
| repeatWhile(BooleanSupplier condition, Command commandToRepeat) | Repeats given command while given Boolean condition is true. | 
| timeoutCommand(double timeoutInSeconds, Command command) | Runs given command for given time, then cancels it. |

## Other Commands
| Command constructor | What does it do? |
|--------------|-------------|
| waitUntil(BooleanSupplier condition) | This command waits until the given condition is true. Useful in command groups. |

## What’s a BooleanConsumer?

*See here for more info: https://www.oreilly.com/learning/java-8-functional-interfaces*

Example where robot drives until ultrasonic.getRangeInches() < 12:

    //in Robot.java
    Ultrasonic ultrasonic = new Ultrasonic();
    BooleanConsumer inRange = () -> ultrasonic.getRangeInches() < 12;

    public void AutonomusInit() {
        Command autonomusCommand = new repeatWhile(inRange, new DriveStraight());