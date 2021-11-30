**We receive from Consisto:**

XML for `Suedtirol Wein Betriebe`  
https://suedtirolwein.secure.consisto.net/companies.ashx  
XML for `Suedtirol Wein Awards`  
https://suedtirolwein.secure.consisto.net/awards.ashx  
  
The related content between `Weinkellereien` and `WineAwards` is created during the import and a `CompanyId` is always assigned in the award list, e.g.

66061773-ec45-49e5-88b7-66774e1813d6
This ID is then searched for in the `Weinkellereien` and the RelatedContent entry is created.

We do not know exactly where this is assigned in the Consisto CMS. Presumably the company is set on the `WineAwards` as in the xml data.
