Files on the Raspberry Pi:

[[_TOC_]]

## .gitlab-ci.yml

## raspi-backend

- src/
  * database.py
  * handleRequest.py
- Dockerfile

## raspi-robot

- src/
  * arduino_commands.py
  * handleRequest.py
  * robot_functions.py
- Dockerfile
- rc.local
- requirements.txt

## raspi-webserver

- src/
  * db/
    * database.db
  * scripts/
    * main.js
  * static/css/
    * style.css
  * templates/
    * index.html
  * session.py
  * webserver.html
  * webserver.py
- Dockerfile
- requirements.txt