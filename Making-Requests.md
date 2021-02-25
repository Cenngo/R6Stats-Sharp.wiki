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
---

### Generic Stats
Generic stats contains the general information about a player like; player's past aliases, stats for different gamemodes, stats for different queue types (ie. ranked, casual...), total distance travelled, total number of DBNOs... etc. 
Although this type of response contains the overall stats for ranked queue, it does not contain the current rank information. To get current/past rank information refer to [Seasonal Stats](#seasonal-stats)

---
### Seasonal Stats
Seasonal Stats contains the ranked information for every season the player participated in. Current and past ranked data be obtained using this request type. 

The API returns the seasonal stats seperatly with their respective region. Although the ranked data has been unified since the "Shadow Legacy", because the past season data was stored seperatly this kind of response is necessary to get the true game information for the older seasons. With that said, if you are only concerned with the recent season datas, you can use whatever region data you want.

The API returns all of the available versions of the player's ranked data, current and past. This data is parsed into a `Dictionary<DateTime, RegionStat>`. Every version is keyed with their respective time stampt, representing the Date/Time when it was synced to the database. 

For accessing the current ranked data, the library has a built in method which retrieves the most recent version of the NA region(which is currently identical to EU and AS). Current ranked data can be access through `CurrentRankedData` property in the seasonal stats.  

```csharp
var response = await client.GetSeasonalStats("<username>", Platform.PC);
if(response.IsSuccessful){
     IRankedData curentRankedData = response.Payload.CurrentRankedData;
} 
```

The past seasons are included in `SeasonalStats` and keyed with their corresponding season's name. Then you can just get the ranked data from any one of the regions,

```csharp
var response = await client.GetSeasonalStats("<username>", Platform.PC);
if(response.IsSuccessful){
     // season data for Neon Dawn
     var season = response.Payload.SeasonalStats["neon_dawn"];

     // get the most recently synced data
     var dataSync = season.Regions.NCSA.ElementAt(0).Values;
     // time stampt of data sync
     DateTime syncTime = dataSync.Key;
     // stored player data
     RegionStat data = dataSync.Value;
}
```

---
### Operator Stats
Operator Stats include the detaied information about operators. The stats are ranging from the total kills the player scored with the operator to the number of times the player used the operators special ability. Operator data is stored in a `IReadOnlyDictionary<string, OperatorStat>` and every operator is keyed with its name.
ex.

```csharp
var response = await client.GetOperatorStats("<username>", Platform.PC);
if(response.IsSuccessful){
     var sledge = response.Payload.Operators["Sledge"];
}
```

---
### Weapon Stats

