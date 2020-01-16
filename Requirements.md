# Requirements

Fascinating with Open Data:
openArtBrowser*
Bernhard G. Humm[0000-0001-7805-1981]
Hochschule Darmstadt – University of Applied Sciences 
Haardtring 100, 64295 Darmstadt, Germany
bernhard.humm@h-da.de
Abstract. This in-use-paper presents openArtBrowser, a Web application for educating in visual art, fascinating users for paintings, drawings and sculptures. OpenArtBrowser is solely based on linked open data and its code is open source. It fosters serendipity by supporting users to discover new aspects of art out of curiosity, without actively searching. The user interaction concept and software architecture is explained and discussed. 
Keywords: Linked open data, semantic search, serendipity.
    1 Introduction
In this in-use-paper we present openArtBrowser1, a Web application for educating in visual art, fascinating users for paintings, drawings and sculptures. OpenArtBrowser is solely based on linked open data, namely from Wikidata2, and Wikimedia Commons3, and its source code is open source4.
This work has partly been inspired by our earlier works in digital heritage and GLAM (galleries, libraries, archives and museums) [1-6] which resulted, amongst others, in the digital collection of Städel Museum Frankfurt5, one of the most prominent art museums in Germany.
OpenArtBrowser serves two use cases:
    1. Active search: The user wants to retrieve speciﬁc information about visual art, e.g., details about a painting.
    2. Browsing: The user has no need for speciﬁc information but wants to be inspired by art, e.g., looking at artworks that fascinate him or her and learn interesting aspects.

With openArtBrowser, we pursue the following goals:
    1. Learning with fun: The user shall learn new aspects of visual art in a joyful and playful manner.
    2. Open Data: All data about visual art shall be from open sources.
    3. Serendipity: The user shall discover new aspects of art out of curiosity, without actively searching for it. Also regular users shall be surprised by unexpected findings over and over again. 
    4. Usability: The application shall be easy to use, i.e., be simple, consistent and self-explanatory, shall focus on relevant information, have low response time etc.
    5. Aesthetics: Corresponding to the domain of visual art, the application shall convey an aesthetic appearance. 
    6. Responsive Design: The application shall be usable on various devices, including desktop computers, tablet computers, and smartphones.
    2 User Interaction Concept
In this section, we introduce the user interaction concept of openArtBrowser by presenting some of the pages.
        2.1 Homepage
The homepage of openArtBrowser provides two prominent elements:
    1. A search bar allows actively searching for visual arts. Animated suggestions like “Try Mona Lisa” invite to start searching.
    2.  Seven tiles with search facets show suggestions for concrete artworks, artists, movements, locations, materials, genres, and motifs. The suggestions are animated and change from time to time.
The home page changes appearance each time the page is visited or re-loaded. See Fig. 1.

Fig. 1. Different appearances of the openArtBrower homepage
        2.2 Facets
The following search facets are provided:
    1. Artwork: Concrete paintings, drawings, or sculptures, e.g., “Prayer before the meal” by Quirijn van Brekelenkam
    2. Artist: painter or sculptor, e.g., Leonardo da Vinci
    3. Movement: Artistic movement, e.g., land art
    4. Location: Places where artworks are exhibited, e.g., Luxembourg Museum
    5. Material: Materials that were used in artworks, e.g., plywood
    6. Genre: Artistic genres, e.g., Cycladic art
    7. Motif: Things or aspects depicted in an artwork, e.g., suicide.
Each facet has a unique icon which is used consistently throughout the application. See Fig. 1.

Fig. 1. Search facets on the homepage

For each facet there are pages with interesting details. For example, on artist pages the birth dates and death dates and of artists, their citizenship, artistic movements etc. are displayed. In the lower part of the pages, artworks are shown which match the facet. E.g., on the page for the motif “mother”, depictions of mothers are shown. Sliders allow to show more artworks which do not fit on one page. An animation moves the sliders from time to time. See Fig. 1.

Fig. 1. Examples of artist page (Leonardo da Vinci) and motif page (mother)
        2.3 Artworks
