The request to add a new tag will arrive via email at help@opendatahub.com, specifying the tags to be added and the datasets they should be associated with. 

When you receive this request, first check if the specified tags already exist in the dataset. If they do not, proceed to add them, associating each with the specified datasets provided in the email.

To create a new Tag, navigate to the Databrowser webpage and log in, as you’ll need special access to create tags. Find the dataset named “Open Data Hub Tags.” Use this direct link to access it: https://databrowser.opendatahub.com/dataset/table/tourism/v1/Tag

On the dataset page, click the “Add a record” button.

<img width="959" alt="noi_tag_0" src="https://github.com/user-attachments/assets/227bb206-5056-4452-b3ea-a962ff9ddbc6">

In the “Main Data” section, input the tag name as specified in the request email. If possible, please insert the Name of the Tag in de / it / en Language.

<img width="959" alt="noi_tag_1" src="https://github.com/user-attachments/assets/7148c94a-5212-413f-93ff-428c6f94005b">

Below, there is a box titled “Types”, click on “Add new”

<img width="959" alt="noi_tag_2" src="https://github.com/user-attachments/assets/31b5090d-187b-4cbe-bd5e-8f8e4666b2cf">

Select the type of the Tag, which provides additional classification for the tag beyond the “Valid for Entity” field. This helps further categorize tags for filtering and understanding their purpose. 

For example:
* Gastronomy Tags: Types might include cuisinecodes, facilitycodes, dishcodes, or gastronomycategory, distinguishing the context or application of the tags.
* Event Tags: Types might include eventtopic, eventtag, or eventclassification, clarifying the nature of each tag within a broader category.

This classification is especially useful when multiple datasets share similar tags but need further differentiation.

You can retrieve all the existing "Types" with https://tourism.api.opendatahub.com/v1/Distinct?type=tag&fields=Types.[*]&getasarray=true.

<img width="959" alt="noi_tag_3" src="https://github.com/user-attachments/assets/2e41fe7f-2724-47f9-a4ac-e5b903ca2a52">

In the “Valid for Entity” box, add each dataset provided in the email for which the tag should be applicable. Here all values which normally are in the _Meta.Type field can be added. 

You can retrieve all the values you can use with https://tourism.api.opendatahub.com/v1/Distinct?odhtype=odhmetadata&fields=Type&getasarray=true.

<img width="959" alt="noi_tag_4" src="https://github.com/user-attachments/assets/239ed6b0-530c-4880-afbd-5d8a3e727bf2">

On the section “Active on Source” select “true”.
At the bottom of the page, under “Source”, select the source of the new tag, typically this should be “NOI AG”

<img width="959" alt="noi_tag_5" src="https://github.com/user-attachments/assets/65350bf8-4e41-4f33-9367-7d8a9e32f414">

Now, select the section “License” on the menu on the left side of the page. 

If the source of the tag is “NOI AG”, put “CC0” as “License”, put “https://noi.bz.it/” as “License Holder” and select “False” for “Closed Data”.

<img width="962" alt="noi_tag_6" src="https://github.com/user-attachments/assets/fab5f1eb-20f7-4aaa-bb8b-ba607c7c9597">
