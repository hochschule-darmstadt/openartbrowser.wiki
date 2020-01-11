# System architecture

Original author: Jannik Schormann<br>

## Contents
- [System architecture](#system-architecture)
  - [Contents](#contents)
- [Introduction](#introduction)
- [Architecture Overview](#architecture-overview)
- [Backend](#backend)
  - [Data source](#data-source)
  - [Elasticsearch](#elasticsearch)
  - [ETL scripts](#etl-scripts)
    - [Overview of the ETL process](#overview-of-the-etl-process)
    - [run_etl.sh](#runetlsh)
    - [update_elasticsearch_production_from_staging.sh](#updateelasticsearchproductionfromstagingsh)
    - [Data extraction](#data-extraction)
    - [Data transformation: Ranking for Elasticsearch and merging intermediate JSON files](#data-transformation-ranking-for-elasticsearch-and-merging-intermediate-json-files)
      - [YouTube video addition](#youtube-video-addition)
      - [Split languages](#split-languages)
    - [Upload to an Elasticsearch index](#upload-to-an-elasticsearch-index)
  - [Docker Elasticsearch](#docker-elasticsearch)
    - [Dockerfile](#dockerfile)
    - [Running the Elasticsearch container](#running-the-elasticsearch-container)
- [Frontend](#frontend)
  - [Webserver](#webserver)
  - [Angular](#angular)
  - [Routing](#routing)
  - [Typescript interfaces](#typescript-interfaces)
  - [Data service](#data-service)
  - [Components](#components)
- [Development guidelines](#development-guidelines)
  - [Workflow and commit strategy](#workflow-and-commit-strategy)
- [Installation and deployment](#installation-and-deployment)
  - [Deployment](#deployment)


# Introduction
The purpose of this document is to give an overview over the architecture of the OpenArtBrowser project. The OpenArtBrowser goal is to offer the user an easy way to search and discover art related content in a web application. The requirements can be found [ToDo: here](requirementsDocumentLink). On the following pages, the core components of the architecture are going to be explained.

# Architecture Overview

[[files/software-architecture/architecture-overview.png]]

The architecture consists of an Elasticsearch data store in the backend and an angular frontend, using typescript. 

# Backend
## Data source
Relational data is extracted from wikidata, wikipedia and youtube, resulting in .csv and .json documents for artworks, artists, classes, movements, genres, materials, motifs and locations. All of these entities contain atleast a wikidata id and image the optional fields are label, description etc. In addition to that, some entities have additional fields. Fields can also link to other entities, example: an artwork has an list of creators, containing the wikidata ids of the artists who painted it.
These entities are ranked and merged into art_ontology_**languagecode**.json files in order to store them in Elasticsearch indices. One index is created for each language supported [Supported languages](https://github.com/hochschule-darmstadt/openartbrowser/blob/master/scripts/languageconfig.csv).

## Elasticsearch
Elasticsearch is a querying engine for document-based data, which can be accessed via REST API and supports near real-time full text search. The data entries in Elasticsearch are called documents. Documents contain a JSON object and can be indexed by Elasticsearch. Documents have to be part of an index, which is a collection of documents. Because documents are not forced to have a specific set of attributes, queries across different categories of documents can be written (e.g. a query that searches for a string and can contain results of type artist, artwork, genre or any other documents).

The Elasticsearch instance for the OpenArtBrowser project, is hosted under http://openartbrowser.org/. It contains an index for each language which can be accessed by their languagecode defined in the [languageconfig.csv](https://github.com/hochschule-darmstadt/openartbrowser/blob/master/scripts/languageconfig.csv). In order to store the source data from wikidata in this index, the data is preprocessed to JSON format using python and node.js scripts.

## ETL scripts

### Overview of the ETL process
This BPMN-diagram describes the current dataflow in the ETL process from data extraction to data transformation to uploading the generated data to the Elasticsearch server.

[[files/diagrams/openartbrowser_dataflow_14122019.png]]
[open current ETL data flow](https://raw.githubusercontent.com/wiki/hochschule-darmstadt/openartbrowser/files/diagrams/openartbrowser_dataflow_14122019.png)

### run_etl.sh

The [run_etl.sh](https://github.com/hochschule-darmstadt/openartbrowser/blob/master/scripts/run_etl.sh) script is executed by a cronjob on the staging server it is executed every tuesday at 0:00. It sends automatic reports to our slack channel if an error occured in any script. If you want to run the etl process this is the script you have to execute. In the following chapters details of the ETL process are described. These are only of interest if you want to execute specific parts of the ETL process.

### update_elasticsearch_production_from_staging.sh

The production server openartbrowser.org doesn't run the script automatic like the staging server. To update the production server another script is used which is called update_elasticsearch_production_from_staging.sh. It gets the latest crawled data from the staging server with wget:
> wget -4 http://cai-artbrowserstaging.fbi.h-da.de/crawler_output.tar.gz

Then it executes just the elasticsearch_helper script to create the indices.

### Data extraction

When everything is installed and configured correctly you should be able to execute the data extraction for the openartbrowser:

```bash
cd /openartbrowser/scripts
python3 data_extraction/art_ontology_crawler.py
```

Be sure to execute this script from the directory where the user-config.py is in. Otherwise the script will not execute correctly.
This function generates all intermediate files which are used for the next steps (as *.json and *.csv). An overview which files this function generates can be found in the diagram [ETL process overview](#overview-of-the-etl-process).

This step consumes much time at the moment. The last time this data extraction took around 130 hours.

### Data transformation: Ranking for Elasticsearch and merging intermediate JSON files
The ranking algorithm which is used to sort the search results on the website's search box is written in JavaScript and can be executed with node.js.

This step is important before loading the art data into the Elasticsearch server. Without this step the search results may differ from the openartbrowser.org site.
First you have to execute the artworks_rank.js script because all other *_rank.js scripts depend on the intermediate file artworks_rank.json which is produced by this script. You can see the execution order on the [ETL process overview](#overview-of-the-etl-process).

When all JSONs were generated merge them with the script_flatten_rank.js script.
The resulting file art_ontology_**languagecode**.json can now be used to import the JSON-objects as documents into an Elasticsearch index. In order to do this go to the next section.

#### YouTube video addition
Videos which shall be displayed for artworks, artists or movements are manually collected by us and stored in youtube_videos.csv. If you want to add videos, just append them to the file with the attributes YoutubeId, Q-Id & video title. Videos must be in English and should not be too long.

The embed links can be added to art_ontology.json with script_add_youtube_videos.py. You can trigger an optional check against the YouTube API to detect broken links. Provide an API access key in google_dev_key.txt inside the data_manipulation folder. Broken IDs will be logged to a file.

#### Split languages
For the multilanguage feature the art_ontology.json contains all given language attributes (e. g. label_en, label_de etc.) which have to be splitted. The split_languages.py script uses the art_ontology.json which is splitted into different art_ontology_**languagecode**.json files. These files are uploaded to the Elasticsearch server.

### Upload to an Elasticsearch index
To upload the crawled and processed data you have to use the elasticsearch_helper.py script. On the server you can call:

```bash
python3 elasticsearch_helper.py
```

This will create an index for each language in the [languageconfig.csv](https://github.com/hochschule-darmstadt/openartbrowser/blob/master/scripts/languageconfig.csv).

1. Create all **languagecode**_new indices
2. Swap all **languagecode** to **languagecode**_old (backup index) and **languagecode**_new to **languagecode**
3. Check if the art_ontology_**languagecode**.json file object count equals the documentcount in index **languagecode**

If you want to apply the backup check the elasticsearch_helper.py main function there is described how you can achieve this.

Everything else is documented well in the script itself.

Uploading the generated art_ontology_**languagecode**.json to the Elasticsearch server is currently the last step in the ETL process.

## Docker Elasticsearch
The Dockerfile `scripts/Dockerfile` provided by the repository can be used to run a local Elasticsearch instance inside a docker container. The whole building and running process can be done by running the `scripts/docker_elastic.sh`
script. 

### Dockerfile
The dockerfile defines a multi-staging build process that more or less reproduces the ETL process.
Therefore the first stage runs the `art_ontology_crawler.py` script in development mode.
```dockerfile
FROM python:3 as Wikicrawler

WORKDIR /app

RUN pip install pywikibot

COPY ["./data_extraction/", "/app"]
# run art_ontology_crawler in development mode
RUN ["python", "/app/art_ontology_crawler.py", "-d"]
RUN ls -lah /app/
# move all files needed by the next stage into output_data
RUN mkdir /app/output_data && mv *.json /app/output_data && mv *.csv /app/output_data
``` 
The option **-d** can be used to set the development mode and the limit of artworks that are crawled. If no value is passed the default value of 5 will be used. Example: `RUN ["python", "/app/art_ontology_crawler.py", "-d", "20"]` would set the crawler limit to 20. 
In the end the csv- and json-files, which are generated by the crawler, are moved to the *output_data* directory. From there they will be copied from the next stage.

The second stage copies all csv- and json-files from the previous stage into its working directory and runs all the
javascript scripts in `scripts/data_manipulation` via node.
```dockerfile
FROM node:latest as data_manipulator

WORKDIR /app
# get files from previous stage
COPY --from=Wikicrawler /app/output_data /app/

COPY ["./data_manipulation/", "/app"]

RUN npm install

RUN node script_artworks.js && \
    node script_artworks_rank.js && \
    node script_genres_rank.js && \
    node script_artist_rank.js && \
    node script_locations_rank.js && \
    node script_materials_rank.js && \
    node script_movements_rank.js && \
    node script_motifs_rank.js && \
    node script_flatten_rank.js

```
Eventually this stage generates the `master_flat_rank.json` that will be used by the next stage.

The final third stage builds the actual Elasticsearch docker container that can be run afterwards.
The image itself is build upon the official Elasticsearch docker image, which itself is build upon CentOS.
In the first step the needed python requirements are installed, the Elasticsearch configuration `elastsearch.yml` is copied from the repository into the container and the directories that are required by this configuration. 
Afterwards the `master_flat_rank.json` is copied from previous stage into the root home-directory `/root` and renamed to `master_flat.json`. In the end all the scripts from `scripts/upload_to_Elasticsearch` are copied from the repository into the containers working directory. These scripts will be used to load the data from `master_flat.json` into the 
Elasticsearch service. 

```dockerfile
FROM docker.elastic.co/Elasticsearch/Elasticsearch:7.4.2

WORKDIR /app

RUN yum update && \
    yum install -y https://centos7.iuscommunity.org/ius-release.rpm && \
    yum install -y python36u python36u-pip

RUN pip3 install Elasticsearch ijson requests

RUN mkdir /var/log/Elasticsearch && \
    mkdir /var/lib/Elasticsearch && \
    chown Elasticsearch:Elasticsearch /var/log/Elasticsearch && \
    chown Elasticsearch:Elasticsearch /var/lib/Elasticsearch

# copy Elasticsearch config from repo into docker container
COPY --chown=Elasticsearch:Elasticsearch Elasticsearch.yml /usr/share/Elasticsearch/config/

# master_flat_rank.json is moved to /root becasuse elasticsearch_helper.py expects the json file in the
# home directory
COPY --from=data_manipulator /app/master_flat_rank.json /root/master_flat.json

COPY ["./upload_to_Elasticsearch/", "/app"]
```

### Running the Elasticsearch container
To run the Elasticsearch container simply run: 
```bash 
docker run -p 9200:9200 -p 9300:9300 -e "discovery.type=single-node" --name "elastic-dev" elastic-dev
```
This runs the Elasticsearch server as a single-node instance, exposes the API ports 9200 and 9300 to the host machine, and names the container *elastic-dev*. As soon as the Elasticsearch server successfully started you can run the `elasticsearch_helper.py` script inside the docker container to load the data into Elasticsearch: 
```bash 
docker exec elastic-dev python3 /app/elasticsearch_helper.py /master_flat.json
```

Like mentioned previously all these steps are also done by the `docker_elastic.sh` script and therefore there is no need to do this manually all the time.

After newly building the container, there is a possibility that an old instance is still running. This instance will killed by the script as well. Alternatively this can be done by running `docker rm -f elastic-dev`.  

# Frontend

## Webserver
The openartbrowser is being served by an [nginx webserver](https://www.nginx.com/).
To serve the page via https an certificate is being obtained from [lets encrypt](https://letsencrypt.org) using the [certbot software](https://certbot.eff.org/).
To automate this a cronjob is configured for the root user:

`0 0 * * 0 certbot renew`

We serve the different languages of the application from subdirectories under the document root (eg. /de/, /en/, /fr/). If the webserver does not find the language the user tires to acces (eg. /jp/) a redirect to the english version is being done:

```
location ~ ^/([a-z][a-z])/ {
    try_files $uri $uri/ /$1/index.html @redirect;
}

location @redirect {
    return 301 " /en";
}

location / {
    # First attempt to serve request as file, then
    # as directory, then fall back to displaying a 404.
    try_files $uri $uri/ /index.html;
}
```

The initial redirect from the base path (/) to a language specific version is being done via a script block in the index.html file in the document root.

```
try{
    var language = navigator.language || navigator.userLanguage;
    if(!language) language = 'en';
    language = language.toLowerCase().split('-')[0];

    var protocol = window.location.protocol;
    if(!protocol) protocol = 'https:';

    var redirectURL = protocol + '//' + window.location.hostname + "/" + language;
    if(window.location.pathname) redirectURL += window.location.pathname;

    window.location.href = redirectURL;
}catch(ex){
    window.location.href.replace('https://' + window.location.hostname + "/en/");
}
```

The webserver accepts calls to an /api/ endpoint and maps them via [reverse proxying](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/) to our [elasticserach backend](#Elasticsearch).

```
location ~ /api/([a-z][a-z])/_search{
    proxy_pass http://localhost:9200/$1/_search$is_args$args;
}
```

## Angular
Angular is a client-side framework for developing web applications and is based on typescript. We use Angular to create the content of our pages dynamically and share functionality between our pages. 

The web page will be deployed under http://openartbrowser.org/. During development, the Angular server has to be started on localhost.

To start Angular on localhost:
* download and install [Node.js](https://nodejs.org/en/). 
* open a terminal and install Angular CLI globally: **npm install -g @angular/cli**
* navigate to project files, then type: **ng serve**
* open a webbrowser and open URL **localhost:4200**. 

## Routing



| Route                 | Content                                                                                                                |
|-----------------------|------------------------------------------------------------------------------------------------------------------------|
| /                     | start page of the app, containing search field and links to artworks or other entities                                 |
| /about                | Contains legal information about the page                                                                              |
| /artwork/:artworkId   | Detail page of an artwork, containing information about the artwork and list of related artworks                       |
| /artist/:artistId     | Detail page of an artist, containing artist information and a list of the artists artworks.                            |
| /genre/:genreId       | Detail page of a genre, containing genre information and list of related artworks.                                     |
| /location/:locationId | Detail page of a location, containing location information and list of artworks in this location.                      |
| /material/:materialId | Detail page of a material, containing material information and a list of the related artworks.                         |
| /movement/:movementId | Detail page of a movement, containing movement information, list of the related artists, list of the related artworks. |
| /motif/:motifId       | Detail page of a motif, containing motif information and list of artworks depicting this.                              |
| /search/\<TBD>         | Result page for complex queries                                                                                        |


## Typescript interfaces
All types extend the entity type: 

```
export interface Entity {
 id: string;
 label?: string;
 description?: string;
 image?: string;
 type: string;
}
```

Example artist:

```
export interface Artist extends Entity {
 gender?: 'male' | 'female';
 date_of_birth?: number;
 date_of_death?: number;
 place_of_birth?: string;
 place_of_death?: string;
 citizenship?: string;
 movements: Partial<Movement>[];
 influenced_by: Partial<Artist>[];
 type: 'artist';
}
```
 
## Data service
* can be used to fetch data from the database
* can be injected into every component where it is required
* offers the following methods:
  * ```findById(id:string, enrich:boolean = true) : Entity```. A general method to get an entity from our database. second parameter defines, whether referenced entities in the target entity should be loaded as well.
  * for each entity type a method to find related artworks to that type. E.g. ```findArtworksByArtists(artistIds: string[ ]) : Artwork [ ]```
  * ```findEntitiesByLabelText(text: string) : Entity [ ]```. A method which takes the user search input and generates a list of search suggestions. 
  * ```findTopEntitiesByType(type: ‘artist’ | ‘artwork’ | ‘location’ | ‘object’ | ‘material’ | ‘genre’ | ‘movement’)```. A method which returns the 20 entities of the selected type with the highest score. Will be used to fetch suggestions in the home component.
  * ```findArtworksByCategories(categories: string [[ ]])  e.g., [[‘movement’, ‘Q234’], [‘material’, Q98788]]```  → AND connected search, i.e., Elasticsearch MUST query. 

Remark about working with Elasticsearch: Because Elasticsearch is document-oriented, when retrieving an entity from the server, we have to send multiple requests in order to also retrieve information (other than id) about entities the target entity is related to. If no additional information should be retrieved, set enrich parameter of findById to false.

## Components

* **AboutComponent**: 
  * contains legal information about the artbrowser project

* **AppComponent**:
  * root component
  * subcomponents: Header, Footer
  * contains router outlet which injects one of the following components based on selected URL (AboutComponent, ArtworkComponent, ArtistComponent, GenreComponent, MaterialComponent, MovementComponent, LocationComponent, MotifComponent )

* **FooterComponent**:
  * defines the footer appearance

* **HeaderComponent**:
  * defines the header appearance
  * subcomponents: SearchComponent

* **HomeComponent**: 
  * start page of the application
  * offers search functionality
  * displays a list of the categories(artist, location, material, movement, genre, motif)
  * uses data service method ‘findTopEntitiesByType’ to fetch suggestions for categories
  * subcomponents: SearchComponent

* **SearchComponent**:
  * contains search field with list entity suggestions if search field is active 
  * if user input changes, the suggestions are updated 
  * when a suggestion is clicked, we redirect to the detail page of clicked entity 
  * suggestions can be added as filters to the search 
  * when the submit button is clicked, we redirect to a page containing the search results 
  * takes an input parameter ‘mode’, being either ‘header’ or ‘home’. This allows us to apply different styling rules for both modes.
  * max 10 suggestions are shown at any time
  * suggestions are a mix of all of our categories (Artwork, Artist, …)
  * results are grouped by category (artwork results, then artist results,...)
  * results to display are chosen based on rank of the result, position of the search term inside the result, length of the result, mix of different categories
  * search term is highlighted within search results

* **SliderComponent**:
  * displays a variable number of artworks
  * takes a heading and an array of entities as input parameters
  * contains a sliderItem for each entity
  * should be able to be filled with other entities than artworks aswell, if the need arises

* **SliderItemComponent**:
  * an item of the slider component
  * shows the image of the related entity
  * on click leads to the corresponding detail page
  * on hover should display meta data about the entity

* A **specific component** for each of the following entities:
  * **ArtworkComponent**, **ArtistComponent**, **GenreComponent**, **MaterialComponent**, **MovementComponent**, **LocationComponent**, **MotifComponent**
  * use data service to fetch entity and related artwork data from Elasticsearch
  * display entity meta data, such as name, description, image,etc
  * subcomponents: SliderComponent.

Example component tree, for the artist page:
* AppComponent
  * HeaderComponent
    * SearchComponent
  * ArtistComponent
    * SliderComponent
      * SliderItemComponent
      * SliderItemComponent
      * SliderItemComponent
      * ...
  * FooterComponent



# Development guidelines
## Workflow and commit strategy
The GitHub repository of the project is available under https://github.com/hochschule-darmstadt/openartbrowser. To contribute to the project, a new feature branch should be created from the master branch. Changes should only be commited to this feature branch. When a feature is finished, a merge request to the master can be created via gitlab. A merge request also gives a summary over all proposed changes to the master branch and allows to start discussions about specific pieces of code. Once the assignee accepts the merge request, the branch will be merged in master. Code should be commited often and in small chunks.

# Installation and deployment

## Deployment
Execute in Git Bash in project folder:
```
cd app
npm install
ng serve -o
```
