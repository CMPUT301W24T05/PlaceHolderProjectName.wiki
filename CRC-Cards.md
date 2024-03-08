Activities
=============

### MainActivity
| Responsibilities                                       | Collaborators |
|--------------------------------------------------------|---------------|
| Displays the users’ homepage                           | ProfileTable  |
| Points them to pages that create, view or join an event | EventTable   |
| Points them to notification page                        | NotifActivity|
| Points them to edit profile page | PlaceholderApp |
| Represents the main UI of the app |----------|

### EventActivity
| Responsibility | Collaborator|
|----------|----------|
|Displays Event|Event|
|Points them to fragments that edit the event|EventTable|
|View milestones|Milestone|

### AdminHomeActivity
| Responsibility | Collaborator|
|----------|----------|
|Display button to browse events|Administrator|
|Display button to browse profiles|Image|
|Display Button to browse images |ImageTable|
|Displays button to delete events|Profile|
|Displays button to delete images|ProfileTable|
|Points to its corresponding pages|Event / EventTable|

### InitialSetupActivity
| Responsibility | Collaborator|
|----------|----------|
| Creates a user profile with the provided name as part of the application's onboarding process | DeviceIDManager |
| Associates profile with the device's unique ID | PlaceholderApp |


### OrganizerActivity
| Responsibility | Collaborator|
|----------|----------|
|Handle updates to event details|Organizer|
|Display QR codes|Attendee|
|Display map to view check-in locations of attendees|ProfileTable|
|Display the event management page|ImageTable|
||Profile|
||Image|
||QR code|

### AttendeeActivity
| Responsibility | Collaborator|
|----------|----------|
|Display the attendees page|Attendee|
|Display the event poster and event details|Announcement|
|Allow attendee to swipe left / right to view different fragments|EventTable|
|Displays announcements and notifications|Event|
|Display the profiel button for attendee to edit their profile|ProfileTable|
||Profile|
||Back Button|




User Classes
=============


### Organizer
| Responsibility | Collaborator|
|----------|----------|
|  Represent Organizer | QRcode|
|  Has a profile | Attendee|
|  Generate a QR code (Either for checkin or poster)| Administrator|
|  Sees a map where attendees are checking in from | Event Poster|
|  View a list of attendees who checked in at the event|Map|
|  Send notifications to attendees through the app| Profile|
|  Upload an event poster |  |

### Attendee
| Responsibility | Collaborator|
|----------|----------|
| Check into Event |QRcode |
| Has a profile | Profile|
| Edit the profile| Profile|
| Receive Notifications| Notifications|
| View event details | Event|
| View Event announcements |Announcement |

### Administrator
| Responsibility | Collaborator|
|----------|----------|
| Has a profile | Event poster |
| Delete event Poster | Event|
| Browse event poster| Profile|
| Delete profile| |
| Browse profile| |
| Browse event| |
| Delete event| |

Functionality Classes
======================


### Event
| Responsibility | Collaborator|
|----------|----------|
| Represent Event | Organizer|
| Contains event information| Attendee|
| Contains event poster| Event poster |
| Created by the organizer| QR code |
| Attended by the attendee| |
| Links to a QR code | |
| Generate poster | |
| This is the model class for EventTable | |

### event_info_view_and_signup
| Responsibility | Collaborator|
|----------|----------|
| Present detailed information about an event | Event |
| Provide an interface for user signup |----------|

### Image
| Responsibilities                            | Collaborators  |
|---------------------------------------------|----------------|
| Can be uploaded by a user             | User           |
| Contains the image and image hashcode from DB | Profile, Event |
| This is the model class for ImageTable                           | ImageTable     |

### BaseImageHandler
| Responsibility | Collaborator|
|----------|----------|
| Handles removing, uploading and retrieving images from firebase storage |----------|

### EventPosterImageHAndler
| Responsibility | Collaborator|
|----------|----------|
| Extends BaseImageHandler specifically for event posters | BaseImageHandler |

### ProfileImageHandler
| Responsibility | Collaborator|
|----------|----------|
| Extends BaseImageHandler specifically for profile images | BaseImageHandler |

### DeviceIdManager
| Responsibility | Collaborator|
|----------|----------|
| Manages the unique device Id |----------|

