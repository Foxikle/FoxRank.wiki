## Welcome to the FoxRank wiki!

In order to use the FoxRank methods and API you must add it to your dependencies.

If you're using maven add this code to your `pom.xml`.

```xml
<dependency>
    <groupId>com.github.foxikle</groupId>
    <artifactId>FoxRank</artifactId>
    <version>v1.6.x</version>
</dependency>
```
###### NOTE: This may be out dated, so check [here](https://github.com/Foxikle/FoxRank/packages/) for the latest releases.

***
Then you can use the methods.

`Rank#getPrefix()`
Returns a String of the specified Rank's prefix formatted with ChatColors

`Rank#getPowerLevel()`
Returns a int of the Specified Rank's power level.

`Rank#getRankID()`
Returns a String in block capitols with the Rank's ID

`Rank#getRankFromString(String)`
returns a Rank from the inputted String. If there is no match returns DEFAULT.

`RankedPlayer(Player)`
Gets a RankedPlayer as an interface of CustomPlayer. (NOT Player)

`RankedPlayer rp = new RankedPlayer(Player);`
Gets the Player's rank if they have one.

`RankedPlayer#setRank(Rank)`
Sets the player's rank

`RankedPlayer#getRank()`
Gets the Player's current Rank

`RankedPlayer#getPrefix()`
Returns a String of the specified Rank's prefix formatted with ChatColors

`RankedPlayer#getPowerLevel()`
Returns a int of the Specified Rank's power level.

`RankedPlayer#getRankID()`
Returns a String in block capitols with the Rank's ID

`RankedPlayer#isVanished()`
returns a Boolean of if the player is Vanished

`RankedPlayer#isNicked()`
returns a Boolean of if the player is Nicked

`RankedPlayer#mutePlayer(Instant, String)`
void, prevents player from using chat for the specified time.

`RankedPlayer#unmutePlayer()`
void, allows player to use the chat.

`RankedPlayer#getMuteReason()`
returns a String, the reason the player was muted. 
###### NOTE: This is the LAST mute reason, even if the player is not currently muted.

`RankedPlayer#getMuteDuration()`
Returns an Instant until the player in unmuted. Returns 0, if the player is not muted.

`RankedPlayer#getFormattedMuteDuration()`
return a String formatted in d/h/m/s. Returns `0s` if the player is not muted.