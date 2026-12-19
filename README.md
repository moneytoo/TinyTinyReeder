## Tiny Tiny Reeder

Tiny Tiny RSS client in HTML/JS.

It is not meant as full featured replacement of Tiny Tiny RSS. Instead it is intended as clean and simple client for quick and light reading on the go.

It works best in Chrome (or as PWA); while it may not work in browsers such as Safari (as this client uses features such as ``pointer events``, ``scroll snap`` etc.).

I'm not sure if this client will ever mature into anything bigger, more feature full and configurable but it works more than fine already for me. I use it everyday as my only RSS reader. (But I have only up to 50 articles a day.)<br>
(I use this project to broaden my knowledge about HTML/CSS/JS as last time I learn about HTML was 15 years ago.)   

### Behavior / limitations:

 - List only shows up to 200 unread articles
 - There is no list of feeds (yet; TODO)
 - Opening article doesn't make it read on server! This is intended behavior. Swipe it away (or press ``X``) to mark it read and remove from list.
 - Works offline (no automatic image caching or support for managing read states; automatic background sync in service worker - investigate)

### Installation

Edit ``URL``, ``USERNAME`` and ``PASSWORD`` in ``index.html``. Copy all the files (ideally) on the same host as Tiny Tiny RSS (to avoid configuring cross domain requests). I use path ``/tt-rss/m/``.

### Screenshots

#### List & detail in portrait

<img width="320px" src="https://github.com/user-attachments/assets/d34dc92f-dc74-40ed-ac60-a7e87e620514" /> <img width="320px" src="https://github.com/user-attachments/assets/10403aad-f886-4c6d-9dd1-d141194efa14" />

#### Landscape

<img height="320px" src="https://github.com/user-attachments/assets/842978b5-ee66-4c57-a443-d5959885d6c8" />

#### List & detail in portrait (dark)

<img width="320px" src="https://github.com/user-attachments/assets/5f15a2a2-c434-48cd-bec4-31c9d3a2f108" /> <img width="320px" src="https://github.com/user-attachments/assets/16fe121b-c904-40b4-b2ad-314a375086db" />

#### Landscape (dark)

<img height="320px" src="https://github.com/user-attachments/assets/37fe7b8b-dc25-4e95-8aac-3e35ae982ca5" />

#### Desktop

<img width="800px" src="https://github.com/user-attachments/assets/ed6d7013-304f-417c-916b-1769daf6b124" />

### Controls

 - Tap article in the list to open view article content.
 - Swipe article in the list: Green - go to url of the article; Red - mark article as read and remove from the list. 

<img width="320px" src="https://github.com/user-attachments/assets/f83d0e7c-031a-4ba1-8039-85680417085e" /> <img width="320px" src="https://github.com/user-attachments/assets/c4342d22-e546-4b15-9f97-4bb86bcd8e74" />

#### Keyboard shortcuts

 - ``J``/``K``: Next/previous article
 - ``V``: Go to article URL
 - ``X``: Mark article as read and remove from list
 - ``R``: Reload list/page
 
