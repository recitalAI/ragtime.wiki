## Overview

The API Key Settings page in RAGtime allows users to manage API keys and variables necessary for experiments. This interface is for setting up access to various language models (LLMs) and custom retrievers.

[[https://github.com/recitalAI/ragtime/blob/main/package/doc/img/Settings_overview.png|alt=SettingsOverview]]

## Accessing API Key Settings

- Navigate to the API Key Settings page through the "Profile settings" option in the sidebar menu.

## Features

### Viewing Existing API Keys

- Existing API keys are displayed at the top of the page.
- Each key shows its type (e.g., OPENAI_API_KEY) and a partially hidden key value.
- Options to EDIT or DELETE each key are available.

### Adding New API Keys

### Standard API Keys

1. Click on the "Select API Key Type" dropdown.
    
    [[https://github.com/recitalAI/ragtime/blob/main/package/doc/img/Standard_API_Keys.png|alt=StandardAPIKeys]]
    
2. Choose from predefined options:
    - OpenAI API Key
    - Mistral API Key
        
        [[https://github.com/recitalAI/ragtime/blob/main/package/doc/img/Standard_API_Keys_Example.png|alt=StandardAPIKeysExample]]
        
3. Enter the API key value in the "API Key Value" field.
4. Click "ADD API KEY".
    
    [[https://github.com/recitalAI/ragtime/blob/main/package/doc/img/Standard_API_Keys_Example_2.png|alt=StandardAPIKeysExample2]]
    

### Custom API Keys

1. Select "Custom API Key" from the dropdown.
    
    [[https://github.com/recitalAI/ragtime/blob/main/package/doc/img/Custom_API_Keys.png|alt=CustomAPIKeys]]
    
2. Enter the custom key name in the "Custom Key Name" field.
    
    [[https://github.com/recitalAI/ragtime/blob/main/package/doc/img/Custom_API_Keys_Example.png|alt=CustomAPIKeysExample]]
    
    - Note: The name should exactly match how it will be called by the system (e.g., GOOGLE_API_KEY for Google models).
3. Enter the API key value in the "API Key Value" field.
4. Click "ADD API KEY".
    
    [[https://github.com/recitalAI/ragtime/blob/main/package/doc/img/Custom_API_Keys_Example_2.png|alt=CustomAPIKeysExample2]]
    

### Managing API Keys

- Edit: Click the EDIT button next to a key to modify its value.
- Delete: Use the DELETE button to remove a key.

### Saving Changes

- After making any modifications, click the "SAVE CHANGES" button at the bottom of the page to persist your updates.
- You will receive a pop-up notification confirming that your new changes have been successfully saved.
    
    [[https://github.com/recitalAI/ragtime/blob/main/package/doc/img/Saving_Changes.png|alt=SavingChanges]]


## Security Considerations

- API keys are partially hidden for security reasons.
- Exercise caution when entering or editing API keys to prevent errors.

Remember to keep your API keys confidential and never share them publicly. The RAGtime application uses these keys locally and nothing is saved elsewhere so you can stay assured