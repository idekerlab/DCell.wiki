## Overall Design
DCell is a web application using collection of single-function services and a "fat" client.

DCell has the following backend services:

* Search engine - Elasticsearch
  * Takes keywords and gene symbols as input and find genes based on those user inputs.
* Prediction server - GPU-based trainded predictor wrapped with REST API
* Gene Ontology Utility
* Web server - The application is designed as a Single Page web Application (SPA), and this server simply delivers 

### Web Server
It simply delivers JavaScript client code build locally.  Bundled client code should be copied to the following directory:

```/backend/webserver/static/```

## Build Backend Servers
All services except prediction server are packed in Docker containers.  All others can be run at once by running:

```docker-compose up```

## Building Frontend Service
