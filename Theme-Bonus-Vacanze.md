For accommodations with specific features, if a feature with the ID `"D448B037F37843B3B49C15CAFBBC5669"` is present, the theme `"Bonus Vacanze"` is added to the `ThemeIds`.

___

The Code:

Is implemented [here](https://github.com/noi-techpark/odh-api-core/blob/ef67f36b58ccb47f97240b32f2177533b1a2ff24/CDB/Parser/ParseAccommodations.cs).

```csharp
if (myacco.Features != null)
{
    var balance = myacco.Features.Where(x => x.Id == "D448B037F37843B3B49C15CAFBBC5669").Count();

    if (balance > 0)
    {
        myacco.ThemeIds.Add("Bonus Vacanze");
    }
}
```