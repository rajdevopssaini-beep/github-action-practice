GitHub Actions Practice

Concepts

1. Workflows

A workflow is an automated process that runs one or more jobs in a GitHub repository. Workflows are defined using YAML files and can be triggered by events such as:


Pushes to a repository
Pull requests
Scheduled events
Manual execution


To create a GitHub Actions workflow, you need a directory named:

text.github/workflows/

Inside this directory, create a YAML file (for example, main.yml) to define your workflow.


Example Workflow

Create a file:

text.github/workflows/main.yml

Add the following content:

yamlname: GitHub Actions Practice

on:
  push:
    branches:
      - main

jobs:
  hello-world:
    runs-on: ubuntu-latest
    steps:
      - name: Print Message
        run: echo "Hello, GitHub Actions!"


Workflow Components

ComponentDescriptionnameName of the workflowonDefines the event that triggers the workflowjobsA collection of tasks to executeruns-onSpecifies the runner environmentstepsIndividual tasks executed within a jobrunExecutes shell commands


Directory Structure

textrepository/
├── .github/
│   └── workflows/
│       └── main.yml
└── README.md


Benefits of Workflows


Automate testing and deployment
Enforce code quality checks
Reduce manual work
Improve development efficiency