The focus of openArtBrowser is on artworks. When selecting an artwork in a facet page, then the respective artwork page is opened. See Fig. 1 for an example. Depicted is the upper part of the artwork page. The lower part (related artworks, Fig. 1) is described below.
The upper part of the artwork page contains a depiction of the artwork itself and metadata. When expanding the image in full-screen mode, a high resolution image is loaded which can be zoomed to inspect details. 
The metadata contains details about the artist, the location, and the inception of the artwork. To focus on the painting itself, more metadata are hidden when opening an artwork page but can be displayed with one click as shown in Fig. 1. 


Fig. 1. Example of an artwork page (Virgin of the Rocks by Leonardo da Vinci), upper part
        2.4 Related Artworks
At the bottom of an artwork page, related artworks are depicted. Artworks are considered related if they share at least on motif, artist, location, genre, movement or material. See Fig. 1.
In different tabs, related artworks for one specific facet can be displayed. The tab “All” which is activated when opening an artwork page combines all facets. When hovering over one of the related artworks (in Fig. 1 the artwork “Madonna and Sleeping Child with Three Angels”), then those tags are highlighted which are shared between both artworks. E.g., The artworks “Virgin of the Rocks” and “Madonna and Sleeping Child with Three Angels” both are oil paintings on canvas, belong to the genre religious art and depict virgin Mary, child Jesus and angels, and are both exhibited in Room 710 of the Louvre Museum in Paris. So, using this feature, different artworks can be compared. 


Fig. 1. Related artworks (artwork page, lower part)
        2.5 Semantic Search
In all pages of the Web application, the search bar can be used. While the user is typing search terms, search suggestions are displayed, similarly to a Google search. Unlike the Google suggestions, the openArtBrowser suggestions are disambiguated semantically and assigned to the search facets. See Fig. 1.

Fig. 1. Search bar with semantic autosuggest when typing “vi…”
In the example of Fig. 1, the user is typing the letters “vi…”. Various artworks, artists, materials, genres and motifs are displayed which contain the letters “vi” (case-insensitive), grouped according to their facet. The matching letters “vi” are highlighted (in green). A sophisticated heuristic ranking selects a limited number (here 10) of suggestions from a potentially very large number of matches.  Ranking criteria include:
    1. Ranking of artworks and facets: The ranking heuristics include: The more information available for an artwork the higher its rank; the more artworks exist for a facet the higher its rank. 
    2. Position of match: The ranking heuristics include: Matches at the beginning of the first word (e.g., “Virgin Mary”) are ranked higher than matches at the beginning of another word (e.g., “architectural view”), which are, again, ranked higher than matches within words (e.g., “David”).
    3. Diversity: More different facets are favored over only one or very few facets, even if their ranking according to criteria (1) and (2) might be lower.

The concepts of the semantic autosuggest feature are oriented at [7].
Whenever a user selects an autosuggested term, the respected page is opened immediately. However, the user may continue to refine the search by adding more search criteria. See Fig. 1.


Fig. 1. Multiple search conditions
In the example of Fig. 1, the user has specified the search criteria “Rouen Cathedral” (motif) and “Claude Monet” (artist). If more than one search condition is entered, a search result page is opened that shows artworks which satisfy all search conditions (AND connected search); in the example all artworks by Claude Monet that depict Rouen Cathedral (25 hits on display).
When the user enters a search string but does not select any suggestion, a full-text search in the labels of all entities is performed. A full-text search may also be refined by additional search criteria.  
    3 Linked Open Data Source
All data displayed in openArtBrowser is open source. All metadata stems from Wikidata6, a collaboratively edited knowledge base hosted by the Wikimedia Foundation which is used, e.g., by Wikipedia. All images are hosted at Wikimedia Commons7 under a Creative Commons License. 
Wikidata is a knowledge base (a.k.a. knowledge graph, ontology) that can be read and edited by both humans and machines. It stores topics, concepts or objects, their attributes and relationships. See Fig. 1 showing the first page of the Wikidata entry for Mona Lisa8.

