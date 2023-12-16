If an accommodation's `AccoTypeId` is `Mountain` the theme "Hütten und Berggasthöfe" is added to the `ThemeIds`.

The Code:

Is implemented [here](https://github.com/noi-techpark/odh-api-core/blob/ef67f36b58ccb47f97240b32f2177533b1a2ff24/CDB/Parser/ParseAccommodations.cs).

```csharp
if (myacco.AccoTypeId == "Mountain")
{
    myacco.ThemeIds.Add("Hütten und Berggasthöfe");
}
```