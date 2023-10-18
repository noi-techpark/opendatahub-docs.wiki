If an accommodation has the features listed below, the theme "**Regionale Wellness**" is added to the `ThemeIds`.

- **Both** are mandatory:
	- **B5CFA063BEEB4631B7A0DE836030E2ED**
		- DE: Wellness
		- EN: Wellness
		- IT: Wellness
	- **E72CE3544DA2475E97B9C034DA6F1595**
		- DE: Massagen
		- EN: Massages
		- IT: Massaggi

- **One** of the two is mandatory:
	- **D417529377CB430389E07787D8A3A483**
		- DE: Sauna
		- EN: Sauna
		- IT: Sauna
	- **5E57209D17244BA09A0400A498E549AE**
		- IT: Bagno turco
		- DE: Dampfbad
		- EN: Steam bath


- **One** of the two is mandatory:
	- **7BCAF604E17B46F2A2C6CAE70C5B621F**
		- DE: Hallenbad
		- EN: Indoor pool
		- IT: Piscina coperta
	- **B2103635BD224E64A812FD2BF53C8DCA**
		- DE: Freibad
		- EN: Outdoor  pool
		- IT: Piscina all’aperto
```mermaid
graph LR

    A[Features needed for 'Regionale Wellness'] --> B[B5CFA063BEEB4631B7A0DE836030E2ED - Wellness]
    A --> C[E72CE3544DA2475E97B9C034DA6F1595 - Massages]
    A --> D
    D{min. 1 of 2} --> E[D417529377CB430389E07787D8A3A483 - Sauna]
    D --> F[5E57209D17244BA09A0400A498E549AE - Steam bath]
    A --> G
    G{min. 1 of 2} --> H[7BCAF604E17B46F2A2C6CAE70C5B621F - Indoor pool]
    G --> I[B2103635BD224E64A812FD2BF53C8DCA - Outdoor pool]
```

---

Code:
```csharp
if (myacco.Features != null)
{
    var biken = myacco.Features.Where(x =>
        x.Id == "8068941DF6F34B9D955965062614A3C2" ||
        x.Id == "349A4D98B26B448A908679142C3394D6" ||
        x.Id == "BF108AD2B62042DF9FEAD4E865E11E75" ||
        x.Id == "05988DB63E5146E481C95279FB285C6A" ||
        x.Id == "5F22AD3E93D54E99B7E6F97719A47153");

    bool biken1 = false;
    bool biken2 = false;
    bool biken3 = false;
    bool biken4 = false;
    bool biken5 = false;
    bool bikenbadge = false;

    if (myacco.MarketingGroupIds.Where(x => x == "F2CAAF48AC1C4EE88342FB4E59610A68").Count() > 0)
        bikenbadge = true;


    if (biken.Count() > 0)
    {
        foreach (var mybiken in biken)
        {
            if (mybiken.Id == "8068941DF6F34B9D955965062614A3C2")
                biken1 = true;
            if (mybiken.Id == "349A4D98B26B448A908679142C3394D6")
                biken2 = true;
            if (mybiken.Id == "BF108AD2B62042DF9FEAD4E865E11E75")
                biken3 = true;
            if (mybiken.Id == "05988DB63E5146E481C95279FB285C6A")
                biken4 = true;
            if (mybiken.Id == "5F22AD3E93D54E99B7E6F97719A47153")
                biken5 = true;
        }                    
    }

    if ((biken1 && biken2 && biken3) || biken4 || biken5 || bikenbadge)
    {
        myacco.ThemeIds.Add("Biken");
    }
}
```