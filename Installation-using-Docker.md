This page has step by step installation tutorial to get started with Docker based installation.

## Install database
Download [PostgreSQL](https://www.postgresql.org/) and install it on any machine you want. Look over with search engine how to make it available on local network devices if you are installing it on different machine than what is running Docker images.

## Install Docker
If you don't already have, go to [https://docs.docker.com/get-docker/](https://docs.docker.com/get-docker/) and follow their instructions.

## Clone this repository code
Use any version control tool to clone this repository code. I recommend using any git based tool so that you can checkout latest code and by recommend, I mean don't download it as "offline" zip file.

## Configure and run
1. Rename `docker-compose.yml_tpl` into `docker-compose.yml` and fill in your environment variables which pretty much are database configuration.
2. Run `docker-compose up` in root of this project and let magic happen.
3. Open `http://localhost:4300/` and you should see Open Intelligence front page. Hopefully.