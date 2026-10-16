The first thing to do is to go on the data browser:

To be able to edit events and add records, you will have to login first.

![Login to Data Browser](https://github.com/user-attachments/assets/2f5fd30d-dcce-47f8-b50c-8edc77d83009)

To add a record, you can click the _Add a Record_ button on the top right. 

![Add Record](https://github.com/user-attachments/assets/c8aaef24-93b1-4e68-91a0-55679f9022a6)

You can also edit an existing record by clicking the _Actions_ button, then the _Edit_ button.

![Edit Record](https://github.com/user-attachments/assets/1ad59418-5ca2-4f17-a370-57e9fca03708)

<!-- ![image](https://user-images.githubusercontent.com/101118017/205593258-9d809208-a930-416c-9324-632aef9a2de8.png)
![image](https://user-images.githubusercontent.com/101118017/205593295-35839a0e-d1a0-4df6-b2b7-82dba051af5a.png) -->

## Creating or Editing a record
After clicking on the add records button this page will open.

![add a record page](https://github.com/user-attachments/assets/983b5038-da2a-426d-8b02-0b448753a8fc)

## Sections Overview
The left menu of the form lists all sections. 
- **Main data**: source, shortname, main image, active flag, publisher
- **Text information**: title and description of the event
- **Additional Information**: extra descriptive information about the event
- **Images**: the first image uploaded becomes the main image. It must be a landscape JPG or PNG, exactly 1170 x 780 px and no larger than 4 MB.
- **Event Details**: venue, rooms and event dates
- **Event Properties**: booking URL for events with registrations
- **Contact**: contact person for the event
- **Organizer**: organizing company
- **Additional properties**: space for special properties
- **Location**: location information for the event
- **GPS**: coordinates, mainly needed when you create a new venue
- **Tags**: tags for the event
- **Videos**: video for the event
- **Files**: additional files related to the event
- **License**: license details for the event
- **Mapping**: a table of keys and key-value pairs. You can leave it empty
- **Other**: contains various IDs, Area ID, deprecated and Event Topics
- **Update History**: history of changes to the record

## Mandatory Fields

- **Main data**
  - **Source**: the source from which the data is obtained
  - **Shortname**: the title of the event
  - **Main Image**: at least one image meeting the requirements 
  - **Active**: set to true
  - **Published on**: the target platform where the event is displayed
- **Text information**
  - **Title**: title of the event (must be the same as the shortname)
  - **Base Text**: description of the event
- **Event Details**
  - **Event Venue**: the venue where the event takes place. Select the venue where the event takes place. If the event is not available, create a venue in the Venue dataset as shown below. Everything up to this point can be saved by clicking _Save changes_.

![event details](https://github.com/user-attachments/assets/a8220b76-a2b1-429e-9424-ee81d1a65967)

Please note that account permissions are limited based on the **Source** and the **Event Venue** you are authorised to use for your events. Check your access rights before creating an event.

## Creating a new venue
Open the dataset dropdown at the top left, search for "venue" and select it

![Venue](https://github.com/user-attachments/assets/75a23f94-6531-499b-b86d-4c9f51eac0d6)

Click "Add a record"

![Add a record - venue](https://github.com/user-attachments/assets/d93062e2-9fc3-47bc-b878-31acd4731092)

A form similar to the event form opens. Fill in the following fields.

![Venue details](https://github.com/user-attachments/assets/4e4adc3a-114e-45a1-9640-ff1a23f93f35)

**Mandatory fields**

- **Main data**
   - **Shortname**: name of the venue where the event takes place
   - **Active**: set to true
   - **Source**: the source the venue is associated with 
- **Text information**
   - **Title**: same as the shortname
   - **Base Text**: description of the venue
- **GPS**

**Optional**

- **Images**: select "Images" in the left menu to add an image of the venue, if you have one available.

## Rooms and time management
To add a room you should ensure you have selected a source in the main data section, then navigate to the event detail section, and then click on the last button and the table with the rooms will show.
![SS_4_Room_Mangement](https://user-images.githubusercontent.com/101118017/223693449-d92b7b73-8751-45d5-a523-6e2eb035be8c.png)

After, to actually add information and rooms you will have to click on the button with the pen.
![SS_5](https://user-images.githubusercontent.com/101118017/223693744-0deda6de-10a6-486e-9079-7fdf8d8fadfa.png)

Finally, the view for adding the info for the room will open.
![SS_6](https://user-images.githubusercontent.com/101118017/223694329-2c024047-f1d5-49b4-a891-a066b2cb018e.png)

> Particular attention is paid when entering the time period of an event.

### One day events

Events that extend over a maximum of one day are entered with start and end dates and thus visualized on all channels. If the total time of an event, including set-up and dismantling work, differs from the official times of the event, e.g. starts an hour earlier and ends half an hour later, then a separate room must be booked for this with the corresponding time and a comment "x". Comment "x" means that the room is booked internally in the system, but is not displayed as booked on the channels.

### Multiple day events

Events that extend over several days can be entered for several days, e.g. from 1.11.-3.11. from 9.00-16.00 hrs. In the details, however, a separate room must then be created for each day.<br>
For example:<br>
Day 1 - room booking 1.11. from 9.00-17.00; <br>
Day 2 - room booking 2.11. from 9.00-17.00; <br>
Day 3 - room booking 3.11. from 10.00-16.00. <br>
This guarantees that participants will find the exact times for each day of the event. <br>
The today.noi.bz.it channel displays events based on rooms, while the website and app display events based on events. If an event takes place over several days, only the date from to is displayed in the event tile on the website and app, while the detailed view lists the individual days including the respective start and end times (here, the times of the rooms are used for display, excluding those with comment "x", just as on today.noi.bz.it).