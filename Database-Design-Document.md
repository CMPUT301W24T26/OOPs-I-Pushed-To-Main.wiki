Note: There may be some missing fields, add as necessary and update this document.

## Example:
### Collection (Document Name):
General notes (optional)
* Field - explanation (optional)

## Definitions
### UID:
* Unique Identifier: A key for uniquely idenifying this page

## Database
### Events (Event UID "EVNT-##########"):
* title
* startDateTime
* endDateTime
* details
* posters - image UID
* announcement UIDs
* user UID - who the event was created by
* statistics - other event details (check in locations, etc. Will probably be multiple fields)
* event alerts - notifications for the organizer
* past notifications??

### Users (User UID "USER-###########"):
* name
* nickname
* birthday
* address
* homepage
* profile picture
* phone number
* email
* event UID - checked in events
* announcements - announcements sent to the user
* preferences/settings? - maybe store on device?
* profile type (attendee, organizer, admin)
* device identifiers - used for profile persistence

### QR Codes (QR Code UID "QRCD-##########"):
* qr code image - image UID
* qr code text - a string corresponding to the value of the qr code
* attached event/user - user is for device profile switching (optional)

### Annoucements (Annoucement UID"ANMT-##########"):
Need to show these to the user if they miss them. Firebase automatically sends notifications when created
* title: annoucement title (String)
* body: annoucement body (String)
* imageId: announcment image - image UID (String)
* eventId: linked event - event UID (String)

### Images (Image UID "IMGE-##########"):
Makes it easier to show a list of all images
* linked item - annoucement, event, user, etc
* type - poster, qr code, profile
* image - need to use a default format (probably bitmap)


## Notes:
* Can store list of attendees in an event or list of events attended by an attendee
* Found there was no need for a seperate admin and organizer collection, they would only have 1 field linking to their attendee profile
* Use whatever way is best to generate the unique identifiers