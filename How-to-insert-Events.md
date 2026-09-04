<!--
SPDX-FileCopyrightText: NOI Techpark <digital@noi.bz.it>

SPDX-License-Identifier: CC0-1.0
-->

# Events Creation and Management guidelines
## Events in the Open Data Hub
The first thing to do is to go on the [databrowser's Events page](https://databrowser.opendatahub.testingmachine.eu/dataset/table/tourism/v1/Event)

This is the page for the Events. To be able to edit events and add records you will have to login first.<br>
![Login](https://raw.githubusercontent.com/LucaBarbolini/Noi-tech-park-databrowser-event-guide-images/main/Login.png)<br>

Then to add a record you can click the button on the top left, or to edit an already existing record you can click on the button with the pen.<br>
![Add a record](https://raw.githubusercontent.com/LucaBarbolini/Noi-tech-park-databrowser-event-guide-images/main/Add-a-record.png)<br>

<!-- ![image](https://user-images.githubusercontent.com/101118017/205593258-9d809208-a930-416c-9324-632aef9a2de8.png)
![image](https://user-images.githubusercontent.com/101118017/205593295-35839a0e-d1a0-4df6-b2b7-82dba051af5a.png) -->

### Creating or Editing a record
After clicking on the add records button this page will open.<br>
![Main data view](https://raw.githubusercontent.com/LucaBarbolini/Noi-tech-park-databrowser-event-guide-images/main/Main-data-view.png)<br>

Here there is the space to insert every information about the event. Some information is mandatory.

### Mandatory fields

#### Main data
- Shortname 
    - Same as the title of the event.
- Published on
    - Specify where the event should be published.
- Active on Source
    - Set to true for events that should be displayed on NOI platforms.
- Source
    - Select the source from which the data is obtained.

#### Text information
- Title
    - Title of the event.
- Base Text
    - Description of the event.

#### Images
The first uploaded image will be the main image displayed alongside the event. By default, the images should be uploaded as jpg or png in landscape format, with a max size of 4MB and in the format of 1170x780px.
For NOI events, an image is mandatory.

#### Event details
- Date Begin, Date End
    - To keep inserting data simple, Date Begin and Date End are calculated out of the min and max value present in Event Date. Read-only field.
- Event Venue
    - Select the venue where the event takes place.
    - If the Venue is not a NOI Venue, select the Other venue, which allows to add custom room entries for off-site locations.
- [Event Dates](#event-dates-management) **(at least one Event Date has to be inserted!)**
    - From
        - In format dd.mm.yyyy
    - To
        - In format dd.mm.yyyy
    - Begin
        - In format hh.mm
    - End
        - In format hh.mm
    - Active
        - *Active=false* means that the room is booked internally in the system, but is not displayed as booked on the channels.
    - Venue Room
        - Select the room(s) where the event takes place.

#### Event Properties
For events that require registration, the booking URL must be added under `BookingUrl`. For NOI events, the `Event Urls` must be provided.

#### Contact
Information about the contact person.

#### Organizer details
Information about the organizing company.<br>
Make sure to add the _Organizer_ information while in the English section.

#### Additional properties
Space for special properties.
- Age Restrictions (Age from/Age to): <br>Select _Eurac Noi data properties_, click on the link and insert the age restrictions in the _Typical Age Range From_ and _Typical Age Range To_ Fields

#### Location
For events NOT taking place at NOI or Eurac, the following fields are mandatory:
- Region
- Tourism Association
- Municipality
- District

#### GPS
For events NOT taking place at NOI or Eurac, it is mandatory to set the `GPS Point` on the map where the event is taking place.

#### Tags
Tags can be added. 

#### License
Details about the event license.

## Event Dates management
To add a room, first navigate to the *Event Details* section. Then click the *Add new venue* bottom.<br>
![Add new venue](https://raw.githubusercontent.com/LucaBarbolini/Noi-tech-park-databrowser-event-guide-images/main/Add-new-venue.png)<br>
Here, you must choose one of the four available venues:<br>
![Venues](https://raw.githubusercontent.com/LucaBarbolini/Noi-tech-park-databrowser-event-guide-images/main/Venues.png)<br>
To add information and rooms, click the *Add new item* buttom.<br>
![Add new item](https://raw.githubusercontent.com/LucaBarbolini/Noi-tech-park-databrowser-event-guide-images/main/Add-new-item.png)<br>
You can now enter the room details. All fields are mandatory. <br>Pay particular attention when entering the event time period: `Begin < End`.<br>
![Event Dates with Additional Information](https://raw.githubusercontent.com/LucaBarbolini/Noi-tech-park-databrowser-event-guide-images/main/Event-Dates-with-Additional-Information.png)<br>
To add a new room click, click the *Add new* bottom.<br>
![Add new](https://raw.githubusercontent.com/LucaBarbolini/Noi-tech-park-databrowser-event-guide-images/main/Add-new.png)<br>
Here, you can choose from the available rooms for the selected venue.
Note: Changing the venue will remove any previously selected rooms.<br>
![Rooms](https://raw.githubusercontent.com/LucaBarbolini/Noi-tech-park-databrowser-event-guide-images/main/Rooms.png)<br>
If some rooms are missing, for NOI and NOI Bruneck it is possible to add a new room using the following endpoints:
- [NOI](https://databrowser.opendatahub.testingmachine.eu/dataset/detail/tourism/v1/Venue/urn:venue:noi:6b3f0a14-3c5b-5d09-81f3-3ebe5b7885ea?searchfilter=NOI Techpark#room-management)
- [NOI Bruneck](https://databrowser.opendatahub.testingmachine.eu/dataset/detail/tourism/v1/Venue/urn:venue:noibruneck:aa571d89-36c1-50fa-9400-7f15b1ae814b?searchfilter=noi bruneck#room-management)
- [Eurac](https://databrowser.opendatahub.testingmachine.eu/dataset/detail/tourism/v1/Venue/urn:venue:eurac:df155f71-5cea-5a29-9ebc-213fad6ac1eb?searchfilter=eurac#room-management)
- [Other](https://databrowser.opendatahub.testingmachine.eu/dataset/detail/tourism/v1/Venue/urn:venue:out:f917939b-ddca-506a-a8fa-944d5bda39b1?searchfilter=other#room-management)

### One day events
Events that extend over a maximum of one day are entered with start and end dates and thus visualized on all channels. If the total time of an event, including set-up and dismantling work, differs from the official times of the event, e.g. starts an hour earlier and ends half an hour later, then a separate room must be booked for this with the corresponding time and *Active* should be set as false. *Active=false* means that the room is booked internally in the system, but is not displayed as booked on the channels.

### Multiple day events
Events that extend over several days can be entered for several days, e.g. from 1.11.-3.11. from 9.00-16.00 hrs. In the details, however, a separate room must then be created for each day.<br>
For example:<br>
Day 1 - room booking 1.11. from 9.00-17.00; <br>
Day 2 - room booking 2.11. from 9.00-17.00; <br>
Day 3 - room booking 3.11. from 10.00-16.00. <br>
This guarantees that participants will find the exact times for each day of the event. <br>
The today.noi.bz.it channel displays events based on rooms, while the website and app display events based on events. If an event takes place over several days, only the date from to is displayed in the event tile on the website and app, while the detailed view lists the individual days including the respective start and end times (here, the times of the rooms are used for display, excluding those with *Active=false*, just as on today.noi.bz.it).