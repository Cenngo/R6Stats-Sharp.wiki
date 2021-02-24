# Requesting Data from the API
There are a total of 6 generic request types
- [Generic Stats Request](#generic-stats)
- [Seasonal Stats Request](#seasonal-stats)
- [Operator Stats Request](#operator-stats)
- [Weapon Stats Request](#weapon-stats)
- [Weapon Category Stats Request](#weapon-category-stats)
- [Leaderboard Request](#leaderboard)

## Getting the Response
The main client class exposes a method for all of the  request types mentioned above. Every method (other than `GetLeaderboard()`) returns a generic type `APIResponse<T>`, which contains the status code for the response, the payload _(if the request was successful)_, the error string _(if the request was unsuccessful)_. Before processing the payload you need to check if the request was successful. 

ex.
```csharp
var response = await client.GetGenericStats("<username>", Platform.PC);
if(response.IsSuccessful){
     //do stuff
}
else{
     Console.WriteLine(response.Error);
}
```

---

### Generic Stats
Generic stats contains the general information about a player like; player's past aliases, stats for different gamemodes, stats for different queue types (ie. ranked, casual...), total distance travelled, total number of DBNOs... etc. 
Although this type of response contains the overall stats for ranked queue, it does not contain the current rank information. To get current/past rank information refer to [Seasonal Stats](#seasonal-stats)

### Seasonal Stats
Seasonal Stats contains the ranked information for every season the player participated in. Current and past ranked data be obtained using this request type. 

Currently the API returns the seasonal stats for the different regions(NA, EU, AS) seperatly but since the unification of the regions, all the ranked data for all of the regions are indentical and any of them can be used to get the same data.

This will be changed in the next build of the library and I advise you not to implement the concrete class in your project for this reason. Use `IRankedData` whereever possible.

Current ranked data can be access through `CurrentRankedData` property in the seasonal stats.  

```csharp
var response = await client.GetSeasonalStats("<username>", Platform.PC);
if(response.IsSuccessful){
     IRankedData curentRankedData = response.Payload.CurrentRankedData;
} 
```

The past seasons are included in `SeasonalStats` and keyed with their corresponding season's name. Then you can just get the ranked data from any one of the regions,

```csharp
var season = response.Payload.SeasonalStats["Neon Dawn"];
IRankedData rankedData = season.Regions[0];
```

### Operator Stats
