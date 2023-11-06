If an accommodation's `AccoTypeId` is `Farm` the theme "**Bäuerliche Welten**" is added to the `ThemeIds`.

The Code:
```csharp
if (myacco.AccoTypeId == "Farm")
{
    myacco.ThemeIds.Add("Bäuerliche Welten");
}
```