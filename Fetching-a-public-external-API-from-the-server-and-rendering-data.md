## What are APIs?

APIs or Application Programming Interface is an intermediary  that allows a website of application to connect to, most of the time, another application. With a fetch request, you are able to request data from an API based on parameters you provide to the API. 

## Why would you use an API?

Whenever you create an application or website and want to fetch information from an external source, for example weather information. 
APIs often require an API key, a lot of APIs are not free and you buy access to the API with an API key. With this API key you gain access to the API. With for example an weather API, you can send a request to the weather API with the location of the area you want to request weather information from.

## Most used APIs

* [Google Analytics](https://developers.google.com/analytics/devguides/integrate/) | API used to retrieve data linked to the activity on your website tracked by google.
* [Google Maps](https://cloud.google.com/maps-platform/) | The Google Maps API is widely used, whenever you use a Google Maps widget to show your companies location, you are using an API.
* [Google Fonts](https://developers.google.com/fonts/docs/developer_api) | Most of us have all used a Google Font to improve the look of our website, without noticing you have been using an API.
* [Youtube](https://developers.google.com/youtube/documentation/) | Whenever you embed a video from Youtube on your website, you are using the Youtube API.

## SteamAPI

the SteamAPI gives access to an HTTP based Web API which can be used to access many Steamworks (Steamworks is a set of tools and services that help game developers and publishers build their games ) features. The API contains public methods that can be accessed from any application capable of making an HTTP request, such as game client or server. Some features however are locked behind privacy settings of users and will return as undefined in an API request. 

## SteamAPI (NPN package)
Integrating the SteamAPI was done using this [package](https://www.npmjs.com/package/steamapi#steamapigetuserbadgesid-%E2%87%92-codepromiseltplayerbadgesgtcode). It gives you the ability to request a list of data from the SteamAPI. 

### Initializing a new SteamAPI user 
```javascript
const SteamAPI = require('steamapi');
const steam = new SteamAPI('steam token');
```
### Example of fetching a users SteamID64 (variation on the a SteamID) using the API

```javascript
steam.resolve('https://steamcommunity.com/id/jortdus').then(id => {
    console.log(id); // 76561198088092037
});
```

### Requesting a users summary

```javascript
steam.resolve(steamUser).then(id => {
    steam.getUserSummary(id).then(userSummary => {
        console.log(userSummary)
    /**
    userSummary {
        avatar: {
            small: 'https://steamcdn-a.akamaihd.net/steamcommunity/public/images/avatars/7f/7fdf55394eb5765ef6f7be3b1d9f834fa9c824e8.jpg',
            medium: 'https://steamcdn-a.akamaihd.net/steamcommunity/public/images/avatars/7f/7fdf55394eb5765ef6f7be3b1d9f834fa9c824e8_medium.jpg',
            large: 'https://steamcdn-a.akamaihd.net/steamcommunity/public/images/avatars/7f/7fdf55394eb5765ef6f7be3b1d9f834fa9c824e8_full.jpg'
        },
        steamID: '76561198146931523',
        url: 'http://steamcommunity.com/id/jortdus/',
        created: 1406393110,
        lastLogOff: 1517725233,
        nickname: 'Jort',
        primaryGroupID: '103582791457347196',
        personaState: 1,
        personaStateFlags: 0,
        commentPermission: 1,
        visibilityState: 3
    }
    */
    })
})
```

This data is filtered and entered into a database collection. 
There is a lot more possible with this API but because of the scope of the project, I decided to stick to the userSummary.
The API gives you the ability to check the games in the users library, how much they have played those games and what games they have played recently.


## Sources and websites mentioned 

[Google Analytics](https://developers.google.com/analytics/devguides/integrate/)

[Google Maps](https://cloud.google.com/maps-platform/)

[Google Fonts](https://developers.google.com/fonts/docs/developer_api)

[Youtube](https://developers.google.com/youtube/documentation/)

[SteamAPI package](https://www.npmjs.com/package/steamapi#steamapigetuserbadgesid-%E2%87%92-codepromiseltplayerbadgesgtcode)

[What is an API? In English, please. FreeCodeChamp](https://www.freecodecamp.org/news/what-is-an-api-in-english-please-b880a3214a82/)