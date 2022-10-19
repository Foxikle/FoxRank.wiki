## Welcome to the FoxRank wiki!

In order to use the FoxRank methods and API you must add it to your dependencies.

If you're using maven add this code to your `pom.xml`.
```xml
        <dependency>
            <groupId>me.foxikle</groupId>
            <artifactId>FoxRank</artifactId>
            <version>0.1.5</version>
            <scope>system</scope>
            <systemPath>THIS IS YOUR FILEPATH OF YOUR SERVER PLUGINS FILE</systemPath>
        </dependency>
```
###### NOTE: this is NOT for your final product. This is for BETA TESTING
I will provide a proper repository later down the line
***
Then you can use the methods.
Rank#getPrefix()
Returns a String of the specified Rank's prefix formatted with ChatColors
Rank#getPowerLevel()
Returns a int of the Specified Rank's power level.
Rank#getRankID()
Returns a String in block capitols with the Rank's ID
getRankFromString(String)
returns a Rank from the inputted String. If there is no match returns DEFAULT.

##### RankedPlayer(Player player)
Gets a RankedPlayer as an interface of Player.
`RankedPlayer rp = new RankedPlayer(player);`
Gets the Player's rank if they have one.
##### RankedPlayer#setRank(Rank rank)
Sets the player's rank
##### RankedPlayer#getRank()
Gets the Player's current Rank
##### RankedPlayer#getPrefix()
Returns a String of the specified Rank's prefix formatted with ChatColors
##### RankedPlayer#getPowerLevel()
Returns a int of the Specified Rank's power level.
##### RankedPlayer#getRankID()
Returns a String in block capitols with the Rank's ID
##### RankedPlayer#isVanished()
returns a Boolean of if the player is Vanished
##### RankedPlayer#isNicked()
returns a Boolean of if the player is Nicked