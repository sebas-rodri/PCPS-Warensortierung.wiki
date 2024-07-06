![Raspberry_Pi_Flussdiagramm.png](uploads/b1c6cec9d0f0e144c67cde112e9bf15b/Raspberry_Pi_Flussdiagramm.png)

Files on the Raspberry Pi:

[[_TOC_]]

## .gitlab-ci.yml

## raspi-backend

- src/
  * [[database.py|Home/Raspberry-Pi/database.py]]
  * [[handleRequest.py|Home/Raspberry-Pi/handleRequest.py-(raspi_backend)]]
- Dockerfile  
  Creates a docker container handling ???.

## raspi-robot

- src/
  * arduino_commands.py  
    Define commands that can be received from the Arduino.
  * handleRequest.py
  * robot_functions.py  
    Movements of the robot.
- Dockerfile  
  Creates a docker container handling the control of the robot.
- rc.local
- requirements.txt  
  Required libraries to execute code in this docker.

## raspi-webserver

- src/
  * db/
    * database.db  
      Actual database.
  * scripts/
    * main.js  
      ???
  * static/css/
    * style.css  
      ???
  * templates/
    * index.html  
      ???
  * session.py  
    ???
  * webserver.html  
    ???
  * webserver.py ???
- Dockerfile  
  Creates a docker container handling the webserver and the frontend???.
- requirements.txt  
  Required libraries to execute code in this docker.