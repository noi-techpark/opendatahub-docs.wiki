If an accommodation has a `altitude` above 1000, the theme "**In der Höhe**" is added to the `ThemeIds`.

---

Code:

Is implemented [here](https://github.com/noi-techpark/odh-api-core/blob/ef67f36b58ccb47f97240b32f2177533b1a2ff24/CDB/Parser/ParseAccommodations.cs).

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