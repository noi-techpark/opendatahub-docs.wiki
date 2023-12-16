If an accommodation's `DistrictId` exists in a predefined ski area list, the theme "Am Skigebiet" is added to the `ThemeIds`.

___
The Code:

Is implemented [here](https://github.com/noi-techpark/odh-api-core/blob/ef67f36b58ccb47f97240b32f2177533b1a2ff24/CDB/Parser/ParseAccommodations.cs).

```csharp
var isinskiarealist = myskiarealist.Root.Elements("Fraction").Where(x => x.Value == myacco.DistrictId).Count();

if (isinskiarealist > 0)
{
    myacco.ThemeIds.Add("Am Skigebiet");
}
```