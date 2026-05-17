To get started with Ragtime and start its user interface, follow these steps:

**Prerequisites**

- Docker installed on your machine
- Git

**Installation and Launching**

1. Clone the repository:
    
    ```bash
    git clone https://github.com/recitalAI/ragtime.git
    ```
    
2. Navigate to the project directory:
    
    ```bash
    cd ragtime
    
    ```
    
3. Build the Docker container:
    
    ```bash
    docker compose build
    
    ```
    
4. Launch the container (this will automatically start the servers):
    
    ```bash
    docker compose up
    
    ```
    
    Note: If you encounter an error about logs on the first run, simply relaunch the container and it should work.
    

After successfully launching the container, your terminal should display something similar to this:

```bash
ragtime   | [2024-10-08 12:24:26 +0000] [7] [INFO] Starting gunicorn 23.0.0
ragtime   | [2024-10-08 12:24:26 +0000] [7] [INFO] Listening at: http://0.0.0.0:5000 (7)
ragtime   | [2024-10-08 12:24:26 +0000] [7] [INFO] Using worker: sync
ragtime   | [2024-10-08 12:24:26 +0000] [8] [INFO] Booting worker with pid: 8
ragtime   | [2024-10-08 12:24:26 +0000] [9] [INFO] Booting worker with pid: 9
ragtime   | [2024-10-08 12:24:26 +0000] [10] [INFO] Booting worker with pid: 10
ragtime   | [2024-10-08 12:24:26 +0000] [11] [INFO] Booting worker with pid: 11
frontend  | 
frontend  | > ragtime-project@0.1.0 serve
frontend  | > vue-cli-service serve
frontend  | 
frontend  |  INFO  Starting development server...
 DONE  Compiled successfully in 35473ms12:25:20 PM
frontend  | 

...

frontend  |   App running at:
frontend  |   - Local:   http://localhost:8080/ 
frontend  |   - Network: unavailable
frontend  | 
frontend  |   Note that the development build is not optimized.
frontend  |   To create a production build, run npm run build.
frontend  | 
```

Ensure both "ragtime" and "frontend" are running without any issues.

After launching the container, open your browser and go to http://localhost:8080/

You do not need to enter any credential to login, so just click "CONNEXION".

To stop the container, run `docker compose down`.

You can start with a simple Question / Answer file to start, having the following JSON format :
```
[
    {"question": "What is the capital of France?", "answer": "Paris"},
    {"question": "Is the Earth round or flat?", "answer": "Round"}
]
```


## Knwown issues
### API keys saving
Once the image is started, connect to the platform and click "Profile settings" on the left. If the message "Error fetching API keys. Please try again." shows, then restart the image, i.e. `docker compose down` then `docker compose up` and open the application in a new tab in your browser.