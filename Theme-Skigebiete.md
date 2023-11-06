If an accommodation's `DistrictId` exists in a predefined ski area list, the theme "Am Skigebiet" is added to the `ThemeIds`.

___
The Code:

```csharp
var isinskiarealist = myskiarealist.Root.Elements("Fraction").Where(x => x.Value == myacco.DistrictId).Count();

if (isinskiarealist > 0)
{
    myacco.ThemeIds.Add("Am Skigebiet");
}
```