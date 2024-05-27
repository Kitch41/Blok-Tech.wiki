## My API

For my API's i need 2 different API's:
* 1 WebAPI
* 1 regular api

After failing this project i came back to this project with a fresh look and now i see there are a few api's i can use.
I did some research into Regular api's and which one i wanted to use. i ended up looking into Game API's. I want to show a few games on the page.
For the webapi i decided to go with the intersection observer since it works well with the game api i chose.


## Research

I started looking for Api's on the publicapi's github. There i found a few api's but none that i needed. I started looking on the internet where i found the steamapi. This can list a lot of games a user owns. But after trying to get it to work it wouldn't give me an api key. After that i started looking for more api's until i ended at the igdb api. Its an api that can lookup a lot of information on games.

Out of the few possible api's the IGDB api is the best. The Steam list api needs a key and i wasn't able to get that. The igdb api does come with a few quirks. But i managed to get through them by using postman to test the calls. after a while the api gave me 10 items with the highest rating

## How it works

The IGDB API works a little complicated. You have to first get an auth key by calling this api:


## Conclusion

I decided to go with the [IGDB](https://www.igdb.com/api) API. It is an extensive api with covers as well as many other game details.


## Other Api's

I looked into some other potential api's but decided not to use them afterwards. here are some:

* [Fortnite API](https://fortnitetracker.com/site-api), Fortnite Stats Database ( requires API Key )
* [FREETOPLAY](https://www.freetogame.com/api-doc), Free-To-Play Games Database ( harder to use )
* [Steam](https://steamcommunity.com/dev), Steam games database ( harder to use and requires API Key )