Fig. 1. Wikidata entry for Mona Lisa
Every Wikidata entry has a unique identifier (here Q12418) and a label in various languages. All information is stored as key-value-pairs where keys are pre-defined properties, e.g. creator (P170), and values are either references to other Wikidata items, e.g., Leonardo da Vinci (Q762), or literals like a concrete birth date.
Wikidata is rich in information, both in terms of number of items and number of attributes for each item. The entry for Mona Lisa contains more than 200 attributes, including all links to Wikipedia pages about Mona Lisa. 
From Wikidata, we extract the following entities:
    • 110,000 artworks, e.g., Mona Lisa
    • 21,000 motifs, e.g., mountains
    • 16,000 artists, e.g., Leonardo da Vinci
    • 4,800 locations, e.g., Louvre Museum
    • 520 materials, e.g., oil paint
    • 250 genres, e.g., portrait
    • 220 movements, e.g., Renaissance

        3.1 Data Model
For those entities, we selected attributes of interest. Fig. 1 shows the data model of openArtBrowser, i.e., all entities, their attributes and associations as a UML class diagram. 
The central entity is Artwork with subtypes Painting, Drawing and Sculpture. All entities have an id, a label and optionally a description. Different entities have different other optional attributes, e.g., height and width for an Artwork, date_of_birth and date_of_death for an Artist, latitude and longitude (lat, lon) for a Location, etc. The central entity Artwork is associated with the entities Material, Genre, Movement, Artist, Location, and Motif. 


Fig. 1. Data model
        3.2 Data Modeling Considerations
How did we select those entities and their attributes out of hundreds of entities and attributes provided in Wikidata? This was the result of a lengthy process inspecting the data provided. We used the following selection criteria.
    • Requirements: Entities and attributes were selected which were deemed relevant for meeting the requirements of an art browser, i.e., information which is interesting to users. For example, information about artists and their backgrounds is certainly interesting. Also interesting is information about motifs depicted. Information we omitted were, e.g., the inventory number of artworks, the course of death of artists, the director / manager of museums, etc. Such attributes were not deemed relevant.
    • Quality: We carefully checked the quality of data provided for certain attributes since the quality of crowdsourced data may vary considerably. 	
For example, we observed the “instance of” and “subclass of” relationships of motifs. These attributes allow to model hierarchies of broader and narrower terms. This could potentially be useful. Users of openArtBrowser could, e.g., search for a motif “animal” and find artworks which are tagged with motifs “dog”, “cow”, “horse” etc. (but not explicitly tagged “animal”). 	
However, we decided not to include this feature in openArtBrowser. The reason being that, due to a lack of agreed modelling guidelines, “instance of” and “subclass of” relationships are used inconsistently, nearly arbitrarily by the Wikidata community.	
If we had blindly included hierarchical search according to the “instance of” and “subclass of” relationships, the search for motif “animal” would have also resulted in artworks that are tagged with motif “wife”. Why is this the case? This is because in Wikidata, the following relationship chain is modelled: wife is subclass of woman, is subclass of female, is subclass of Homo sapiens, is subclass of omnivore, is subclass of animal9.  
Quantity: We also took into consideration, how frequently certain attributes are being tagged in Wikidata. For example, the Attribute “Iconclass notation” of artworks is relevant for expert users of openArtBrowser, since it indicates the iconography of artworks. The data quality is also good. Insofar, iconography would be a candidate for another facet. However, Iconclass notation is so rarely tagged so that it would be frustrating for a user to select this facet and then being able to navigate to only one or two other artworks. 
It is worth noting that all three criteria, requirements, quality and quantity, may vary over time. Therefore, adapting the data model should be considered regularly. 
    4 Software Architecture
The software architecture of openArtBrowser consists of the online Web application and an offline batch.  Fig. 1 gives an overview.

Fig. 1. Software architecture of openArtBrowser

