# System architecture

Original author: Jannik Schormann<br>

## Contents
1. [Introduction](#1-introduction)
2. [Architecture Overview](#2-architecture-overview)
3. [Backend](#3-backend)<br>
3.1. [Data source](#31-data-source)<br>
3.2. [ElasticSearch](#32-elasticsearch)<br>
3.3. [ETL scripts](#33-etl-scripts)<br>
4. [Frontend](#4-frontend)<br>
4.1. [Angular](#41-angular)<br>
4.2. [Routing](#42-routing)<br>
4.3. [Typescript interfaces](#43-typescript-interfaces)<br>
4.4. [Data service](#44-data-service)<br>
4.5. [Components](#45-components)
5. [Development guidelines](#5-development-guidelines)<br>
5.1. [Workflow and commit strategy](#51-workflow-and-commit-strategy)
6. [Installation and deployment](#6installation-and-deployment)<br>
6.1. [Deployment](#61-deployment)
7. [Features](#7-Features)<br>
7.1. [Wikipedia Abstracts](#71-wikipedia-abstracts)


# 1. Introduction
The purpose of this document is to give an overview over the architecture of the ArtBrowser project. Artbrowsers goal is to offer the user an easy way to search and discover art related content in a web application. The requirements can be found [here](requirementsDocumentLink). On the following pages, the core components of the architecture are going to be explained.

# 2. Architecture Overview

[[files/software-architecture/architecture-overview.png]]

The architecture consists of an elasticsearch data store in the backend and an angular frontend, using typescript. 

# 3. Backend
## 3.1. Data source
Relational data was extracted from wikidata, resulting in .csv and .json documents for artworks, artists, classes, movements, genres, materials, motifs and locations. All of these entities contain atleast a wikidata id and the optional fields label, description and image. In addition to that, some entities posses additional fields. Fields can also link to other entities, example: an artwork has an list of creators, containing the wikidata ids of the artists who painted it.
These entities are ranked and merged into master files in order to store them in ElasticSearch indices (one for each language supported) 

## 3.2. ElasticSearch
Elasticsearch is a querying engine for document-based data, which can be accessed via REST API and supports near real-time full text search. The data entries in ElasticSearch are called documents. Documents contain a JSON object and can be indexed by ElasticSearch. Documents have to be part of an index, which is a collection of documents. Because documents are not forced to have a specific set of attributes, queries across different categories of documents can be written (e.g. a query that searches for a string and can contain results of type artist, artwork, genre or any other documents).

The elasticsearch instance for the artbrowser project, is hosted under http://openartbrowser.org/. It contains a single index (for now), called "api". In order to store the source data from wikidata in this index, the data is preprocessed to JSON format using python and node.js scripts.

## 3.3 ETL scripts

### 3.3.1 Overview of the ETL process
This BPMN diagram describes the current dataflow in the ETL process from data extraction to data transformation to uploading the generated data to the Elasticsearch server.

[[files/diagrams/openartbrowserETLDataFlowBPMN.png]]
[open current ETL data flow](https://raw.githubusercontent.com/wiki/hochschule-darmstadt/openartbrowser/files/diagrams/openartbrowserETLDataFlowBPMN.png)

### 3.3.2 Data extraction

When everything is installed and configured correctly you should be able to execute the data extraction for the openartbrowser:

```python
from ArtOntologyCrawler import extract_art_ontology

extract_art_ontology()
```
Or from CLI
```bash
python3 -c "from ArtOntologyCrawler import extract_art_ontology; extract_art_ontology()"
```

This function generates all intermediate files which are used for the next steps (as *.json and *.csv). An overview which files this function generates can be found in the diagram [ETL process overview](#331-overview-of-the-etl-process).

This step consumes much time at the moment. The last time this data extraction took 48 hours.

### 3.3.3 Data transformation: Ranking for ElasticSearch and merging intermediate JSON files
The ranking algorithm which is used to sort the search results on the website's search box is written in JavaScript and can be executed with node.js.

This step is important before loading the art data into your ElasticSearch server. Without this step the search results may differ from the openartbrowser.org site.
It's important that you first execute the artworks.js script to generate the artworks.json file.
Then you have to execute the artworks_rank.js script because all other *_rank.js scripts depend on the intermediate file artworks_rank.json which is produced by this script. You can see the execution on the [ETL process overview](#331-overview-of-the-etl-process).

When all JSONs were generated merge them with the script_flatten_rank.js script.
The resulting file master_flat_rank.json can now be used to import the JSON-objects as documents into a ElasticSearch index. In order to do this go to the next section.

### 3.3.4 Upload to an Elasticsearch index
To upload the crawler and processed data you have to use the elasticsearch_helper.py script. On the server you can call:
```python
from elasticsearch_helper import create_or_update_index

create_or_update_index()
```
Or from CLI
```bash
python3 -c "from elasticsearch_helper import create_or_update_index; create_or_update_index()"
```

This function takes 4 parameters which are already configured with default values for the server, so you don't need to provide them on the server.

|Parameter|Description|
|---|---|
|index_name|Name of the index you want to create or update. If the index already exists and is update a snapshot is created|
|repository_name|Name of the repository that stores the snapshot|
|backup_directory|Backup directory. This has to be configured in the elasticsearch.yml file (for more information see comments in the code)|
|file|Location of the generated master_flat_rank.json file. It should be somewhere in your home directory. CAUTION: The home directory path is appended in front of the path you provide to the file parameter. Example: file='/openartbrowser/scripts/crawler_output/master_flat_rank.json' is later transformed to '/home/user/openartbrowser/scripts/crawler_output/master_flat_rank.json'|

The elasticsearch_helper.py script provides two utility functions:
You can list all created snapshots with:
```python
from elasticsearch_helper import list_all_snapshots_from_repository

list_all_snapshots_from_repository()
```
Or from CLI
```bash
python3 -c "from elasticsearch_helper import list_all_snapshots_from_repository; list_all_snapshots_from_repository()"
```
This function has two optional parameters which are already configured for use on the server
|Parameter|Description|
|---|---|
|elastic_search_url|URL of the elasticsearch server you want to get the snapshots from|
|repository_name|Name of the repository you want to get the snapshots from|

If you have an error after creating or updating your index you can rollback to a snapshot with the apply_snapshot_from_repository-function:

```python
from elasticsearch_helper import apply_snapshot_from_repository

list_all_snapshots_from_repository(snapshot_name='api_snapshot_20191106-195750')
```
Or from CLI
```bash
python3 -c "from elasticsearch_helper import apply_snapshot_from_repository; apply_snapshot_from_repository(snapshot_name='api_snapshot_20191106-195750')"
```

|Parameter|Description|
|---|---|
|snapshot_name|Has to be set to a snapshot that exists in the repository|
|index_name|Name of the index you want the snapshot to be applied on. It has to be the index which the snapshot is created from|
|repository_name|Name of the repository where the snapshot is saved|

Uploading the generated master_flat_rank.json to the Elasticsearch server is currently the last step in the ETL process.

# 4. Frontend
## 4.1. Angular
Angular is a client-side framework for developing web applications and is based on typescript. We use Angular to create the content of our pages dynamically and share functionality between our pages. 

The web page will be deployed under http://openartbrowser.org/. During development, the Angular server has to be started on localhost.

To start Angular on localhost:
* download and install [Node.js](https://nodejs.org/en/). 
* open a terminal and install Angular CLI globally: **npm install -g @angular/cli**
* navigate to project files, then type: **ng serve**
* open a webbrowser and open URL **localhost:4200**. 

## 4.2. Routing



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


## 4.3. Typescript interfaces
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
 
## 4.4. Data service
* can be used to fetch data from the database
* can be injected into every component where it is required
* offers the following methods:
  * ```findById(id:string, enrich:boolean = true) : Entity```. A general method to get an entity from our database. second parameter defines, whether referenced entities in the target entity should be loaded as well.
  * for each entity type a method to find related artworks to that type. E.g. ```findArtworksByArtists(artistIds: string[ ]) : Artwork [ ]```
  * ```findEntitiesByLabelText(text: string) : Entity [ ]```. A method which takes the user search input and generates a list of search suggestions. 
  * ```findTopEntitiesByType(type: ‘artist’ | ‘artwork’ | ‘location’ | ‘object’ | ‘material’ | ‘genre’ | ‘movement’)```. A method which returns the 20 entities of the selected type with the highest score. Will be used to fetch suggestions in the home component.
  * ```findArtworksByCategories(categories: string [[ ]])  e.g., [[‘movement’, ‘Q234’], [‘material’, Q98788]]```  → AND connected search, i.e., ElasticSearch MUST query. 

Remark about working with elasticSearch: Because elasticSearch is document-oriented, when retrieving an entity from the server, we have to send multiple requests in order to also retrieve information (other than id) about entities the target entity is related to. If no additional information should be retrieved, set enrich parameter of findById to false.

## 4.5. Components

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
  * use data service to fetch entity and related artwork data from elasticsearch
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



# 5. Development guidelines
## 5.1. Workflow and commit strategy
The GitHub repository of the project is available under https://github.com/hochschule-darmstadt/openartbrowser. To contribute to the project, a new feature branch should be created from the master branch. Changes should only be commited to this feature branch. When a feature is finished, a merge request to the master can be created via gitlab. A merge request also gives a summary over all proposed changes to the master branch and allows to start discussions about specific pieces of code. Once the assignee accepts the merge request, the branch will be merged in master. Code should be commited often and in small chunks.

# 6. Installation and deployment

## 6.1. Deployment
Execute in Git Bash in project folder:
```
cd app
npm install
ng serve -o
```

# 7. Features

## 7.1. Wikipedia Abstracts
The purpose of the the Wikipedia abstract-feature is to give more information about the displayed content to the user. For each artist, artwork, movement or genre there is a lot of background knowledge available on Wikipedia. Conveniently for each piece of the wikidata-dataset there are links to their Wikipedia site given if there is one. Each Wikipedia article has a short form which they call 'extract'. This short form is requestable over their api. We call this part the 'abstract', because it preempts a part of the article and has, most of the time, a lot of general information in it.

### 7.1.1. Backend
You can extract the abstract using this url which gives you a .json object. Therefor you need the sitelink to the localized wikipedia page as well as a page ID. We only use links to the english Wikipedia for now. Using the pywikibot, you can get the attribute `pageid` of the Wikipedia page. 

```python
def get_abstract(page_id, language_code="en"):
    url = "https://{}.wikipedia.org/w/api.php?format=json&action=query&prop=extracts&exintro&explaintext&pageids={}".format(language_code, page_id)
    resp = requests.get(url)
    resp_obj = json.loads(resp.text)
    return resp_obj["query"]["pages"][str(page_id)]["extract"]


sitelinks = item_dict["sitelinks"]
wikpedia_page = pywikibot.Page(sitelinks["enwiki"])

abstract = get_abstract(wikpedia_page.pageid)
wikipedia_link = wikpedia_page.full_url()
```

### 7.1.2. Frontend
In the frontend there are that many changes. First of all the model had to be changed. The `Entity` object has now two new attriutes `abstract` and `wikipediaLink`. These get filled in automatically when fetching data, no changes needed. Secondly each of the pages artwork, artist, movement and genre has to add in elements to display the abstract. This happens in the 'More' section of the page.

[[files/features/abstractArtist.png]]
[[files/features/abstractArtwork.png]]
