# Weekly progress

## Week 1
### Tech analyse
* projection
* position tracking of the sticks
* game development
* control lightbulbs (Arduino)
* ledstrip
* buttons

### Inspiration
https://www.instructables.com/Interactive-Pong-Table/

Object tracking on projections:
* https://projection-mapping.org/connecting/
* https://www.teamlab.art/w/littlepeople_table/

Control lights with Arduino:
* https://create.arduino.cc/projecthub/yqmt8708/how-to-control-led-brightness-539d5b

Possibilities for object tracking
* Machine learning + webcam
* Sensors?

## Week 2

### Projection
* Beamer above the table? -> a lot of cast shadow ---
* Beamer under the table? -> no cast shadows +++ (but need to find the right fabric to project on) 
* We also thought about using screens, but that becomes more difficult since the soccer table will have a fixed size.

<img height="250" alt="sketch projection" src="https://user-images.githubusercontent.com/90979031/202303064-22cd9a91-8a19-486d-afec-fc535b798c87.jpg"> <br/>

Good fabrics for "REAR PROJECTION":
* Scrim
* Fiber
https://www.gastage.com/fabrics/projection-fabrics


### Position tracking

#### Possibilities
* AI + camera 
* Ultrasonic sensors
* IR
* LIDAR
* [(download the document with the various considerations here)](https://github.com/KaatClinckemaillie/bachelorthesis/files/10308253/tech-analyse.pdf)


#### Ultrasonic Sensors

Tech | Pro | Con
-- | -- | --
Ultrasonic Sensor HY-SRF05 (from school) ![Picture 1](https://user-images.githubusercontent.com/90979031/203039143-dc034db6-c81f-4d1c-aaee-bff8ff71b3dd.jpg)| Range: 2cm - 3m, cheap | Fragile, wide
MB1003, HRLV-MaxSonar-EZ0 ![MB1003-HRLV-EZ-Ultrasonic-Range-Finder](https://user-images.githubusercontent.com/90979031/203038715-213fe525-65fb-4b12-974b-06499190cd41.png) | Small, light weight module, virtually no sensor dead zone | Range not good!! (300mm - 5000mm)
HRLV-ShortRange-EZ4T ![Picture 3](https://user-images.githubusercontent.com/90979031/203037685-e0b0db3d-36d6-43a4-b618-f41898a827b5.png)| the narrowest beam width sensor which is also the least sensitive to side objects | more expensive

**Experiments with Ultrasonic Sensor HY-SRF05:**   
<img height="250" alt="sketch ultrasonic sensor" src="https://user-images.githubusercontent.com/90979031/202303077-5abb4b7d-4484-4f2a-97e9-2c13a5bd2a07.jpg">
<img alt="single sensor" src="https://user-images.githubusercontent.com/90979031/202233629-e9ef3e27-51a8-46df-94e2-3bfd12f0dd7b.jpeg" height="250">
<img alt="multiple sensors" height="250" alt="image" src="https://user-images.githubusercontent.com/90979031/202303744-70fb1590-3a26-4c60-af65-8decb9279c08.jpg">  
  



**Prototype cardboard with Ultrasonic Sensor HY-SRF05**  
* Sensors are fast enough
* In my first version, the sticks were too close to each other, which distorted the measurements at further distances (for example, the left stick also measured the puppet of the right stick)
* At a distance of 11 cm, nothing was disturbed and the sensors worked well
* (this test was with only 2 sensors)
  

<img height="250" alt="cardboard prototype step 1" src="https://user-images.githubusercontent.com/90979031/203043969-0ef49628-0429-493d-89d5-5e025a56509f.png">
<img height="250" alt="cardboard prototype step 2" src="https://user-images.githubusercontent.com/90979031/203044098-f7996f8a-f52e-4299-8029-ced35bd0dec3.png">
<img height="250" alt="cardboard prototype step 3" src="https://user-images.githubusercontent.com/90979031/203044175-225c2ebf-12c6-4385-bbf1-9be46448edf8.png">
<img height="250" alt="cardboard prototype step 4" src="https://user-images.githubusercontent.com/90979031/203046171-de9fd687-9c1e-463d-9881-bb2f73259108.png">
<img height="250" alt="cardboard prototype step 5" src="https://user-images.githubusercontent.com/90979031/203046473-4e3076e4-e76c-4afa-aaba-1abda160511b.png">




### Wireframes Game
JS best option? Extra library?
* Basic game
* 3 different levels
* first time needs to have some information / instruction
* restart / stop button, skip button (video)
* 3 different play modes (hard medium easy)


## Week 3
> * I compared the different possibilities for game development ([see document](https://github.com/KaatClinckemaillie/bachelorthesis/files/10313283/vergelijking.openframeworks.pdf))
> * I experimented with OpenFrameworks and game development in c++.  
> * I tested position tracking with 4 ultrasonic sensors
> * Test communication Arduino and OF
> * Technical analyses soccer table
> * Test lightbulbs with relais module
> * Game structure
> * Controlling 2 windows with 1 app

### Structuur game:
1. Introduction
*  Video screen: after input (pick level), start intro video  
*  Game screen: make sure focus is on video screen, light up skip button after input pick level
2. Start
* Video screen: lights out, black screen  
*  Game screen: intro video lightman + countdown + start game
3. Game
*  Video screen: after each level, different video  
*  Game screen: game with three levels (after each, light bulb lights up)
4. End
*  Video screen: show end video + scoreboard 
*  Game screen: message Congrats!

### Test with 4 ultrasonic sensors:
As long as the sensors are far enough from each other, they will continue to work well, even at longer distances.

### Lightbulbs with relais module:
We would like to use large lights when a new level is reached. These need to be connected to mains power, so we needed a relay module.  
<img height="300" alt="relais module" src="https://user-images.githubusercontent.com/90979031/209930468-c1d68a6f-203d-4c19-b76d-58a688127453.png">

https://user-images.githubusercontent.com/90979031/209791635-bf1575f8-16e8-4923-9502-240c3f595512.MOV


### Research soccer table:
We bought a soccer table second hand, to investigate the possibilities of converting a table like this. A strong table is far too expensive and difficult to disassemble, and a cheap smaller table is easy to disassemble, but not strong enough. It would cost us more work and money to rebuild a table, instead of making a new one. So we decided to build a complete table ourselves. The small table helped a lot to know what we all need to take into account.
* All the sticks need to be like the 'keeper stick', it needs to have a range that goes over the whole playground
* We need to make / find telescopic sticks
* Because we will use telescopic sticks, we need two different types of holes, (a larger hole for the largest diameter of the stick, a smaller hole for the smallest diameter of the stick)
 

<img height="250" alt="soccer table frame" src="https://user-images.githubusercontent.com/90979031/209791978-eeee98b1-25f1-43e5-a0a5-417bee0f1d4b.jpg">

<img height="250" alt="Detail sticks" src="https://user-images.githubusercontent.com/90979031/209791916-e449ca15-637c-499c-a0c9-9f77580d16bb.jpg">

<img height="250" alt="Detail stick" src="https://user-images.githubusercontent.com/90979031/209792078-8acdee97-d6d2-4ee7-aebe-ca3abbdc1a01.png">


### add two windows to app
In openframeworks there are different ways to make multiple windows. I chose to create 2 windows within 1 app.
<img height="300" alt="2 windows" src="https://user-images.githubusercontent.com/90979031/209793922-f9d2d0ce-b7fb-429f-9d44-9a9a41f7ad5d.png">

## Week 4
> * experiment throw lens
> * communication 4 sensors Arduino and OF
> * play video in OF + communication between different windows
> * tech stack soccer table


### Communication 4 sensors + OF
Last week I managed to send the value of 1 sensor (Arduino) to the OF application. Sending the 4 sensors together was a harder struggle. I finally succeeded by passing a string consisting of the 4 values of the 4 sensors to the OF app.

### Video's in OF
I added some 'test' video's to the game. Via the link below, you can see a demo of the game with the prototype.  
https://user-images.githubusercontent.com/90979031/209927956-61bdd3ba-8a22-4ebf-9cdb-3063970ac2ac.mov

### Tech Stack soccer table
* Distance from beamer to projection screen (80cm)
* Frame must be able to be placed in the table afterwards
* the sticks must be 'telescopic' and the film rolls must be able to reach the full width
* There must be room for the electronics of the Arduino
* A border must be milled for the plexi plate.
* a door, so that you can easily reach the projector/electronics



## Week 5
> * Bought sticks for the table
> * Research + try out ledstrip
> * Problem: too few pins on Arduino
> * Make a good drawing of the table
> * Building the table
 

### Table sticks
We wanted telescopic sticks. In the Ikea we found curtain poles, these have a good sliding system, are black and at the back you can attach a 'stop'. for the handles, we bought bike handles in Decathlon.

<img height="300" alt="curtain poles" src="https://user-images.githubusercontent.com/90979031/209929817-62424df8-aaaf-4857-8227-f2c9e355b388.png">
<img height="300" alt="image" src="https://user-images.githubusercontent.com/90979031/209930165-16fa73f1-db13-48a1-a0f7-6b73854b47dc.png">



### Ledstrip
I added a 5V adapter to the ledstrip and used the FastLED library.  
<img height="300" alt="ledstrip" src="https://user-images.githubusercontent.com/90979031/209928697-ca0aef62-b953-4cc4-b002-9beb7f1aed47.png">  


### Problem: too few digital pins on Arduino
All the components work separately, but there are too many to connect on 1 arduino. I needed 20 digital pins, but the Arduino micro pro has only 12 digital pins.     
 * Relais modules: 3 digital pins (output)
 * Leds in buttons: 4 digital pins (output)
 * buttons (zipper): 4 digital pins (input)
 * Ultrasonic sensors: 8 digital pins (4 output & 4 input)
 * Ledstrip: 1 digital pin (output)


First I was planning to use a second Arduino. This was not a good idea, as something can quickly go wrong as soon as 1 arduino is not connected properly. I got a tip from Wouter to use a shift register.   

The 74HC595 shift register needs 3 digital pins and gives you 8 extra output pins. It's also better to place a capacitor between de latchPin and 5V.
<img width="385" alt="image" src="https://user-images.githubusercontent.com/90979031/209932511-027945e7-f086-4892-bb19-0b7212d39679.png">

I connected the 4 outputs of the ultrasonic sensors and the 4 leds to the 74HC595 shift register, but I still had too few pins. After some research I found that there are also shift registers that give you extra input pins, which would be handy for the buttons and the input pins of the sensors. 
<img height="600" alt="first circuit" src="https://user-images.githubusercontent.com/90979031/209940778-05591727-97ac-463d-a337-5f95a83eac9b.jpg">




### Sketching + building the table

<img height="600" alt="table real size" src="https://user-images.githubusercontent.com/90979031/209935040-b0c80eca-87e8-48fd-b8a9-df04551b6f8c.jpg">
<img height="600" alt="sketch table" src="https://user-images.githubusercontent.com/90979031/209935325-c3ecaca5-5c33-402e-a516-47c29568c841.png">

<img height="500" alt="sketch table atelier" src="https://user-images.githubusercontent.com/90979031/209935695-6b568543-c9e5-4aa8-b294-700270ddf134.jpg">

<img height="500" alt="building table" src="https://user-images.githubusercontent.com/90979031/209935688-ae163f47-97d3-4988-af53-e4e58af7efb6.jpg">


## Week 6
> * connect all components to 1 Arduino
> * soldering the components


### All components to 1 Arduino
I found another solution to combine all the components on 1 Arduino. Instead of using two shift registers, I use one shift register for extra output pins and a put all the buttons on 1 analog pin. See the image below for the final 'circuit'.  
<img height="600" alt="final circuit" src="https://user-images.githubusercontent.com/90979031/209940892-136154a7-1a31-44b0-84e5-8e9066deca42.jpeg">



### Soldering
<img height="600" alt="soldering" src="https://user-images.githubusercontent.com/90979031/209938114-1b6bc07c-7559-489e-ad49-659fceccd49d.jpg">

## Week 7
> * Connecting all the soldered components into the table
> * Placed beamer
> * Tested the game
> * Goals
> * Having the stomach flu
> * Placed plexi plate (so children can not touch the sensors or the projection screen)


### Added components to the table
Now everything is connected so that broken components can be easily replaced. It is still a bit chaotic though, so in the future this should definitely be more organized.


### Tested the game: some bugs
 * As soon as an error occurs in the communication between Arduino and openFrameworks, the application stops searching for new values for the sensors. So a way needs to be found so that the app automatically tries to reconnect.
 * The balls are not bouncing nicely against the edge of the frame, positions need a little tweaking.
 * The sensors are still a bit too close to each other, causing the balls to glitch.
 * Adding easing transition to the balls


### Goals
#### Near:
 * Fix bugs
 * Add hard reset button for JEF
 * Organize all the electronics

#### Future:
 * More difference between different levels
 * Make the sticks more solid





# End result
<img height="400" alt="image" src="https://user-images.githubusercontent.com/90979031/209941781-dce15b6a-17ac-4de0-b5e7-b33e726192b4.png">
<img height="400" alt="image" src="https://user-images.githubusercontent.com/90979031/209941804-23919545-4dca-4628-907a-efd68122050b.png">
<img height="400" alt="image" src="https://user-images.githubusercontent.com/90979031/209941841-31ae7c19-3303-44ce-a465-62799d3e1ebb.png">
<img height="400"" alt="image" src="https://user-images.githubusercontent.com/90979031/209941870-7c86cb2b-0efd-406d-8523-50728ed03a95.png">