The online Web application is designed as a two-layer architecture with the presentation and application logic being implemented in HTML10 / CSS11 / TypeScript12 using the Angular13 Web application framework. The datastore is implemented using the search engine Elasticsearch14. Queries to the datastore are executed very fast within a few milliseconds.
The offline batch implements a semantic ETL (extract, transform, load) process, which can be seen as the curation process of the arts data. In this process, relevant data is extracted from the knowledge base (Wikidata), is semantically enriched and transformed so that it can be loaded into the datastore (Elasticsearch). The offline batch process can be started regularly (e.g., weekly) and executes for more than 24 hours. This relatively poor performance is due to the response time of the Wikidata server. However, this does by no means affect the performance of the online Web application. 
Semantic ETL is implemented with the Python programming language15. For extracting relevant data from Wikidata, the Python framework Pywikibot16 is used. Extraction is based on the data model as depicted in Fig. 1. 
Data cleansing is an important part of the extraction process. Since Wikidata attributes are not statically typed and Wikidata is crowdsourced, the quality of entries varies considerably. During the extraction process, a syntactic quality check is performed and data entries which do not conform to the expected data types are omitted. For example, references from artworks to artists which are no proper Wikidata links are omitted. The same applies for inception dates which are no integer numbers. Extracted data is stored as JSON files.
Semantic enrichment means adding value to the raw data. This includes computing custom ranks of artworks and all facets. The ranking criteria are described in Section 2.5. All ranks are normalized to values between 0 and 1 and get evenly distributed, so that the median always gets the rank 0.5. This enables comparing the ranks of artworks, artists, movements, genres, motifs, etc. Semantic enrichment also includes adding data from other sources, e.g., Wikipedia, Youtube, Iconclass, etc. 
Transformation means storing the arts data in a format required by the datastore (Elasticsearch). In this case, this is a JSON format which reflects the data model as depicted in Fig. 1. Associations between entities are represented as arrays of Wikidata IDs.
Finally, loading is the step of updating the Elasticsearch index with newly extracted data. This is done using the Elasticsearch Update API which ensures continuous operation of the Web application. 
    5 Discussion
We discuss openArtBrowser by comparing the implementation with the goals set out in the introduction.
    1. Learning with fun: So far, no systematic user test has been performed and evaluated and insofar, there is no scientific proof yet that this goal has been reached. Instead, openArtBrower has been tested in an adh-oc manner by various user and age groups. We observed users having fun discovering unexpected aspects in artworks and following tags, particularly motifs that were as yet unknown to them. 
    2. Open Data: All data displayed in openArtBrowser is open source from Wikidata and Wikimedia Commons.
    3. Serendipity: There are various aspects of serendipity in openArtBrowser. 	
The home page displays tiles with changing artworks, artists, movements, motifs etc. including their images. They invite users to follow interesting topics out of curiosity, without actively searching. In order to surprise also regular users over and over again, the home page and the tile contents change each time.	
All pages contain a gallery of artworks which attract attention. Those galleries are animated and slide from time to time (10 seconds). Additionally, artworks are shuffled on each use so that frequent users still can discover new aspects. 	
The artwork page displays a gallery of related artworks where different relations are offered: motif, genre, movement, etc. 	
Information about artworks are displayed as tags with hyperlinks. Clicking on those tags allows for discovering new aspects. 	
Finally, also the semantic autosuggest feature fosters serendipity as various options for completing and refining the search terms are offered. 	
However, the fact that search results are ranked and only the top-ranked entities are presented may lead, even with shuffling, to a filter bubble. This means that highly ranked entities get displayed regularly, but lowly ranked entities seldom or even never.  
    4. Usability: The application has been designed to be as simple as possible. Icons are used consistently in the semantic autosuggest, in tags, and in headlines of pages. Focus is on relevant information. E.g., on the artwork page, detail metadata is hidden when opening a page in order to avoid information overload.	 
The response time is less than 1s for each page access, even when lots of information are displayed. Only when displaying images in full screen mode, high-resolution images are loaded which may take a little longer. 	
Unser interaction follows common conventions, e.g., tags being clickable. Unusual interactions like comparing metadata of two artworks in the related artwork section are explained with a hint. An about page explains the use of the Web application in text form.
    5. Aesthetics: We consider the Web application to be aesthetic and first users of openArtBrowser confirm this impression. 
    6. Responsive Design: openArtBrowser is responsive and can be used on various devices, including desktop computers, tablet computers, and smartphones.
So, we conclude that openArtBrowser meets the goals set out in Section 1. 

