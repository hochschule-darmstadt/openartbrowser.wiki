# Requirements specification

Authors: Raihan Dewana<br>
Version: 1.3

Change history:
* 1.0 document finished
* 1.1 added missing features
* 1.2 updated page screenshots
* 1.3 updated the search engine functionality

## Contents
1. [Introduction](#1-introduction)<br>
1.1. [Purpose](#11-purpose)<br>
1.2. [Scope](#12-scope)<br>
1.3. [Organization](#13-organization)
2. [Overall Description](#2-overall-description)<br>
2.1. [Product Functions](#21-product-functions)<br>
2.2. [User Characteristics](#22-user-characteristics)
3. [Specific Requirements](#3-specific-requirements)<br>
3.1. [Functional](#31-functional)<br>
3.2. [Non-functional](#32-non-functional)<br>
3.3. [Additional Requirements for Improvements](#33-additional-requirements-for-improvements)<br>
3.4. [Design](#34-design)

# 1. Introduction
This requirements specification provides an overview of the functionality of the web application ArtBrowser. This document will cover the scope, organization, description and  requirements.

## 1.1. Purpose
The Purpose of this document is to describe the functionality and specifications of the web application ArtBrowser. The expected audiences of this document are the developers and users of the application.

## 1.2. Scope
With the ArtBrowser, the user will be able to browse through topics regarding artworks. The user will be able to search for topics using a search engine. The application will also provide suggestions of artworks.

## 1.3. Organization
The remaining portion of this document are decomposed into 2 major sections. The first section will provide an overall description of the project and the next part will give more detailed requirements.

# 2. Overall Description
This section provides a high level description of the entire application. It describes the functionality and the characteristics of an expected user.

## 2.1. Product Functions
  1. Provides the means to browse from a collection of various different artworks which includes paintings, drawings and sculptures.
  2. Provides the means to browse the collection of artworks through various topics related to the artworks including artists, genres, locations, materials used, movements and objects depicted.
  3. Provides a detailed view of the artwork and additional information about the artwork including the title, description, artist, year of inception, location, genre, movement, material, object depicted, country of origin and dimension.
  4. Provides suggestions for artworks or other categories related to the artwork for the user.
  5. The user is able to search for artworks by typing into a search bar and is given suggestions based on the input.

## 2.2. User Characteristics
The user will have to know the basic functionalities of a browser, including how to  access a webpage. The user should be familiar with the basic functionality of a search engine. The user should also be able to use the keyboard to input a search term.

# 3. Specific Requirements
## 3.1. Functional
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

## 3.2. Non-functional
1. The user shall be able to easily recognize the components and functionality of the web application.
2. The user should be able to receive the suggestions on the search bar within a reasonable amount of time.
3. The metadata should be presented in a clear and readable format.

## 3.3. Additional Requirements for Improvements
1. Accessibility for user with Disabilities
2. Mobile Application

## 3.4. Design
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