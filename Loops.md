Looping in Java is another essential tool in programming the robot. It allows you to run code as many times as you like. Loops take in a boolean to determine how they run and are designated by curly brackets {} Here is a compilation of most of the loops in Java.

>if (boolean), else

    if buttonIsPressed{
        turnLightON;
    } else {
        turnLightOFF;
    }
This is a basic example of an if else statement. The if else statement takes a boolean as its determiner and if it is true does the first group of code. If it is not true, it will run the second group of code. This code says IF the button is pressed, turn the light on, ELSE turn the light off.

>if (boolean), else if (boolean), else 


    if button1IsPressed{
        turnLightOnRED;
    } else if button2IsPressed{
        turnLightOnBLUE;
    } else {
        turnLightOFF;
    }

This is like an if else statement, but with multiple Ifs. Only one of the Ifs can be running at once. In the code, the highest If takes priority, so if button 1 and button 2 were pressed, the light would turn red. You can have as many if else's chained as you want.

Tip: again only one can be running and at some point, it's better to separate them. -Yours Truly™


>while (boolean)


    while 2 = 2{
         function(stuff);
    }

This statement checks if a boolean is true. If it is, the loop will repeat forever.

>do while (boolean)
    
    double x = 2
    
    do while x = 2{
        turnLightBlue;
        x = 3
    }

This is an alternate while loop. It will perform the loop once before checking if the statement is true or not. In this example the code will run once and only once, but you don't have to have it only run once.

>for (for statement)

    for (int i = 0; i < 10; i++) {

        System.println("Hello!");
    }

This is an example for loop. Inside of the "for statement" are 3 different components. A variable to increment ( int i = 0; ), a boolean doing with the incrementing variable ( i < 10; ), and the actual increment ( i++ ). This repeats the chunk of code a number of times the boolean would be true, so in this case it would be 10.


Here's a test to see if you can figure out what this code does!

     double x = 3
     bool lightsOn = false

     if buttonXIsPressed{
          lightsOn = True
     } else { lightsOn = false
     }
     if lightsOn == True {
          LightsLoop()
     }
     Lightsloop(){
          do while x = 3{
             turnLightBlue;
             x = 4
          } 
          do while x = 4{
             turnLightRed;
             x = 3
          }
     }