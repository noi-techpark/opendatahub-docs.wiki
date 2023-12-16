If an accommodation's `DistrictId` is listed in the predefined Alpin district list, the theme "Alpin" is added to the `ThemeIds`.
The Districts that are "Alpin" are saved in the "Alpin.xml"

___
The Code:

Is implemented [here](https://github.com/noi-techpark/odh-api-core/blob/ef67f36b58ccb47f97240b32f2177533b1a2ff24/CDB/Parser/ParseAccommodations.cs).

```csharp
var isinalpinelist = alpinelist.Root.Elements("Fraction").Where(x => x.Value == myacco.DistrictId).Count();

if (isinalpinelist > 0)
{
    myacco.ThemeIds.Add("Alpin");
}
```

