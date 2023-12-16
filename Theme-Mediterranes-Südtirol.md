If an accommodation's `DistrictId` is present in a specified list of Mediterranean districts, the theme "Mediterran" is added to the `ThemeIds`.
The Districts that are "Mediterran" are saved in the "Mediterranean.xml"


___

The Code:

Is implemented [here](https://github.com/noi-techpark/odh-api-core/blob/ef67f36b58ccb47f97240b32f2177533b1a2ff24/CDB/Parser/ParseAccommodations.cs).

```csharp
var isinmediterranlist = mymediterranenlist.Root.Elements("Fraction").Where(x => x.Value == myacco.DistrictId).Count();

if (isinmediterranlist > 0)
{
    myacco.ThemeIds.Add("Mediterran");
}
```

