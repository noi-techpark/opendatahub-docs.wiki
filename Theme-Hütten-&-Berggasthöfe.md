If an accommodation's `AccoTypeId` is `Mountain` the theme "Hütten und Berggasthöfe" is added to the `ThemeIds`.

The Code:
```csharp
if (myacco.AccoTypeId == "Mountain")
{
    myacco.ThemeIds.Add("Hütten und Berggasthöfe");
}
```