**In general, on all data from LTS the ID of a record always has the TicWeb ID.**
IDs of **gastronomies** have the prefix `GASTRO`, **IDM-Activity-Poi** have the prefix `smgpoi`.

Gastronomies are a special case, there is a prefix `GASTRO` because on LTS database both Accommodations and Gastronomies have the same IDs.

So looking at the GastronomyList the ID always shows this prefix `GASTRO`. The TicWeb ID is exactly this string without the prefix `GASTRO`

**Example:**
For Id "GASTROC56BCD86F62FA2625D6014B2854FE0E9" "A.nett Hotel" the according TIC Web ID is "C56BCD86F62FA2625D6014B2854FE0E9".

Searches run either with the prefix and without.

As well Also the IDs on the Container IDM-Activity-Poi (it contains duplicates of LTS Activities, Pois, Gastronomies) have always the prefix **smgpoi**and the original Id is saved in the column "custom-Id".
