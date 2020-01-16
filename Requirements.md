# Requirements


##     Introduction

openArtBrowser is a Web application for educating in visual art, fascinating users for paintings, drawings and sculptures. OpenArtBrowser is solely based on linked open data, namely from Wikidata, and Wikimedia Commons, and its source code is open source.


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



##  User Interaction Concept

In this section, we introduce the user interaction concept of openArtBrowser by presenting some of the pages.


###  Homepage

The homepage of openArtBrowser provides two prominent elements:
    1. A search bar allows actively searching for visual arts. Animated suggestions like “Try Mona Lisa” invite to start searching.
    2.  Seven tiles with search facets show suggestions for concrete artworks, artists, movements, locations, materials, genres, and motifs. The suggestions are animated and change from time to time.
The home page changes appearance each time the page is visited or re-loaded. 


[[files/diagrams/Homepage.png]]
Different appearances of the openArtBrower homepage


### Facets

The following search facets are provided:
    
1. Artwork: Concrete paintings, drawings, or sculptures, e.g., “Prayer before the meal” by Quirijn van Brekelenkam
2. Artist: painter or sculptor, e.g., Leonardo da Vinci
3. Movement: Artistic movement, e.g., land art
4. Location: Places where artworks are exhibited, e.g., Luxembourg Museum
5. Material: Materials that were used in artworks, e.g., plywood
6. Genre: Artistic genres, e.g., Cycladic art
7. Motif: Things or aspects depicted in an artwork, e.g., suicide.
Each facet has a unique icon which is used consistently throughout the application. 



[[files/diagrams/Search_facets.png]]
Search facets on the homepage


For each facet there are pages with interesting details. For example, on artist pages the birth dates and death dates and of artists, their citizenship, artistic movements etc. are displayed. In the lower part of the pages, artworks are shown which match the facet. E.g., on the page for the motif “mother”, depictions of mothers are shown. Sliders allow to show more artworks which do not fit on one page. An animation moves the sliders from time to time. 

[[files/diagrams/Artist_motif_page.png]]
Examples of artist page (Leonardo da Vinci) and motif page (mother)


### Artworks

The focus of openArtBrowser is on artworks. When selecting an artwork in a facet page, then the respective artwork page is opened. See Fig. 1 for an example. Depicted is the upper part of the artwork page. The lower part (related artworks, Fig. 1) is described below.
The upper part of the artwork page contains a depiction of the artwork itself and metadata. When expanding the image in full-screen mode, a high resolution image is loaded which can be zoomed to inspect details. 
The metadata contains details about the artist, the location, and the inception of the artwork. To focus on the painting itself, more metadata are hidden when opening an artwork page but can be displayed with one click as shown in Fig. 1. 

[[files/diagrams/Artwork_page.png]]
Example of an artwork page (Virgin of the Rocks by Leonardo da Vinci), upper part


### Related Artworks

At the bottom of an artwork page, related artworks are depicted. Artworks are considered related if they share at least on motif, artist, location, genre, movement or material. 

[[files/diagrams/Related_artworks.png]]
Related artworks (artwork page, lower part)

In different tabs, related artworks for one specific facet can be displayed. The tab “All” which is activated when opening an artwork page combines all facets. When hovering over one of the related artworks (in Fig. 1 the artwork “Madonna and Sleeping Child with Three Angels”), then those tags are highlighted which are shared between both artworks. E.g., The artworks “Virgin of the Rocks” and “Madonna and Sleeping Child with Three Angels” both are oil paintings on canvas, belong to the genre religious art and depict virgin Mary, child Jesus and angels, and are both exhibited in Room 710 of the Louvre Museum in Paris. So, using this feature, different artworks can be compared. 




### Semantic Search

In all pages of the Web application, the search bar can be used. While the user is typing search terms, search suggestions are displayed, similarly to a Google search. Unlike the Google suggestions, the openArtBrowser suggestions are disambiguated semantically and assigned to the search facets. 

[[files/diagrams/Autosuggest.png]]
Search bar with semantic autosuggest when typing “vi…”


In the example of Fig. 1, the user is typing the letters “vi…”. Various artworks, artists, materials, genres and motifs are displayed which contain the letters “vi” (case-insensitive), grouped according to their facet. The matching letters “vi” are highlighted (in green). A sophisticated heuristic ranking selects a limited number (here 10) of suggestions from a potentially very large number of matches.  Ranking criteria include:

1. Ranking of artworks and facets: The ranking heuristics include: The more information available for an artwork the higher its rank; the more artworks exist for a facet the higher its rank.
2. Position of match: The ranking heuristics include: Matches at the beginning of the first word (e.g., “Virgin Mary”) are ranked higher than matches at the beginning of another word (e.g., “architectural view”), which are, again, ranked higher than matches within words (e.g., “David”).
3. Diversity: More different facets are favored over only one or very few facets, even if their ranking according to criteria (1) and (2) might be lower.


Whenever a user selects an autosuggested term, the respected page is opened immediately. However, the user may continue to refine the search by adding more search criteria. See Fig. 1.

[[files/diagrams/Multiple_search_conditions.png]]
Multiple search conditions



In the example, the user has specified the search criteria “Rouen Cathedral” (motif) and “Claude Monet” (artist). If more than one search condition is entered, a search result page is opened that shows artworks which satisfy all search conditions (AND connected search); in the example all artworks by Claude Monet that depict Rouen Cathedral (25 hits on display).
When the user enters a search string but does not select any suggestion, a full-text search in the labels of all entities is performed. A full-text search may also be refined by additional search criteria. 





# Requirements specification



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

# Functional Requirements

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

## Non-functional Requirements
1. The user shall be able to easily recognize the components and functionality of the web application.
2. The user should be able to receive the suggestions on the search bar within a reasonable amount of time.
3. The metadata should be presented in a clear and readable format.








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

