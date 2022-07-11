# General introduction

We store our logs inside Elastic Search and get any information from there afterwards. The logs on each Docker server are only kept for a certain time until the `filebeat` comes by and takes them to the Elastic infrastructure.

Therefore, if external developers need to investigate older issues, they need old logs and must access the Kibana dashboard or API.

# Kibana Settings

- Go to https://logs.opendatahub.bz.it
- Login with Elasticsearch
- Default space
- "Manage" (right hand side of "Home")

Then, create a "role" that corresponds to your use case. See [odh-mobility-external-developers](https://logs.opendatahub.bz.it/app/management/security/roles/edit/odh-mobility-external-developers) as an example

- Indices = `filebeat-*`
- Privileges = `read` and `view_index_metadata`
- Activate `Grant read privileges to specific documents`; example filter could be like this: \
  ```
  {
    "term" : { 
      "container.labels.com_docker_compose_project" : "odh-mobility-dc-traffic-a22-elaborations" 
    }
  }
  ```
- Add custom Kibana privileges below:
  - Analytics - Discover: ALL
  - Analytics - Dashboard: ALL
  - Management - Dev Tools: READ
  - Management - Saved Objects Management: READ
  - ...all others are NONE


