If an accommodation's `AccoTypeId` is `Farm` the theme "**Bäuerliche Welten**" is added to the `ThemeIds`.

The Code:

Is implemented [here](https://github.com/noi-techpark/odh-api-core/blob/ef67f36b58ccb47f97240b32f2177533b1a2ff24/CDB/Parser/ParseAccommodations.cs).

```csharp
if (myacco.AccoTypeId == "Farm")
{
    myacco.ThemeIds.Add("Bäuerliche Welten");
}
```