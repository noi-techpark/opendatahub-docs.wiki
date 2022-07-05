# How to create a web-component that meets all the requirements for publication on the NOI web-component store

This how to guide will aid you in the process of creating a valid web-component that has all the requisites necessary to be uploaded on the Open Data Hub Store.

## Start from the web-component boilerplate
You'll have to start from the boilerplate made available by the noi-tech park on GitHub [here](https://github.com/noi-techpark/webcomp-boilerplate).
Before beginning check out how to contribute to the Noi GitHUb [here](https://github.com/noi-techpark/documentation/blob/main/contributors.md).
- Fork the repository.
- Checkout a topic branch from the development branch.

## Modify the following files:
You need to adjust the following files:
### Package.json:
- Adjust the general parts like name, description, …
- Adjust the scripts “npm run start”, “npm run build”, “npm run lint” and “npm run test”
### wcs-manifest.json:
- To register with the webcomponents hub a wcs-manifest.json file must be in your repository's root directory. A manifest file should look like this:
    <details>
    <summary>Example of a manifest file</summary>

    ```
    {
    "title": "Generic Map",
    "description": "Generic Map to access the Open Data Hub Mobility API v2 (with Ninja)",
    "descriptionAbstract": "Generic Map to access the Open Data Hub Mobility",
    "license": "GPL-3.0",
    "copyrightHolders": [
        {
        "name": "NOI",
        "email": "info@noi.bz.it",
        "organization": "NOI S.p.A",
        "organizationUrl": "https://noi.bz.it"
        }
    ],
    "authors": [
        {
        "name": "NOI",
        "email": "info@noi.bz.it",
        "organization": "NOI S.p.A",
        "organizationUrl": "https://noi.bz.it"
        }
    ],
    "image": "wcs-logo.png",
    "searchTags": ["map"],
    "dist": {
        "basePath": "dist",
        "files": [
        "map_widget.min.js"
        ]
    },
    "configuration": {
        "tagName": "map-widget",
        "options": [
        {
            "key": "domain",
            "type": "select",
            "label": "Domain",
            "options": {
            "values": ["mobility", "tourism"],
            "default": "mobility"
            }
        },
        {
            "key": "station-types",
            "type": "multiselect",
            "label": "Station Types",
            "options": {
            "values": ["CreativeIndustry","EChargingStation","EChargingPlug"],
            "default": []
            }
        }
        ]
    }
    }
    ```

    </details>
- Adjust the general parts like title, description, … etc
    > Remember to add your wcs-logo in image. This will be the thumbnail displayed in the store
- The configuration section of the manifest is needed for the configurator to know what options to include.
Here are some examples of what a configuration may include:

    <details>
    <summary>Example of the configuration section</summary>

    ```
    "configuration": {
        "tagName": "map-widget",
        "options": [
        {
            "key": "singleSelect",
            "type": "select",
            "label": "a single select",
            "options": {
            "values": ["optionA", "optionB"],
            "default": "optionA"
            }
        },
        {
            "key": "multiselectField",
            "type": "multiselect",
            "required": true,
            "options": {
            "label": "a multiselect field",
            "values": ["optionA","optionB","optionC"],
            "default": []
            }
        },
        {
            "key": "sample-A",
            "type": "text",
            "required": false,
            "options": {
            "default": "Test String"
            }
        },
        {
            "key": "sample-B",
            "type": "textarea",
            "required": false,
            "options": {
            "default": "A multi-\nLine Text"
            }
        },
        {
            "key": "sample-C",
            "type": "number",
            "required": false,
            "options": {
            "default": "342",
            "min": 0,
            "max": 600,
            "step": 1
            }
        },
        {
            "key": "sample-D",
            "type": "number",
            "required": false,
            "options": {
            "default": "34.2",
            "min": 0,
            "max": 60.04,
            "step": 0.01
            }
        },
        {
            "key": "booleanField",
            "type": "bool",
            "required": false,
            "options": {
            "label": "a boolean field",
            "default": false"
            }
        },
        {
            "key": "sample-F",
            "type": "object",
            "required": false,
            "options": {
            "default": {}
            }
        }
        ]
    }
    ```
    </details>

- Adjust the configuration part with all possible configuration options and test them with the online test tool [Validator](https://webcomponents.opendatahub.com/validator/)

## Test in a local docker instance of the webcomponent store:
If you want to test the webcomponent on a local instance of the [webcomponent store](https://webcomponents.opendatahub.com/) to make sure that it will run correctly also on the real store.
You can also access the webcomponent running in a simple separated docker container outside of the store.

If you have already developed your webcomponent and now want to test it on a local instance of the store, just copy `.env.example`, `docker-compose.yml`, `wcs-manifest.json` and `infrastructure/docker` into your root folder. Adjust your `package.json` and `wcs-manifest.json` files as described on the top of this readme. Then follow the instructions below. 

For accessing the webcomponent in a separated docker in the browser you will need a server (e.g. webpack dev-server) that is hosting a page which includes the webcomponent tag, as well as the script defining it. This page needs to be hosted on port 8080 as specified in your docker-compose file.

### Installation

Install [Docker](https://docs.docker.com/install/) (with Docker Compose) locally on your machine.
### Start the docker containers
- Create a .env file: <br>
  `cp .env.example .env`
- [Optional] Adjust port numbers in .env if they have conflicts with services already running on your machine
- Start the store with: <br>
  `docker-compose up -d`
- Wait until the containers are running. You can check the current state with: <br>
  `docker-compose logs --tail 500 -f`
- Access the store in your browser on: <br>
  `localhost:8999`
- Access webcomponent running in separated docker in your browser on: <br>
  `localhost:8998`

### Publish a new version of your webcomponent
- Increase version number WC_VERSION in your .env file
- Then run: `docker-compose up wcstore-cli`

### Stop the docker containers
- `docker-compose stop`

### Delete your webcomponents from the store
- `[sudo] rm -f workspace`
- `docker-compose rm -f -v postgres`

## Final requirements for submission
- One single js file
- Assets like css or images need to be lazy loaded or bundled into the single js file with https://webpack.js.org/
- A screenshot of the webcomponent that will be used as a thumbnail in the webcomponent store frontpage. The filename should be “wcs-logo.png” and it should be placed in the image tag of the wcs-manifest.json like “image”: “wcs-logo.png”

## Last Steps
- Make sure the tests are passing
- Create a pull request against the development branch (A more detailed description on how to contribute on the the Noi- techparck GitHub can be found [here](https://github.com/noi-techpark/documentation/blob/main/contributors.md))

- Finally, to publish check out this how to guide [here](https://github.com/noi-techpark/odh-docs/wiki/How-to-publish-your-web-component-on-the-Open-Data-Hub-Store)

### Support

For support, please contact [help@opendatahub.bz.it](mailto:help@opendatahub.bz.it).