The openArtBrowser implementation could also be used to implement a custom deployment with your own selection of artists and artworks. For this, the GitHub project would have to be forked and a filter would have to be implemented in the semantic ETL process. 
Furthermore, the openArtBrowser concept and implementation could be used to implement semantic browsers for other application domains, e.g., movies, events, science, literature, history, politics, etc. For this, the GitHub project would have to be forked and the data model, the semantic ETL process, and the Web application would have to be adapted.
    6 Conclusions and Future Work
We have presented openArtBrowser, a Web application for educating in visual art, fascinating users for paintings, drawings and sculptures. OpenArtBrowser is solely based on linked open data and its source code is open source. 
OpenArtBrowser is actively being developed further. At the time of writing, the following features are being implemented:
    1. Multi-language support: The first implementation of openArtBrowser was in English: dialog controls as well as metadata. We are currently implementing support for additional languages, namely German, French, Spanish, and Italian. 
    2. More data sources: Using semantic interlinking, openArtBrowser is enriched with additional data, e.g., Wikipedia abstracts. Care is being taken that this will not diminish the focus on relevant information and will not result in information overload.
    3. Multimedia: YouTube videos about artworks, artists and artistic movements are integrated in openArtBrowser.
    4. Analytics: User interactions are being logged in order to learn about the behavior of users and potentially improve user experience.
Future work will elaborate on this. In particular, Wikidata’s identifier links to other knowledge graphs can be used to enrich data, e.g., WikiArt17, Europeana18, and Getty19. The filter bubble effect may be reduced, e.g., by regularly displaying some lowly ranked entities as well. Also, we could experiment with other ranking criteria like the Wikidata rank or usage statistics.
In addition to adding features to openArtBrowser, we intend to perform a thorough user evaluation and expect to learn insights for further improving the Web application.
Visit openartbrowser.org and discover the fascinating world of visual arts!
References
    1. Bernhard Humm, Timm Heuss: "Schlendern durch digitale Museen und Bibliotheken - Vom Umgang mit riesigen semantischen Daten" (in German). In Börteçin Ege, Bernhard Humm, Anatol Reibold (Editors): Corporate Semantic Web". Springer-Verlag, 2015. ISBN 978-3-642-54885-7. 
    2. Timm Heuss, Bernhard Humm, Tilman Deuschel, Torsten Fröhlich, Thomas Herth, Oliver Mitesser: Semantically Guided, Situation-Aware Literature Research. Workshop on User Interaction built on Library Linked data (UILLD 2013), Pre-conference to the 79th World Library and Information Conference, Singapore, 2013. In H.G. Cervone, L. G. Svensson (Eds): "Linked Data and User Interaction", pp 66-84. Walter De Gruyter GmbH,  Berlin / Boston, 2015. ISBN: 978-3-11-031692-6
    3. Tilman Deuschel, Timm Heuss, Bernhard Humm: "The Digital Online Museum". Proceedings of the 4th International Workshop on Semantic Digital Archives (SDA 2014). London, UK, September 2014.
    4. Tilman Deuschel, Christian Greppmeier, Bernhard Humm, Wolfgang Stille: "Semantically Faceted Navigation with Topic Pies". Proceedings of the 10th International Conference on Semantic Systems (SEMANTiCS 2014), Leipzig, Germany. ACM Press New York, USA, 2014. ISBN: 978-1-4503-2927-9, DOI: 10.1145/2660517.2660520.
    5. Tilman Deuschel, Timm Heuss, Bernhard Humm, Torsten Fröhlich: "Finding without Searching - A Serendipity-based Approach for Digital Cultural Heritage". Proceedings International Conference on Digital Intelligence (DI 2014), Nantes, France, 2014.
    6. Chantal Eschenfelder, Karsten Gresch, Torsten Fröhlich, Bernhard Humm, Thorsten Greiner, Peter Eierdanz, Frank Blumenberg: "The other way round: from semantic search to collaborative curation". Nordic Digital Excellence in Museums Conference (NODEM 2013), Stockholm, Sweden, Dec. 2013. Author, F.: Article title. Journal 2(5), 99–110 (2016).
    7. Ulrich Beez, Bernhard G. Humm, Paul Walsh: "Semantic AutoSuggest for Electronic Health Records". In: Hamid R. Arabnia, Leonidas Deligiannidis, Quoc-Nam Tran (Eds): Proceedings of the 2015 International Conference on Computational Science and Computational Intelligence. Las Vegas, Nevada, USA, 7-9 Decemeber 2015. IEEE Conference Publishing Services 2015. ISBN 978-1-4673-9795-7/15, DOI 10.1109/CSCI.2015.85





