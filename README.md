# React/typscript Github Pages Deployment
This is a repo that documents how to publish a React with TypeScript application to Github Pages

## Setup
- Go to your repo Settings -> Actions -> General -> Workflow permissions, grant Read and write permissions to the GITHUB_TOKEN when running workflows in this repo.
- Go to Actions -> New workflow -> set up a workflow yourself, copy contents of main.yaml into the editor
- Commit changes

- Depending on your node version you might have to change that as well