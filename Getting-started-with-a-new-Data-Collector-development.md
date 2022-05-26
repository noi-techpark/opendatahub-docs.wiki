## Step 1: Install Docker and Docker Compose
The recommended way to test and develop data collectors for the Open Data Hub writer API is to use Docker. 

You need to install two packages:
- [Docker](https://www.docker.com/) 
- [Docker Compose](https://docs.docker.com/compose/).

## Step 2: Install the Open Data Hub Writer API
- Go to https://github.com/noi-techpark/bdp-core
- `git clone` that repository to your local machine
- Follow the instructions in [bdp-core/README.md/Getting started with Docker](https://github.com/noi-techpark/bdp-core#getting-started-with-docker)

## Step 3: Install the Helloworld data collector
- Go to https://github.com/noi-techpark/bdp-commons
- `git clone` that repository to your local machine
- `cd data-collectors/helloworld`
- Try it out, if you like: 
  - `cp .env.example .env`
  - `docker-compose up`
- Eventually connect to the DB to see what came in, or have a look at the logs

## Step 4: Clone the Helloworld data collector to get started with your own development
1) Read and follow our [Getting Started] guidelines
2) Copy/paste the [helloworld](data-collectors/helloworld/) example in a new folder under `data-collectors`, choose the name of your data collector for that folder
3) Find `TODO` comments and follow their instructions
4) See and alter code inside `SyncScheduler.java`
5) Start the writer API locally and test everything:
   - [Writer API with Docker](https://github.com/noi-techpark/bdp-core#getting-started-with-docker)
   - Start your data collector
   - Check log outputs of the writer and the data collector to find issues
   - Connect to the DB, and see what is their after some tests
6) Create a pull request as described in the guidelines above

[Getting Started]:
    https://github.com/noi-techpark/odh-docs/wiki/Contributor-Guidelines:-Getting-started

## Support

For support, please contact [help@opendatahub.bz.it](mailto:help@opendatahub.bz.it).