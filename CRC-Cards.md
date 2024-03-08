Activities
=============

### LoadingScreenActivity
| Responsibility | Collaborator|
|----------|----------|
| Displayed during the startup of the application | PlaceholderApp |
| Determines whether a user profile exists for the current device | Events |
| Directs to the home page if profile exists||
| Prompts user to create a new profile if they don't already have one ||

### MainActivity
| Responsibilities                                       | Collaborators |
|--------------------------------------------------------|---------------|
| Displays the users’ homepage                           | ProfileTable  |
| Points them to pages that create, view or join an event | EventTable   |
| Points them to notification page                        | NotificationsFragment |
| Points them to edit profile page | PlaceholderApp |
| Represents the main UI of the app ||

### EventActivity
| Responsibility | Collaborator|
|----------|----------|
|Displays Event|Event|
|Points them to fragments that edit the event|EventTable|
|View milestones|Milestone|

### event_info_view_and_signup
| Responsibility | Collaborator|
|----------|----------|
| Present detailed information about an event | Event |
| Provide an interface for user signup ||

### AdminHomeActivity
| Responsibility | Collaborator|
|----------|----------|
|Display button to browse profiles|Image|
|Display Button to browse images |ImageTable|
|Displays button to delete events|Profile|
|Displays button to delete images|ProfileTable|
|Points to its corresponding pages|Event / EventTable|
|Display button to browse events||

### InitialSetupActivity
| Responsibility | Collaborator|
|----------|----------|
| Creates a user profile with the provided name as part of the application's onboarding process | DeviceIDManager |
| Associates profile with the device's unique ID | PlaceholderApp |

### ProfileEditActivity
| Responsibility | Collaborator|
|----------|----------|
|Edit user profile info|Profile|
|Lets Admins access Admin tab||

### EnterEventDetailsActivity 
| Responsibility | Collaborator|
|----------|----------|
| Facilitates entering event details for a new event| PlaceholderApp |
| Adds new event to database | Event |

### EventSignUpActivity 
| Responsibility | Collaborator|
|----------|----------|
| Facilitates signing up for an event| PlaceholderApp |
| Displays event details | Event |
|| Profile |

### GenerateInfoCheckinActivity 
| Responsibility | Collaborator|
|----------|----------|
| Generates new qr codes for the event | QR Code |
| Allows the user to import an existing qr code| Event |
| Exports the qr codes to users device| PlaceHolderApp |

### UploadPosterActivity 
| Responsibility | Collaborator|
|----------|----------|
| Allows user to upload a poster for their event they have selected from their device| Event |
|| PlaceHolderApp |

### ViewEventDetailsActivity
| Responsibility | Collaborator|
|----------|----------|
| Allows the users to view the event details after scanning the qr code | Event |
|| PlaceholderApp |

### ViewQRCodesActivity 
| Responsibility | Collaborator|
|----------|----------|
| Allows the organizer to view their event's qr codes| Event |
| Allows the organizer to share their event's qr codes| Placeholder App |


Functionality Classes
======================


### PlaceholderApp
| Responsibility | Collaborator|
|----------|----------|
| provide a centralized location for managing global application state | Profile |
| initializes and holds references to various handlers and tables necessary for the app's operation | EventPosterImageHandler |
|| ProfileImageHandler |
|| ProfileTable |
|| EventTable |
|| DeviceIDManager |
|| Event |



### Event
| Responsibility | Collaborator|
|----------|----------|
| Represent Event | QRCode|
| Contains event information| Profile |
| Contains event poster||
| Manages event QR codes | |
| Sets poster | |
| This is the model class for EventTable | |
| Checks in attendee into the event ||
| Manages event attendees ||

### Image
| Responsibilities                            | Collaborators  |
|---------------------------------------------|----------------|
| Can be uploaded by a user             | User           |
| Contains the image and image hashcode from DB | Profile, Event |
| This is the model class for ImageTable                           | ImageTable     |

### BaseImageHandler
| Responsibility | Collaborator|
|----------|----------|
| Handles removing, uploading and retrieving images from firebase storage ||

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
| Manages the unique device Id ||

### DocumentSerializable
| Responsibility | Collaborator|
|----------|----------|
| Converts objects to and from firebase documents ||




### UserNotification
| Responsibility | Collaborator|
|----------|----------|
|Can be created by an organizer||
| Can be sent to the attendee||
| Can be sent to the organizer||
| Can contain the announcement | Milestone |
| Can contain milestone | Announcement |
| Can contain any text | |


### NotificationsFragment
| Responsibility | Collaborator|
|----------|----------|
| Displays a list of all notifications for the user | User Notifications |

### System Startup
| Responsibility | Collaborator|
|----------|----------|
|Generate Profile on first startup and send to database|DatabaseManager|
| | Profile |

### Milestone
| Responsibility | Collaborator|
|----------|----------|
| Represent Milestone | UserNotification |
| Sent as a notification to the organizer |  |


### Announcement
| Responsibility | Collaborator|
|----------|----------|
| Created by the organizer| Notification |
| Sends as a notification to the attendee| attendee|
| | Organizer |

### Profile
| Responsibility | Collaborator|
|----------|----------|
|Keeps track of events that have been joined|UserNotification|
|Holds and manages user profile info|Events|
|Facilitates joining events||
|Keeps track of events that have been organized||
|Keeps track of and manages user notifications||

QR Codes
======================

### QRcode
| Responsibility | Collaborator|
|----------|----------|
| Represents QR Code for an Event | Event |
| Facilitates getting all data associated with the qr code ||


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
| Responsibility | Collaborator |
|----------|----------|
| Represents the type of qr code being used ||

Databases
=========

### DatabaseManager
| Responsibility | Collaborator|
|----------|----------|
|Stores database capabilities |ProfileTable|
|Assists with uploading/downloading data|EventTable|
|Manages the firebase connection/authentication|ImageTable|

### Table
| Responsibility | Collaborator|
|----------|----------|
| Represents a table in the database ||
| Facilitates fetching and pushing documents from the table ||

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


UI
=========

### DashboardFragment
| Responsibility | Collaborator|
|----------|----------|
| Represents Navigation Dashboard ||

### DashboardViewModel
| Responsibility | Collaborator|
|----------|----------|
| Represents Navigation Dashboard ViewModel | DashboardFragment |

### HomeFragment
| Responsibility | Collaborator|
|----------|----------|
| Represents the Home Page of the user ||

### HomeViewModel
| Responsibility | Collaborator|
|----------|----------|
| Displays the HomeFragment | HomeFragment |

### NotificationaFragment
| Responsibility | Collaborator|
|----------|----------|
| Represents the Notifications Page of the user | User Notifications |

### NotificationsViewModel
| Responsibility | Collaborator|
|----------|----------|
| Displays the NotificationsFragment |NotificationaFragment |













