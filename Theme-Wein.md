If an accommodation has an altitude value below or equal to 900 and if the accommodation's `DistrictId`exists in a predefined wine list the theme "Wein" is added to the `ThemeIds`. More detail below.

___

### Altitude Check
The code checks the `altitude` of the accommodation, and if the value is less than or equal to 900, it proceeds to the next step.

### Wine List Check
The code loads a predefined XML file, the "winelist," which contains data about wine-related districts. It then checks if the accommodation's `DistrictId` matches any entry in the "winelist."

___

The Code:

Is implemented [here](https://github.com/noi-techpark/odh-api-core/blob/ef67f36b58ccb47f97240b32f2177533b1a2ff24/CDB/Parser/ParseAccommodations.cs).

```csharp
var weinaltitude = myacco.Altitude;

if (weinaltitude != null)
{
    int weinaltitudeint = Convert.ToInt32(weinaltitude);

    if (weinaltitudeint <= 900)
    {
        //XDocument mywinelist = XDocument.Load(xmldir + "Wine.xml");

        //In Weinliste schauen
        var isinwinelist = mywinelist.Root.Elements("Fraction").Where(x => x.Value == myacco.DistrictId).FirstOrDefault();

        if (isinwinelist != null)
        {
            myacco.ThemeIds.Add("Wein");
        }
    }
}
```
