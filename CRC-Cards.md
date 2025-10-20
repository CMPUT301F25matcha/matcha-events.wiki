## Entrant
| Responsibilities | Collaborators |
|----------|----------|
|- Join and leave waiting lists for events<br>- View and filter available events based on interest and availability<br>- Accept/decline event invitations<br>- Receive notifications<br>- Manage notifications preferences |- Event<br>- WaitingList<br>- Notification<br>- Profile<br>- FirebaseManager |

## Organizer
| Responsibilities | Collaborators |
|----------|----------|
|- Create events and their details (description, QR code, registration period)<br>- Upload and update event poster<br>- View waitlisted entrants<br>- Optionally limit number of entrants for waiting list<br>- Initiate lottery draws<br>- Send notifications to entrants<br>- Cancel entrants<br>- View entrant list (those who were chosen, cancelled, enrolled, declined)<br>- Set geolocation requirements (on/off)<br>- Export final entrant list in CSV format|- Event<br>- Entrant<br>- WaitingList<br>- LotterySystem<br>- Notification<br>- QRCodeGenerator<br>- GeolocationService<br>- FirebaseManager |

## Administrator
| Responsibilities | Collaborators |
|----------|----------|
|- Have removal permissions (of events, profiles, images and organizers)<br>- Have browsing permissions (of events, profiles, images)<br>- Review notification logs|- Profile<br>- Event<br>- Organizer<br>- Notification<br>- FirebaseManager|

## Profile
| Responsibilities | Collaborators |
|----------|----------|
|- Store information about the user (name, email, optional phone number)<br>- Maintain device-identity<br>- Allow profile updates and deletion<br>- Track event history (waitlisted, selected/not selected, accepted/declined)|- Entrant<br>- Event<br>- DeviceIdentifier<br>- FirebaseManager |

## Event
| Responsibilities | Collaborators |
|----------|----------|
|- Store event details (name, description, time, place, capacity, cost, poster, organizer)<br>- Track registration period<br>- Manage event state (open/closed)<br>- Generate unique identifier to link to QR code<br>- Track geolocation requirement |- Organizer<br>- WaitingList<br>- QRCodeGenerator<br>- LotterySystem<br>- FirebaseManager |

## WaitingList
| Responsibilities | Collaborators |
|----------|----------|
|- Store list of entrants interested in joining a particular event<br>- Provide data for selection in lottery<br>- Support joining, leaving and capacity<br>- Track status of entrant (waiting, selected, waitlisted, declined, cancelled)<br>- Track geolocation of entrants |- Event<br>- Entrant<br>- LotterySystem<br>- GeolocationService<br>- Organizer<br>- FirebaseManager |

## LotterySystem
| Responsibilities | Collaborators |
|----------|----------|
|- Randomly select specified number of entrants from waitlist for a particular event<br>- Track lottery results<br>- Handle replacement draws if a selected entrant declines/is cancelled<br>- Notify selected/unselected entrants |- Event<br>- WaitingList<br>- Notification<br>- FirebaseManager |

## Notification
| Responsibilities | Collaborators |
|----------|----------|
|- Send notifications to entrants upon lottery win/loss<br>- Send notification from organizer to entrants (those on waiting list, selected, or cancelled)<br>- Respect notification preferences of entrant<br>- Log sent notifications |- Entrant<br>- Organizer<br>- Administrator<br>- LotterySystem<br>- FirebaseManager |

## QRCodeGenerator
| Responsibilities | Collaborators |
|----------|----------|
|- Generate a unique promotional QR code for each event<br>- Encode event identifier that is able to be scanned<br>- Decode scanned QR code to reveal event information |- Event<br>- FirebaseManager |

## GeolocationService
| Responsibilities | Collaborators |
|----------|----------|
|- Capture device location when entrants join waiting list for an event<br>- Store location associated with entrant and event<br>- Provide location data for map visuals<br>- Verify location is available when geolocation required |- WaitingList<br>- Organizer<br>- Entrant<br>- FirebaseManager |

## FirebaseManager
| Responsibilities | Collaborators |
|----------|----------|
|- Establish connection with Firebase<br>- Support queries<br>- Store and retrieve all app data, such as events, waiting lists and entrants<br>- Store images and notification logs |- Event<br>- Organizer<br>- Administrator<br>- Notification<br>- WaitingList |

## CVSExporter
| Responsibilities | Collaborators |
|----------|----------|
|- Form final attendee list data as CSV<br>- Create downloadable CSV file |- Organizer<br>- Event<br>- WaitingList |

## DeviceIdentifer
| Responsibilities | Collaborators |
|----------|----------|
|- Generate a unique device-based identifier for authentication<br>- Store and retrieve device ID<br>- Associate device ID with entrant profile |- Entrant<br>- Profile<br>- FirebaseManager |
