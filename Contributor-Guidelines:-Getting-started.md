# Contributor Guidelines: Getting started 

This document describes guidelines and rules that have to be considered and should be followed for all our projects. These points help us to maintain all our projects and to ensure every application runs as expected on our servers.

In addition, it describes how we work together and how we would like you to structure and organize your work. Like this we can make sure to keep an overview of all running projects and track progress.


## Technical Guidelines

### Boilerplates:
Start your project from an existing boilerplate. We already prepared a couple of different bootstrapped projects, so that you don’t have to set up everything from scratch.

In addition, everything is already prepared the way we like it including for example readme.md, configuration, logging, deployment and much more.

https://github.com/orgs/noi-techpark/repositories?q=boilerplate&type=&language=&sort=


### Languages and Frameworks:
We try to not use too many different technologies, so that we are able to maintain the projects even in the future. That’s why we would ask you to pick one of our core languages and frameworks

- Backend: Java with Spring Boot or .Net Core C#
- Frontend: HTML/CSS/Javascript with Vue/Nuxt.js


### Readme:
The readme.md files should be a very well written document that first should contain a short description about the project, so that other developers quickly understand the scope of it. In addition, all necessary information to set up the document locally and on a server should be given.

If there are some special points regarding the project, they should be documented as well.

This helps us to be able to remember all necessary steps also in the future and to allow other people to check out the open source projects and make use of them.

The boilerplates already contain a predefined readme.md file, that follows our desired structure.


### Configuration:
All the configuration must happen through environment variables. This is important so we are able to create different environments like test and production.

Important!
Don’t commit passwords, keys and other secret information to the source code.

Example:
- Spring Boot: https://github.com/noi-techpark/davinci-innovation-scoreboard-api
- Nuxt.js: https://github.com/noi-techpark/davinci-innovation-scoreboard-web


### Database:
Use a PostgreSQL database. When we deploy an application, then we create a database on a hosted database server and provide the credentials to the application using environment variables.

To also keep track of the database schema, it is important that the application also includes migrations that are or can be executed on startup.

Important!
Don’t use an SQLite database.


### Storage:
Don’t write files to the local files system. On our infrastructure we deploy the application inside a Docker environment, and so files will not be persisted between deployments.

Use a service like S3 for storing files.


### Logging:
All logs should be written to the standard output (STDOUT) in JSON format (one line per log). This is the default behavior when using Docker containers. Most of the common containers are already configured to function like this. In addition, every log line must include a “@timestamp” field with the current log time. For local development it should be possible to use plain text for logging.

```json
{
  "@timestamp":"2021-07-18T16:56:43.938Z",
  "message":"No mapping for GET /robots.txt",
  "level":"WARN",
  "level_value":30000
}
```

Important!
Debug logs must be disabled on test and production environments.

Examples: https://github.com/noi-techpark/java-boilerplate/blob/master/src/main/resources/logback-spring.xml


### Authentication:
In order to allow users to sign in to different applications with always the same credentials, we created a centralized authentication server. This central authentication server helps us manage access in one single place.

In addition, the central authentication server supports the most known and used authentication techniques like OpenID and OAuth 2.0.

Please don’t implement the authentication layer by yourself, but rather integrate your application to our central solution.

Examples: https://github.com/noi-techpark/authentication-server-examples

Or you can also take a look at these projects:
- Spring Boot: https://github.com/noi-techpark/davinci-innovation-scoreboard-api
- Nuxt.js: https://github.com/noi-techpark/davinci-innovation-scoreboard-web
