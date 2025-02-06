# Home page

## Overview

The RAGtime home page serves as the main dashboard for managing experiments and validation sets. It provides an overview of your current validation sets and experiment results, along with quick access to key functions.

# Layout

The page is divided into two main sections:

1. Validation sets
2. All experiment results

A sidebar on the left provides navigation to other parts of the application.

[[https://github.com/recitalAI/ragtime/blob/main/package/doc/img/Home_view.png|alt=HomeView]]


## Features

### Validation Sets Table

This table displays all available validation sets with the following information:

- Name: The identifier for the validation set
- Date: Creation date of the set
- Questions: Number of questions in the set
- Réponses (Responses): Number of responses
- Facts: Number of facts in the set
- Chunks: Number of chunks

A filter field above the table allows you to search for specific validation sets by name.

[[https://github.com/recitalAI/ragtime/blob/main/package/doc/img/Validation_set.png|alt=ValidationSet]]

Note:

- To modify a validation set:
    1. Click on the validation set's name.
    2. This will display all the questions along with their associated information.
    3. You can then edit the questions and other details as needed
- To delete a validation set:
    1. Check the box next to the validation set you want to delete.
    2. A delete icon (trash bin) will appear.
    3. Click on the delete icon to remove the validation set.

Remember, deleting a validation set is permanent and cannot be undone, so please be certain before proceeding with deletion.

### All Experiment Results Table

This table shows the results of all experiments you've run, including:

- Name: Identifier for the experiment
- Date: When the experiment was conducted
- Models: The AI model(s) used in the experiment
- Questions: Number of questions processed
- Facts: Number of facts involved
- Chunks: Number of chunks processed
- Chunk Eval: Indicates whether chunk evaluation was performed (Yes/No)
- Retriever: The retrieval method used

A filter field is also available to search for specific experiments by name.

[[https://github.com/recitalAI/ragtime/blob/main/package/doc/img/Experiments.png|alt=Experiments]]


Note :

- To see the experiment’s results, click on the experiment name.
- To delete an experiment:
    1. Check the box next to the experiment you want to delete.
    2. A delete icon (trash bin) will appear.
    3. Click on the delete icon to remove the validation set.

## Key Actions

### Start Experiment

Click the "START EXPERIMENT" button in the top-right corner or in the sidebar to initiate a new experiment.

### Create Validation Set

Use the "CREATE VALIDATION SET" button to generate a new validation set for your experiments.

[[https://github.com/recitalAI/ragtime/blob/main/package/doc/img/Sidebar.png|alt=Sidebar]]


## Navigation

The sidebar menu provides quick access to:

- Dashboard (current page)
- Start experiment
- Create validation set
- Profile settings
- Logout

## Profile Settings

Access the Profile settings to set up your API key and configure environment variables necessary for your experiments.

## Additional Information

- The application's GitHub page can be accessed via the link at the bottom of the sidebar.

# Creating and modifying a validation set
