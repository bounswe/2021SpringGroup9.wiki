# Backend

## Requirements

* Docker _(available [here](https://docs.docker.com/get-docker/)_)
* docker-compose _(available [here](https://docs.docker.com/compose/install/)_)
* git _(available [here](https://git-scm.com/downloads)_)
* The provided .env file of the backend.

### Steps to Build and Run
* Run the following on the command line:

1. `git clone https://github.com/bounswe/2021SpringGroup9`
2. `cd postory/backend`
3. `Copy the provided .env file of the backend to the directory`
4. `docker-compose build`
5. `docker-compose up -d`

After running these commands, the backend will be available at: http://localhost:8000/. 

More information on how to run locally and deploy the app can be found in [backend/README.md](https://github.com/bounswe/2021SpringGroup9/blob/master/postory/backend/README.md).

# Frontend

## Requirements

* Docker _(available [here](https://docs.docker.com/get-docker/)_)
* docker-compose _(available [here](https://docs.docker.com/compose/install/)_)
* git _(available [here](https://git-scm.com/downloads)_)
* The provided .env file of the frontend.
* Change the `REACT_APP_BACKEND_API` variable on the .env file if needed.
## Steps to Build and Run
* Run the following on the command line:

1. Clone the repo if not cloned already\
`git clone https://github.com/bounswe/2021SpringGroup9`
2. `cd postory/frontend`
3. Copy the provided .env file of the frontend to the frontend directory (2021SpringGroup9/postory/frontend)
4. `docker-compose build`
5. `docker-compose up -d`

After running these commands, the frontend will be available at: http://localhost:3000/. 
You can also access the readme file at https://github.com/bounswe/2021SpringGroup9/tree/master/postory/frontend.
