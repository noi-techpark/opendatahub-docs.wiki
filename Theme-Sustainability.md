
If an accommodation has the **MarketingGroupId** `3EA6116A6103498799B642C9C56D8301` or if any of the following tags are assigned:
- "**bio hotels südtirol**"
- "**ecolabel hotels**"
- "**gstc hotels**"
- "**klimahotel**"

The theme "Sustainability" is added to the `ThemeIds`.

---

**The Code**:

Is implemented [here](https://github.com/noi-techpark/odh-api-core/blob/ef67f36b58ccb47f97240b32f2177533b1a2ff24/CDB/Parser/ParseAccommodations.cs).

```csharp
List<string> sustainabilityodhtagtocheck = new List<string>();
sustainabilityodhtagtocheck.Add("bio hotels südtirol"); //Bozen
sustainabilityodhtagtocheck.Add("ecolabel hotels"); //Brixen
sustainabilityodhtagtocheck.Add("gstc hotels"); //Bruneck            
sustainabilityodhtagtocheck.Add("klimahotel"); //Sterzing

//check if one of this odhtags is assigned

var sustainabilityfeaturecheck = myacco.MarketingGroupIds != null ? myacco.MarketingGroupIds.Where(x => x == "3EA6116A6103498799B642C9C56D8301").Count() : 0;
var sustainabilitytagintersection = myacco.SmgTags != null && myacco.SmgTags.Count > 0 ? sustainabilityodhtagtocheck.Intersect(myacco.SmgTags).Count() : 0;

if (sustainabilityfeaturecheck > 0 || sustainabilitytagintersection > 0)
    myacco.ThemeIds.Add("Sustainability");
```
