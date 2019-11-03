# Developer guide

## Workflow
To structure the workflow we use github and the tools it provides.

1. Always start with an Issue. If you have a feature you want to have implemented or you found a bug in the software write an Issue. There is a template for feature requests configured which provides a guideline how the issue should be structured. The following questions should be answered:
    - Why do you want this feature?
    - What goals should be achieved?
    - What solution are you proposing?
    - What possible other solution have you thought about?
    - What effects does your solution have on other code / future development
    - What are acceptance criteria? When is the feature complete?

2. The issue is being assigned to the appropriate team. The team finds and organizes its work packages itself. All changes are beeing made in a feature branch to minimize the implications and side effects with other teams.

3. When the feature has been developed the team creates a pull request with request for review. The maintainer then reviews the Code and discusses any ambiguities that may arise. If the acceptance criteria regarding feature and code quality are matched the reviewer accepts the pull request

## Tools
- Backend: 
    - Elasticsearch
    - Nginx

- Backend (Batch):
    - Python
    - NodeJS

- Frontend:
    - Angular
    - Typescript

## Mutli languages
The website is translated in multy languages, both labels and content. 

### Client/Labels
To create a multy lanugage website the i18n feature from angular is used.  
The translation files can be found under `app/src/locale`.  
The complete documentation, how you intecrate and use it, can be found at the offical documentation side: https://angular.io/guide/i18n

#### Add new label 
If you want to translate a new label, the container element for this label must have the `i18n` property like:
- `<h1 i18n="User welcome|An introduction header for this sample@@introductionHeader">  Hello i18n! </h1>`
- `<ng-container i18n="Title|Description@@id"> Some translated label</ng-container>`  

The complete documenation can be read in the i18n docs.
 
After you added a new label you must create a new xlf file. This can be done with the command `npm run locale`.
Now you have a new message.xlf file under `app/src/locale`. The new translation value must now be added to the other existing `message.{{language}}.xlf` files with the exact target value. 

#### Add new lanugage 
To present the website in a new language you first must create a new `message.{{language}}.xlf` file under `app/src/locale`. 

To translate the values you can use a tool like TinyTranlator: https://martinroob.github.io/tiny-translator/en.  
How to use the tool can be read by the user manuals here: https://github.com/martinroob/tiny-translator.  
After you translated all values to the new lanuage you can place the file  under `app/src/locale`. 

To generate the website in the new translated lanugage you must add a new angular settings field for build and serve in the file `angular.json`.
The following config must be added:
```
{  
"projects": {  
	...  
	"art-browser": {  
		...  
		"architect": {  
			...  
			"build": {   
				"configurations": {  
					...  
					"{{lanugage}}": {  
							  "aot": true,  
							  "outputPath": "dist/browser/{{lanuage}}/",  
							  "i18nFile": "src/locale/messages.{{lanuage}}.xlf",  
							  "i18nFormat": "xlf",  
							  "i18nLocale": "{{lanuage}}",  
							  "i18nMissingTranslation": "error"  
					}  
				}   
			},  
			"serve": {  
				"configurations": {  
					...  
					"{{lanugage}}": {  
								  "browserTarget": "art-browser:build:{{lanugage}}"  
					}  
				}  
			}  
		}  
	}  
}  
```
After that, to run the right command you should add the build and serve script command in the `package.json` file.
```
"scripts": {
    ...
    "start:{{lanugage}}": "ng serve --configuration={{lanugage}}",
    "build:{{lanugage}}": "ng build --configuration={{lanugage}}"
}
```
Now you can build the projekt with the added lanugage by the command `npm run build:{{lanugage}}` or start the dev server with `npm run serve:{{lanugage}}`.

### Backend/Content  

## Installation guide
## Specifications