# Requirements specification

Original author: Raihan Dewana<br>
`
## Contents
* [Introduction](#introduction)
    * [Purpose](#purpose)
    * [Scope](#scope)
    * [Organization](#organization)
* [Overall Description](#overall-description)
    * [Product Functions](#product-functions)
    * [User Characteristics](#user-characteristics)
* [Specific Requirements](#specific-requirements)
    * [Functional](#functional)
    * [Non-functional](#non-functional)
    * [Additional Requirements for Improvements](#additional-requirements-for-improvements)
    * [Design](#design)`

# Introduction
This requirements specification provides an overview of the functionality of the web application ArtBrowser. This document will cover the scope, organization, description and  requirements.

## Purpose
The Purpose of this document is to describe the functionality and specifications of the web application ArtBrowser. The expected audiences of this document are the developers and users of the application.

## Scope
With the ArtBrowser, the user will be able to browse through topics regarding artworks. The user will be able to search for topics using a search engine. The application will also provide suggestions of artworks.

## Organization
The remaining portion of this document are decomposed into 2 major sections. The first section will provide an overall description of the project and the next part will give more detailed requirements.

# Overall Description
This section provides a high level description of the entire application. It describes the functionality and the characteristics of an expected user.

## Product Functions
  1. Provides the means to browse from a collection of various different artworks which includes paintings, drawings and sculptures.
  2. Provides the means to browse the collection of artworks through various topics related to the artworks including artists, genres, locations, materials used, movements and objects depicted.
  3. Provides a detailed view of the artwork and additional information about the artwork including the title, description, artist, year of inception, location, genre, movement, material, object depicted, country of origin and dimension.
  4. Provides suggestions for artworks or other categories related to the artwork for the user.
  5. The user is able to search for artworks by typing into a search bar and is given suggestions based on the input.

## User Characteristics
The user will have to know the basic functionalities of a browser, including how to  access a webpage. The user should be familiar with the basic functionality of a search engine. The user should also be able to use the keyboard to input a search term.

# Specific Requirements
## Functional
1. General
   1. The user shall be able to perform a search by typing on a search bar across  all pages.
      1. The search engine should give suggestions determined by the input given by the user.
      2. The suggestions are classified into different categories (artwork, artist, location, movement, material, genre, and object)
      3. When the user clicked on a suggestion and the suggestion is an artwork, the user shall be redirected to the artwork page.
      4. When the user clicked on a suggestion and the suggestion is not an artwork, a chip containing the term of the suggestion will be added to the search bar and the user shall be redirected to the corresponding page.
      5. When the user performs a search of the term without clicking any suggestion, a chip containing the term will be added to the search bar and the user shall be redirected to the result page.
      6. When multiple chips are present, the user shall be able to perform a wildcard search with the chips and they should also be redirected to the result page.
   2. The user shall be able to navigate to the homepage and impressum using a drop down menu on all pages.
2. Homepage
   1. The user shall be able to search for topics (refer to point A.a.ii) by typing into a search bar.
      1. The search engine is identical to the search engine described in point A.
   2. The user shall be able to browse through different suggestions for artworks classified in different categories (refer to point A.a.ii).
      1. When the user clicked on a suggestion, they should be redirected to a page detailing the suggestion.
      2. The suggestions in every category shall change every 10 seconds. The timer resets when the user manually slide the suggestion.
