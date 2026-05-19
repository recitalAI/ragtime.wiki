To get started with Ragtime and start its user interface, follow these steps:

# Prerequisites

- Docker installed on your machine
- Git

# Installation and Launching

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
```json
[
    {"question": "What is the capital of France?", "answer": "Paris"},
    {"question": "Is the Earth round or flat?", "answer": "Round"}
]
```

# Testing with Python
1. Make sure your API keys are stored in the environment variables - these env variables must be named `OPENAI_API_KEY`, `MISTRAL_API_KEY`...
1. Create a project
    1. Open `projects/create_project.py`
    1. Set the variable `PROJECT_NAME` with the name of your project
    1. Run the script
    1. A new folder named with your project name is created - go into it
1. Create a Question and Answers file (see above) and store it in `{your project folder}/expe/02. Answers`
1. Generate the Facts - to do so, edit the `main.py` in your project folder and add at thefollowing at end (and resolve the required imports):
```python
expe:Expe = Expe(FOLDER_ANSWERS / "your_qa_file.json")
fact_gen:FactGenerator = FactGenerator(llms=[LiteLLM(name='mistral/mistral-small-latest', prompter=FactPrompterJazz())])
fact_gen.generate(expe=expe)
for qa in expe: qa.answers = [] # remove the answers used to generate the facts
expe.save_to_json(path=FOLDER_VALIDATION_SETS)
```
1. You should now have a new file in `{your project folder}/expe/05. Validation sets`. It is a validation set that can be used to run evaluations.
1. Now evaluate an LLM :
```python
expe:Expe = Expe(FOLDER_VALIDATION_SETS / your_validation_set.json)

# First have the LLM you want to test (mistral-small here) generate the answers
ans_gen:AnsGenerator = AnsGenerator(llms=[LiteLLM(name='mistral/mistral-small-latest', prompter=AnsPrompterBase())])
ans_gen.generate(expe=expe)
expe.save_to_json(FOLDER_ANSWERS) # save the answers so that you can restart an evaluation without having to redo the whole process

# Then run the evaluation - we also use mistral-small here to perform it
eval_gen:EvalGenerator = EvalGenerator(llms=[LiteLLM(name='mistral/mistral-small-latest', prompter=EvalPrompterFRV2())])
eval_gen.generate(expe=expe)
expe.save_to_json(FOLDER_EVALS)
```


# Known issues
## API keys saving
Once the image is started, connect to the platform and click "Profile settings" on the left. If the message "Error fetching API keys. Please try again." shows, then restart the image, i.e. `docker compose down` then `docker compose up` and open the application in a new tab in your browser.