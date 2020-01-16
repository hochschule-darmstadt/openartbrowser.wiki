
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

![](files/features/videosArtwork.png)

A video can be created by for example calling `<app-video [entity]="artist" (videoFound)="videoFound($event)"></app-video>`. This would create a video that shows about the regarding artist. Moreover a videoFound Method is true when a video is available, that is necessary for the Youtube Button to appear.

The Frontend for the Youtube Videos consists of the Video Component. The videos are loaded in the html (`video.component.html`) section via an iframe. The iframe uses as `src` the `safUrl` tag that is defined in the typescript file (`video.component.ts`) to prevent Cross Site Scripting. 
In the typescripts `Onint` method it is verified if a video for the given `entity` exists. If so a the `videoUrl` is assigned to the `safeUrl` with the Methode `getTrustedUrl`. The `getTrustedUrl` method sanitizes the url that is provide in the `youtube_videos.csv`.
To check wether videos are still existing and to prevent broken video links the Method `validateVideoExists` validates that the links are not broken.
