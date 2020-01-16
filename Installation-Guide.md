## Installation guide

### Frontend
To start the frontend:

- download and install Node.js.
- open a terminal and install Angular CLI globally: `npm install -g @angular/cli`

- for development mode: `ng serve` from artbrowser/app folder, app will be available in a browser on `localhost:4200`

- for deployment: `ng build --prod` on server and copy files to target directory

Frontend configuration:

- default Elasticsearch url is 'http://openartbrowser.org/api/_search'

- To change Elasticsearch url to another server, change the above url in `app/src/app/core/services/data.service.ts`

- If you want to use the local elasticsearch docker container: `npm run start_docker`

### Elasticsearch Docker Container
The repository provides a Dockerfile for building and running a local elasticsearch instance inside a docker container:

- install docker
- build and run the image via the provided helper script: `scripts/docker_elastic.sh`
- the script will kill old instances of the docker container

More information about the Dockerfile can be found [here](../wiki/System-architecture#docker-elasticsearch).

### Installation and configuration of Elasticsearch

To install the Elasticsearch server pick the correct installation method for your operating system here: [Installing Elasticsearch](https://www.elastic.co/guide/en/elasticsearch/reference/7.4/install-elasticsearch.html).

On the server Elasticsearch was installed with the advanced packaging tool (apt). It runs currently under version 7.0.0 because there were problems updating Elasticsearch. Because of this apt-get update won't update the Elasticsearch server package at the moment (Elasticsearch was removed from apt-get update list). The Ubuntu installation for the server is described on this link: [Install Elasticsearch with Debian Package](https://www.elastic.co/guide/en/elasticsearch/reference/7.4/deb.html)

The Elasticsearch directory layout can be viewed here: [Elasticsearch directory layout](https://www.elastic.co/guide/en/elasticsearch/reference/2.3/setup-dir-layout.html#_deb_and_rpm)

To configure the server you need to make changes in the `elasticsearch.yml` file which is located in `/etc/elasticsearch` (or somewhere else depending on your OS). The `elasticsearch.yml` file can be found in the repository [/openartbrowser/scripts/upload_to_elasticsearch](https://github.com/hochschule-darmstadt/openartbrowser/tree/staging/scripts/upload_to_elasticsearch). To enable the snapshot feature, which is used for index swapping, you need to provide a backup directory. On the server we use `/var/lib/elasticsearch/backup` this also depends on the operating system but it is necessary to set this backup directory in order to run the elasticsearch_helper.py script.

After all changes were written to `elasticsearch.yml` you need to restart the Elasticsearch server which can be done by following commands:

Stop the Elasticsearch server
```
sudo systemctl stop elasticsearch.service
```

Start the Elasticsearch server
```
sudo systemctl start elasticsearch.service
```

Further information about this can be found here: [Starting Elasticsearch](https://www.elastic.co/guide/en/elasticsearch/reference/current/starting-elasticsearch.html)

The nginx server forwards every search query to the Elasticsearch server (Nginx is the reverse proxy for Elasticsearch). The reason for this is that the Elasticsearch server must not be accessed from the outside via its REST interface. If this would be possible anyone could delete indices, documents, snapshots and so on.

[[files/software-architecture/ElasticSearchNginxAngularFrontend.png]]

The configuration for this can be found in `/etc/nginx/sites-enabled/default`

With the new multilanguage feature the endpoints have changed and are not the same as in the picture above but the concept stays the same.

### ETL process installation

#### Execution requirements

The scripts which extract data from wikidata for the openartbrowser are using the programming languages Python and JavaScript.
To execute them following programs are required:
- Python3 version >3.7 available at https://www.python.org/downloads/
  - > sudo apt-get install python3
- Python3 package manager pip3
  - > sudo apt-get install pip3
- Node.js >12.13.0 available at https://nodejs.org/


Installation on ubuntu (with apt):
- First add Personal Package Archives (PPA) for nodejs with curl
  - > sudo apt-get install curl
  - > curl -sL https://deb.nodesource.com/setup_12.x | sudo -E bash -
- Install nodejs with apt-get
  - > sudo apt-get install nodejs

The versions are recommendations older versions may work.

When python and node.js is installed the dependencies for the openartbrowser code can be installed.

In order to install the dependencies run the install_etl.sh script.
> ./install_etl.sh

##### Python requirements

To install all required python packages execute the following command in the script directory.
If you run install_etl.sh this will be performed within the script.

> pip3 install -r requirements.txt

- [/openartbrowser/scripts](https://github.com/hochschule-darmstadt/openartbrowser/tree/master/scripts)

---

##### JavaScript requirements

All JavaScript files are located here: [/openartbrowser/scripts/data_manipulation](https://github.com/hochschule-darmstadt/openartbrowser/tree/master/scripts/data_manipulation) . To install the requirements change to this directory in your local repository and execute:
> npm install

#### Configure data extraction

##### Pywikibot configuration

To be able to execute the art_ontology_crawler.py script you first have to configure the pywikibot installation. In the repository a [/openartbrowser/scripts/user-config.py](https://github.com/hochschule-darmstadt/openartbrowser/tree/master/scripts/user-config.py) is provided which configures the user of the pywikibot. It is necessary that this file exists in order to run the script. The script will always use the user-config.py from the directory in which you executed the art_ontology_crawler.py script. So always execute this script from the `/scripts` directory.
> python3 data_extraction/art_ontology_crawler.py


There are several options how to configure the pywikibot:
https://www.mediawiki.org/wiki/Manual:Pywikibot/user-config.py#Location .

If you want to use pywikibot with an MediaWiki account you can follow the tutorial from wikidata on the following link: https://www.wikidata.org/wiki/Wikidata:Pywikibot_-_Python_3_Tutorial/Setting_up_Shop .

### Pre-commit installation for uniform code formatting and code quality checks

We use the pre-commit library (https://pre-commit.com/) to build pre-commit hooks in conjunction with prettier for frontend code formatting (javascript, typescript etc.) and black for backend code formatting (python) (backend javascript files are also formatted by prettier). 

First off, please make sure that you have all packages listed by (...)\openartbrowser\scripts\requirements.txt and (...)\openartbrowser\app\package.json installed. 
You dont need to walk additional steps for your prettier and black configuration. However, you need to create your pre-commit hook with the pre-commit library by executing the following command:

> pre-commit install

This fetches the contents of the .pre-commit-config.yaml file in the projects root directory as parameters and builds a pre-commit file in the projects git directory based on the parsed contents.  
Afterwards your commits will be checked by prettier and black (pep8 quality checks will be done too via flake8 integrated in black). Code quality checks can be configured via the .flake8 file in the projects root, f.e. by adding more exceptions. Commit checks and code formatting is designed to be checked after a failed commit. Therefore you need to stage the changes done by black and/or prettier and correct the code quality remarks done by flake8 manually. If you want to circumvent this behaviour in emergency situations you can delete the pre-commit file in the git directory temporarily or execute the commit with the --no-verify option

> git commit --no-verify

Please do not make use of this too often since it defeats the purpose of uniform code formatting and code quality checks!
