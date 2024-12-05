# October

## Meeting 1 - 03 Oct 2024

* Talked about scope of project
* Decided to complete survey to see how students are currently finding timetable site
![image](https://github.com/user-attachments/assets/bf4ffdc4-9733-42b6-8c40-37816f5fe913)
![image](https://github.com/user-attachments/assets/dcb5990f-e21c-4b2a-a93b-8ed8b8722ffb)
![image](https://github.com/user-attachments/assets/695e1f66-40aa-4d52-b9bc-97a83fa1c321)

## Meeting 2 - 11 Oct 2024

- Properly write up findings and reflection of survey
- Future research ideas
    - Research other app/”competitors”
    - Look at research liturature
- Need to talk w/ Colm to get access to AWS
- 📌 Get ERD diagram uploaded to Notion
- 📌 Update architecture diagram
- ❓ Do we all have access to the timeline spreadsheet?
- Mobile/Kiosk Wireframes
    - Need to get 3rd party info
    - Expand details of timetable items (make app more accessible for people with sight difficulties)
    - Colour code subjects/modules
    - 📌 Get wireframes into Notion

## Meeting 3 - 17 Oct 2024

- Recapped weeks work
- MSCW
    - Must have, Should have, Could have, Won't have
- Possible features
    - Include pics of room w/ room description
    - List of facilities in rooms
- Timetable Generation
    - Have actual timetable of manipulation that encapsulates all
    - Store student, room and lecturer timetables separately (treat like cache)
- Research other timetables and how they work
- Timetabling is considered a "Hard" or "NP" problem
    - Look at how others have solved issue
- Papers of note:
    - https://ieeexplore.ieee.org/document/8393102
    - https://www.unitime.org/papers/patat07.pdf
- Going forward
    - Modeling data
         - What is a timetable really? What is a class?
         - Create a team dictionary of terms
![PXL_20241017_144237310](https://github.com/user-attachments/assets/cee93309-3b7a-4507-addc-5d6b70bb2c98)

## Meeting 4 - 24 Oct 2024

- Application Demo
    - Be able to expand timetable/zoom in/narrow down info provided
    - Horizontal view?
    - Look at other apps
    - Be able to change timetable views (1 day/working week/whole week)
- Analyse current timetable is so slow
    - Take video of current timetable jic it changes
- TODO: Talk to Keith about timetables
- [iCAL](https://calendargeek.com/a-deep-dive-into-ical-understanding-the-format-and-its-benefits)
    - Lets calendars between different OS and calendar applications
    - [Official Site](https://icalendar.org)
    - [Specification](https://datatracker.ietf.org/doc/html/rfc5545#autoid-50)
- TODO: Create communication and conflict charter
- Tasks for Halloween Break
    - Sam:     ✨Beautify✨ front-end (Adding more views, moving away from hardcoded data, fit timetable onto one page)
    - Alison:  ~~Authentication Pages (Sign Up/Login/Forgot Password)~~ Admin dashboard, research timetables
    - Tristan: Mongo related lambdas
    - Ronan:   Finish porting database
- Discussed variables that will be passed to the front end
- Data to hold => room no, lecture, class groups, start time, end time

***

# November

## Meeting 5 - 07 Nov 2024

- New Timetable
    - How does this affect us?
    - We have documented evidence of 
- ❗ MESSAGE KEITH AND MEAVE KELLY
    - Meeting w/ meave will more than likely be on teams bc she works mainly on remote
- IcAL Could be embedded with outlook
    - ICS file
![image](https://github.com/user-attachments/assets/31838b15-1514-41c2-8b27-b0366dd8f3d5)
![image](https://github.com/user-attachments/assets/e38a10e7-2601-4d46-9e10-3a4ee2017932)

## Meeting 6 - 14 Nov 2024
- Pre Meeting Prep
![image](https://github.com/user-attachments/assets/0122b1ba-b75f-4b98-a843-7f989897516a)
- Admin Dashboard
    - Improve UI (Hover effect/select effect)
    - Justification for using fullcalendar.js (why this library and not x, how did you discover it)
    - Add more details about class to calendar (lecturer name/class location/facilities)
    - How will we handle clashes? Lecturer/students/room double booked
- Main View
    - Add 1 day view
- Talk with access office
    - Could inform how to adjust timetable to account for people w/ disabilities (time keeping/visual??/autism)
- ❗ MESSAGE KEITH A/ TIMETABLE
- Lambda
    - ❗ ALISON NEEDS TO TALK TO TRISTAN ABOUT SHAPE OF TIMETABLE DATA
    - Discussed shape:
```
{
    _id: event.id,
    name: event.name, // Convert to ModuleName?
    code: event.code // Convert to ModuleCode?
    id: event.id // Program ID
    // Potential fields
    // Day of week
    // Time
    // Week number
    // Location
    // Lecture
}
```
    - 
- Things to think about during demo
    - For demo be aware of what code is "ours" vs what have we taken from libraries
    - Not going to take time zones into account because x, y, z...
    - ❗ LOOK AT ICAL
## Meeting 7 - 21 Nov 2024
### Meeting with Maeve and Keith
- Discussed what Maeve talked about
- Informative on DB model
> ⚠️ Message Marcus
> Might get more info about new timetable development
### Database
- Need to decide relational or Mongo
- Lead by Tristan
- Research querying in Mongo
- Do up relationship diagram
### Architecture Diagram
> ⚠️ Need to re-do architecture diagram
>  - Should focus on deployment
>  - Remove GitHub from it
## Meeting 8 - 28 Nov 2024
- Showed progress made over week
> ⚠️ Move from local data to file stored on internet. Small HTTP GET and POST 
### Presentation
- Introduction
    - Who are we?
        - See people/talking heads
    - Why a timetable/why this project
- Main Content
    - Requirements  (and their gathering)
    - Domain knowledge (interviews, competitors, hard problem)
    - technical (why use x, y, z)
- Conclusion
    - problems encountered
    - future plans
### Architecture Diagram
> ⚠️ Update architecture diagram
> - Don’t include S3 buckets unless data is coming from them (currently they are displaying deployment so unnecessary)
> - 3-Tier architecture
- Use diagram in presentation
- Can talk about how it looks now vs how it’ll look in the future
### Misc.
- Discussed current lambda functions