3. Artwork Page
   1. The user shall be able to inspect an image of the artwork along with its metadata.
      1. The image of the topic is the focal point of the page.
      2. When clicked the image is enlarged and covers the whole page.
      3. When enlarged the image can be zoomed in or out with buttons or scroll.
      4. The metadata is shown at the bottom of the image.
      5. Metadata with its own page are presented as hyperlinks, which shall redirect the user to the page.
   2. The user shall be able to browse through different suggestions of artworks related to the artwork described by the page.
      1. The suggestions are classified into different categories(refer to point A.a.ii, including “All”).
      2. The suggestions are strictly related to the artwork.
      3. The suggestions inside a category are sorted by the amount of relations they have with the artwork.
      4. The relations of the suggested artworks with the artwork are shown and highlighted below the suggested artwork.
4. Pages for other categories
   1. The user shall be able to inspect an image of/depicting the topic along with its metadata.
      1. The metadata is shown at the left side of the image.
      2. Metadata with its own page are presented as hyperlinks, which should redirect the user to the page.
   2. The user shall be able to browse through artworks related to the topic.
5. Result Page
   1. The user shall be able to browse through different artworks related to the term or chips submitted.
      1. When the user clicked on a suggestion, they will be redirected to a page containing the particular topic.
6. Impressum
   1. Discloses information about the publisher of that website.

## Non-functional
1. The user shall be able to easily recognize the components and functionality of the web application.
2. The user should be able to receive the suggestions on the search bar within a reasonable amount of time.
3. The metadata should be presented in a clear and readable format.

## Additional Requirements for Improvements
1. Accessibility for user with Disabilities
2. Mobile Application

## Design
1. Home page (on 29.05.2019):
[[files/specification/home-page.png]]

2. Artwork Page (on 29.05.2019):
[[files/specification/artwork-page.png]]

3. Artist page (on 29.05.2019):
[[files/specification/artist-page.png]]

4. Location page (on 29.06.2019):
[[files/specification/location-page.png]]

5. Material page (on 05.06.2019):
[[files/specification/material-page.png]]

6. Genre page (on 29.05.2019):
[[files/specification/genre-page.png]]
	
7. Motif Page (on 05.06.2019):
[[files/specification/motif-page.png]]

8. Movement Page (on 05.06.2019):
[[files/specification/movement-page.png]]

9. Result Page (on 15.06.2019):
[[files/specification/result-page.png]]






# Features
`
## Contents
* [Wikipedia Abstracts](#wikipedia-abstracts)
    * [Backend](#backend-abstracts)
    * [Frontend](#frontend-abstracts)
* [Youtube Videos](#youtube-videos)
    * [Backend](#backend-videos)
    * [Frontend](#frontend-videos)


## Wikipedia Abstracts
The purpose of the the Wikipedia abstract-feature is to give more information about the displayed content to the user. For each artist, artwork, movement or genre there is a lot of background knowledge available on Wikipedia. Conveniently for each piece of the wikidata-dataset there are links to their Wikipedia site given if there is one. Each Wikipedia article has a short form which they call 'extract'. This short form is requestable over their API. We call this part the 'abstract', because it preempts a part of the article and has, most of the time, a lot of general information in it.

### Backend Abstracts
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

### Frontend Abstracts
In the frontend there are not that many changes. First of all the model had to be changed. The `Entity` object has now two new attriutes `abstract` and `wikipediaLink`. These get filled in automatically when fetching data, no changes needed. Secondly each of the pages artwork, artist, movement and genre has to add in elements to display the abstract. This happens in the 'More' section of the page.

[[files/features/abstractArtist.png]]
[[files/features/abstractArtwork.png]]

## Youtube Videos

### Backend Videos


### Frontend Videos

Videos are displayed for Artworks (max. 3), Artist (max. 2) and Movement (max. 2). An icon next to the More Tap shows wether one or multiple videos are available.



The Frontend for the Youtube Videos consists of the Video Component. The videos are loaded in the html (`video.component.html`) section via an iframe. The iframe uses as `src` the `safUrl` tag that is defined in the typescript file (`video.component.ts`) to prevent Cross Site Scripting. 
In the typescripts `Onint` method it is verified if a video for the given `entity` exists. If so a the `videoUrl` is assigned to the `safeUrl` with the Methode `getTrustedUrl`. The `getTrustedUrl` method sanitizes the url that is provide in the `youtube_videos.csv`.
To check wether videos are still existing and to prevent broken video links the Method `validateVideoExists` validates that the links are not broken.

