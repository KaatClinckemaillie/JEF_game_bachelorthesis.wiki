# Weekly progress

## Week 1
### Tech analyse
* projection mapping
* position tracking of the sticks
* game development
* control light intensity (Arduino)

### Inspiration
https://www.instructables.com/Interactive-Pong-Table/

Object tracking on projections:
* https://projection-mapping.org/connecting/
* https://www.teamlab.art/w/littlepeople_table/

Control lights with Arduino:
* https://create.arduino.cc/projecthub/yqmt8708/how-to-control-led-brightness-539d5b

Possibilities for object tracking
* Machine learning + webcam
* Sensors? But how can we get the position?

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
* De sensoren werken snel genoeg
* Bij mijn eerste versie zaten de stokken te dicht bij elkaar, waardoor de metingen verstoord werden op verdere afstanden (de linker stok mat bijvoorbeeld ook het poppetje van de rechterstok, als die dichter stond)
* Bij een afstand van 11 cm, werd er niets verstoord en werkten de sensoren goed
  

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
* 3 (or 5) different levels


## Week 3
Deze week experimenteerde ik vooral met OpenFrameworks en game-development in c++. 
Structuur game:
1. Introductie
>  Video screen: after input, start intro video  
>  Game screen: make sure focus is on video screen, light up skip button
2. Start
>  Video screen: lights out, black screen  
>  Game screen: let users pick leven, light up level buttons
3. Game
>  Video screen: after each level, different video  
>  Game screen: game with three levels (after each, light bulb lights up)
4. End
>  Video screen: show end video  
>  Game screen: message Congrats!

links: ...  
Test met 4 sensoren:

## Week 4
Test met 4 sensoren op echte voetbaltafel:
experiment throw lens


## Week 5
## Week 6
## Week 7

# End result
