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
* I compared the different possibilities for game development ([see document](https://github.com/KaatClinckemaillie/bachelorthesis/files/10313283/vergelijking.openframeworks.pdf))
* I experimented with OpenFrameworks and game development in c++.  
* I tested position tracking with 4 ultrasonic sensors
* Test communication Arduino and OF
* Technical analyses soccer table
* Test lightbulbs with relais module
* Game structure
* Controlling 2 windows with 1 app

### Structuur game:
1. Introduction
>  Video screen: after input (pick level), start intro video  
>  Game screen: make sure focus is on video screen, light up skip button after input pick level
2. Start
>  Video screen: lights out, black screen  
>  Game screen: intro video lightman + countdown + start game
3. Game
>  Video screen: after each level, different video  
>  Game screen: game with three levels (after each, light bulb lights up)
4. End
>  Video screen: show end video + scoreboard 
>  Game screen: message Congrats!

### Test with 4 ultrasonic sensors:
As long as the sensors are far enough from each other, they will continue to work well, even at longer distances.

### Lightbulbs with relais module:
We would like to use large lights when a new level is reached. These need to be connected to mains power, so we needed a relay module.  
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
<img height="300" alt="2 windows" src="https://user-images.githubusercontent.com/90979031/209793922-f9d2d0ce-b7fb-429f-9d44-9a9a41f7ad5d.png">

## Week 4
* experiment throw lens
* communication 4 sensors Arduino and OF
* play video in OF + communication between different windows
* tech stack soccer table


### Communication 4 sensors + OF
Vorige week was het gelukt om de waarde van 1 sensor (Arduino) door te sturen naar de OF applicatie. De 4 sensoren samen versturen was een moeilijkere struggle. uiteindelijk is het gelukt door een string door te geven die bestaat uit de 4 waarden van de 4 sensoren.

### Video OF 
* onderzoeken van de verschillende mogelijkheden om video's af te spelen in openFrameworks. 


### Tech Stack soccer table
* juiste afstand van beamer tot projectiescherm
* frame moet achteraf in de bak kunnen geplaatst worden
* de stokken moeten 'telescopisch' zijn en de filmrolletjes moeten over de volledige breedte kunnen rijken
* er moet ruimte zijn voor de electronica van de Arduino
* er moet een boordje gefreesd worden voor de plexiplaat
* deurtje, zodat je makkelijk aan de beamer/ elektronica kunt



## Week 5
* gaan shoppen voor de stokken voor de tafel => ikea gordijn stokken <3
* Research ledstrip: 5v adapter voor nodig
* Tafel goed uitgetekend, zodat het zaterdag makkelijker kan gemaakt worden


ledstrip uitproberen en aansluiten + implementeren in de code

Probleem: Nu werken al de componenten afzonderlijk, maar het zijn er te veel om op 1 arduino aan te sluiten

Oplossing:
Heel veel arduino componenten, en maar 1 arduino. Eerst wouden we dus twee arduino's gebruiken, maar na feedback bij Wouter, kregen we de tip om shift registers te proberen.
Na wat opzoekwerk, besloten we dat dit idd een veel makkelijkere manier zal zijn.
de shift register heeft 3 pinnen op de arduino nodig, en geeft je vervolgens 8 extra output pinnen.

De shiftregister geeft je enkel extra inputs, maar aangezien we 4 knoppen hebben en 4 sensoren hebben we 8 input pinnen, dus 1 shift register ging niet voldoende zijn

(schets hoe het eerst was)


## Week 6
Er bestaan ook shift registers die je extra input pinnen geven, maar daarna vond ik een betere manier. Een manier zodat je maar 1 arduino en 1 shift register nodig had. 
In plaats van de 4 knoppen op 4 aparte pinnen aan te sluiten, kun je de knoppen ook allemaal samen op 1 analoge pin aansluiten met behulp van weerstanden. 
Hierdoor hebben we voldoende pinnen om de lightbulbs, knoppen, ledlampjes, ledstrip en sensoren aan te sluiten.
Uiteindelijke schema:



Voor het solderen hebben we gebruik gemaakt van .... (de componenten)




## Week 7
* Al het soldeerwerk aansluiten in de tafel. ervoor gezorgd dat de componenten makkelijk vervangen kunnen worden indien nodig. Nu ziet het er nog wat chaotisch uit. in de toekomst zal ik de kabels wat meer ordenen, zodat het overzichtelijker is voor anderen.

* de beamer plaatsen
* het spel testen:

* fouten die nog opgelost moeten worden in de toekomst:
** zodra er een fout gebeurt in de communicatie tussen arduino en openframeworks, stopt de applicatie met zoeken naar nieuwe waarden voor de sensoren. Er moet dus nog een manier gezocht worden zodat de app vanzelf weer probeert verbinding te maken.
** de ballen botsen nu niet mooi tegen de rand van het frame, posities moeten nog klein beetje aangepast worden.
** er voor zorgen dat de bal minder flikkert, door het te laten transformeren van het ene naar het andere punt, in plaats van de positie telkens volledig te updaten




# End result
