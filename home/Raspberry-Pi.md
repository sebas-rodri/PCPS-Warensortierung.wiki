![Raspberry_Pi_Flussdiagramm.png](uploads/b1c6cec9d0f0e144c67cde112e9bf15b/Raspberry_Pi_Flussdiagramm.png)

Files on the Raspberry Pi:

[[_TOC_]]

## **.gitlab-ci.yml**

Builds and executes the dockers raspi-backend, raspi-robot and

## raspi-backend

- src/
  * **[[database.py|Home/Raspberry-Pi/database.py]]**  
    Manages SQLite database operations.
  * **[[handleRequest.py|Home/Raspberry-Pi/handleRequest.py-(raspi_backend)]]**  
    Receives and forwards messages received from the Arduino.
- **Dockerfile**  
  Creates a docker container handling ???.

## raspi-robot

- src/
  * **arduino_commands.py**  
    Define commands that can be received from the Arduino.
  * **[[handleRequest.py|Home/Raspberry-Pi/handleRequest.py-(raspi_robot)]]**  
    Receives messages from raspi-backend docker and forwards commands to the robot.
  * **robot_functions.py**  
    Movements of the robot.
- **Dockerfile**  
  Creates a docker container handling the control of the robot.
- **rc.local** kann weg oder?
- **requirements.txt**  
  Required libraries to execute code in this docker.

## raspi-webserver

- src/
  * db/
    * **database.db**  
      Actual database.
  * scripts/
    * **main.js**  
      ??? ist leer
  * static/css/
    * **style.css**  
      ???
  * templates/
    * **index.html**  
      ???
  * **session.py**  
    ???
  * **webserver.html**  
    Design of the frontend.
  * **webserver.py**  
    Receives messages from raspi-backend docker and prints them on the website accordingly.
- **Dockerfile**  
  Creates a docker container handling the webserver and the frontend???.
- **requirements.txt**  
  Required libraries to execute code in this docker.