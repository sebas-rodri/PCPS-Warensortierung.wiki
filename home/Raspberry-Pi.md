![Raspberry_Pi_Flussdiagramm](uploads/aec1474cbae43e55e64bb3ab35bb391d/Raspberry_Pi_Flussdiagramm.png)

Files on the Raspberry Pi:

[[_TOC_]]

## **.gitlab-ci.yml**

Builds and executes the dockers raspi-backend and raspi-webserver.

## raspi-backend

- src/
  * **[[database.py|Home/Raspberry-Pi/database.py]]**  
    Manages SQLite database operations.
  * **[[handleRequest.py|Home/Raspberry-Pi/handleRequest.py-(raspi_backend)]]**  
    Receives and forwards messages received from the Arduino.
- **Dockerfile**  
  Creates a docker container handling all requests to the Raspberry Pi.

## raspi-robot

- src/
  * **arduino_commands.py**  
    Define commands that can be received from the Arduino.
  * **[[handleRequest.py|Home/Raspberry-Pi/handleRequest.py-(raspi_robot)]]**  
    Receives messages from raspi-backend docker and forwards commands to the robot.
  * **robot_functions.py**  
    Movements of the robot.

## raspi-webserver

- src/
  * db/
    * **database.db**  
      Actual database.
  * templates/
    * **index.html**  
      Frontend (includes CSS and Java Script).
  * **[[session.py|home/Raspberry-Pi/session.py]]**  
    Object that saves the data of the current session.
  * **webserver.py**  
    Receives and sends messages from and to the raspi-backend docker and prints them on the website accordingly.
- **Dockerfile**  
  Creates a docker container handling the webserver and the frontend???.
- **requirements.txt**  
  Required libraries to execute code in this docker.