### DocumentSerializable
| Responsibility | Collaborator|
|----------|----------|
| Converts objects to and from firebase documents |----------|




### UserNotification
| Responsibility | Collaborator|
|----------|----------|
|Can be created by an organizer| Organizer|
| Can be sent to the attendee| Attendee |
| Can be sent to the organizer| Administrator |
| Can contain the announcement | Milestone |
| Can contain milestone | Announcement |
| Can contain any text | |

### System Startup
| Responsibility | Collaborator|
|----------|----------|
|Generate Profile on first startup and send to database|DatabaseManager|
| | Profile |

### Milestone
| Responsibility | Collaborator|
|----------|----------|
| Represent Milestone | Organizer |
| Sent as a notification to the organizer | Notification|


### Announcement
| Responsibility | Collaborator|
|----------|----------|
| Created by the organizer| Notification |
| Sends as a notification to the attendee| attendee|
| | Organizer |

QR Codes
======================

### QRcode
| Responsibility | Collaborator|
|----------|----------|
| Generated by an organizer when creating an event| Organizer|
| Scanned by an attendee| attendee|
| Represents QR Code for an Event |----------|


### QRCodeManager
| Responsibility | Collaborator |
|----------|----------|
| Handles the generation of QR Codes | QRCode |
| Handles the differentiation between a check-in code and an event info code | 
| Facilitates event joining ||

### QRCodeScanner
| Responsibility | Collaborator |
|----------|----------|
| Scans QR Codes using camera | QRCodeManager |
| Obtains permission requests to use camera | PlaceholderApp |
| Provides feedback to the user on successful scans | Profile |
| Directs to event info page or sign up page when info QR code is scanned | QRCodeType |

### QRCodeType
|----------|----------|
| Represents the type of qr code being used |----------|

Databases
=========

### DatabaseManager
| Responsibility | Collaborator|
|----------|----------|
|Stores database capabilities |ProfileTable|
|Assists with uploading/downloading data|EventTable|
|Manages the firebase connection/authentication|ImageTable|

### ProfileTable
| Responsibility | Collaborator|
|----------|----------|
|Responsible for storing a users profile information |Profile|
|Stores the user's profile doc ID as a hashcode|DatabaseManager|
|Stores user's profile picture (points to a doc in ImageTable)|ImageTable|
|Stores user's Homepage, ContactInfo as strings||
|Stores a bool which checks if user is admin||
|Stores a list of which event the user created (for organizer permissions)||
|Stores the Users notifications||
|Stores which events the user is interested in attending | |

### EventTable
| Responsibility | Collaborator|
|----------|----------|
|Responsible for storing event information|Event|
|Stores the event's hashcode ID|DatabaseManager|
|Stores all events (with ID as prior mentioned hashcode)||
|Stores Event description||
|Stores event location||
|Stores event time/date||
|Stores announcements||
|Stores milestones | |
|Stores event posters (points to the image in the ImageTable) ||
|Contains a list of profile hashes of everyone who checked into the event||

### ImageTable
| Responsibility | Collaborator|
|----------|----------|
|Pictures are stored with a generated hashcode as ID|DatabaseManager|
|ProfileTable and EventTable point towards the image hashes||



Profile
=========

### Profile
| Responsibility | Collaborator|
|----------|----------|
|Keeps track of events that have been joined|UserNotification|
|Holds and manages user profile info|Events|
|Facilitates joining events|----------|
|Keeps track of events that have been organized|----------|
|Keeps track of and manages user notifications|----------|

### ProfileEditActivity
| Responsibility | Collaborator|
|----------|----------|
|Edit user profile info|Profile|
|Lets Admins access Admin tab|----------|

### PlaceholderApp
| Responsibility | Collaborator|
|----------|----------|
| provide a centralized location for managing global application state | Profile |
| initializes and holds references to various handlers and tables necessary for the app's operation | EventPosterImageHandler |
|----------| ProfileImageHandler |
|----------| ProfileTable |
|----------| EventTable |
|----------| DeviceIDManager |
|----------| Event |

### LoadingScreenActivity
| Responsibility | Collaborator|
|----------|----------|
| Displayed during the startup of the application | PlaceholderApp |
| Determines whether a user profile exists for the current device | Events |
| Directs to the home page if profile exists|----------|
| Prompts user to create a new profile if they don't already have one |----------|










