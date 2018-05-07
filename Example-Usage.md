## Player Info
* Getting Player information
```java
api.userEndpoint().getPlayer("<your-player-name>");
```
* Getting Player Status
```java
api.userEndpoint().getPlayerStatus("<your-player-name>");
```
* Getting Player Achievements
```java
api.userEndpoint().getPlayerAchievments(<your-player-id>);
```
* ~~Getting all above~~

## Server Status
* Getting Last known server status (data fetching from status page)
```java
Feeds feedsAll = api.gameEndpoint().serverStatus().getFeeds(true); // for all platforms in specific game
Feeds feeds = api.gameEndpoint().serverStatus().getFeeds(); // for specific platform and specific game

feeds.getLastIncident(); // <--
```
* Getting Current server status
```java
api.gameEndpoint().serverStatus().getStatus()
```

## Items, Loadouts, Decks
`Soon`
## Gods, Champions and his Skins
`Soon`