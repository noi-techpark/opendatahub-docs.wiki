If an accommodation's `DistrictId` is listed in the predefined Dolomiten district list, the theme "Dolomiten" is added to the `ThemeIds`.
The Districts that are "Dolomiten" are saved in the ""Dolomites.xml"

___
The Code:
```csharp
var isindolomitenlist = dolomiteslist.Root.Elements("Fraction").Where(x => x.Value == myacco.DistrictId).Count();

if (isindolomitenlist > 0)
{
    myacco.ThemeIds.Add("Dolomiten");
}
```

