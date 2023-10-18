If an accommodation has a `altitude` above 1000, the theme "**In der Höhe**" is added to the `ThemeIds`.

---

Code:
```csharp
var altitude = myacco.Altitude;

if (altitude != null)
{
    int altitudeint = Convert.ToInt32(altitude);

    if (altitudeint > 1000)
    {
        myacco.ThemeIds.Add("In der Höhe");
    }
}
```