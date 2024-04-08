```mermaid
classDiagram
direction BT
class AbstractFetcher {
  + AbstractFetcher(PlaceholderApp, Context) 
  # PlaceholderApp app
  # Context context
  # List~DataFetchCallback~ callbacks
  + addCallback(DataFetchCallback) void
  + removeCallback(DataFetchCallback) void
}
class BaseImageHandler {
  + BaseImageHandler() 
  # StorageReference rootStorageRef
  # getImage(String, String, Context, ImageCallback) void
  # removeImage(String, String, Context, ImageDeletionCallback) void
  # getFileMimeType(Uri) String
  # uploadImage(Uri, String, String, String, String, Context) void
  + uriToBitmap(Context, Uri) Bitmap?
}
class Collections {
<<enumeration>>
  - Collections(String, String) 
  +  EVENTS
  +  NOTIFICATIONS
  +  PROFILES
  +  IMAGEDETAILS
  - String id
  - String path
  + getId() String
  + values() Collections[]
  + valueOf(String) Collections
  + getPath() String
}
class DataFetchCallback {
<<Interface>>
  + onProfileFetched(Profile) void
  + onPictureLoaded(Bitmap) void
  + onProfileFetchFailure(Exception) void
  + onNoIdFound() void
  + onEventFetchError(Exception) void
  + onEventFetched(Profile) void
}
class DatabaseManager {
  - DatabaseManager() 
  - DatabaseManager instance
  ~ FirebaseStorage storage
  + FirebaseFirestore db
  + getInstance() DatabaseManager
  + getDb() FirebaseFirestore
  + getStorage() FirebaseStorage
}
class DeviceIDManager {
  + DeviceIDManager(Context) 
  - String DEV_ID_KEY
  - String SHARED_PREFS_FILE_NAME
  - Context context
  + deviceHasIDStored() boolean
  + deleteDeviceID() void
  + getDeviceID() UUID
}
class DocumentCallback~T~ {
<<Interface>>
  + onFailure(Exception) void
  + onSuccess(T) void
}
class DocumentSerializable {
  + DocumentSerializable() 
  + toDocument() Map~String, Object~
  + fromDocument(DocumentSnapshot) void
}
class Event {
  + Event(UUID) 
  + Event(DocumentSnapshot) 
  + Event() 
  + Event(String, String, int) 
  - int maxAttendees
  - ArrayList~String~ registeredUsers
  - UUID eventID
  - Calendar eventDate
  - HashMap~String, HashMap~String, Double~~ attendees
  ~ ArrayList~String~ notifications
  - UUID eventCreator
  - String eventInfo
  - String checkInQR
  - UUID eventPosterID
  - String eventName
  - Long attendeesNum
  - String eventLocation
  - Long registeredUsersNum
  - Bitmap eventPosterBitmap
  - String infoQRCode
  + getMaxAttendees() int
  + setEventInfo(String) void
  + reachMaxCapacity() boolean
  + getMap() HashMap~String, HashMap~String, Double~~
  + setAttendees(HashMap~String, HashMap~String, Double~~) void
  + fromDocument(DocumentSnapshot) void
  + getEventID() UUID
  + getRegisteredUsersNum() Long
  + getNotifications() ArrayList~String~
  + setEventID(UUID) void
  + getEventPosterBitmap() Bitmap
  + setEventLocation(String) void
  + getEventDate() Calendar
  - getUUIDFromDocument(DocumentSnapshot, String) UUID?
  + getAttendees() ArrayList~String~
  + userUnsignup(Profile) void
  + equals(Object) boolean
  + removeAttendee(Profile) void
  + setEventPosterFromUri(Uri, Context) void
  + setEventCreator(UUID) void
  + checkIn(Profile, Double, Double) void
  + getEventName() String
  + setMaxAttendees(int) void
  + addNotification(String) void
  + getRegisteredUsers() ArrayList~String~
  + toDocument() Map~String, Object~
  - getStringValueFromDocument(DocumentSnapshot, String) String
  + getLocation() String
  + setEventPosterBitmap(Bitmap) void
  + setEventName(String) void
  + getNumAttendees() int
  + getEventLocation() String
  + setEventDate(Calendar) void
  + getEventInfo() String
  + getAttendeesNum() Long
  + removeNotification(String) void
  + getCheckInQR() String
  + userSignup(Profile) void
  + getInfoQRCode() String
  + setCheckInQR(String) void
  + getEventPosterID() UUID
  + setInfoQRCode(String) void
  + hasEventPosterBitmap() boolean
  + getEventCreator() UUID
  + hashCode() int
  + userHasSignedUp(Profile) boolean
  + setEventPosterID(UUID) void
}
class EventAdapter {
  + EventAdapter(Context, ArrayList~Event~, adapterType, boolean) 
  + EventAdapter(Context, ArrayList~Event~, adapterType) 
  - OnItemClickListener listener
  - Context context
  - ArrayList~Event~ eventList
  - boolean horizontalLayout
  - SimpleDateFormat DATE_FORMAT
  - adapterType type
  + setListener(OnItemClickListener) void
  + addEvents(ArrayList~Event~) void
  + removeEvents(ArrayList~Event~) void
  + getItemCount() int
  + removeEvent(Event) void
  + deleteAllEvents() void
  + onBindViewHolder(EventCardViewHolder, int) void
  + onCreateViewHolder(ViewGroup, int) EventCardViewHolder
  + setEvents(ArrayList~Event~) void
  + addOrUpdateEvents(ArrayList~Event~) void
}
class EventCardViewHolder {
  + EventCardViewHolder(View) 
  ~ ShapeableImageView posterView
  ~ PlaceholderApp app
  ~ TextView eventDate
  ~ TextView eventLocation
  ~ TextView eventName
  ~ CardView cardView
  + bindView(int) void
  + handlePosterLoad(Event) void
  + handleOnClick(Event) void
  + bindBasicViews(Event) void
}
class EventExploreFragment {
  + EventExploreFragment() 
  - PlaceholderApp app
  - EventAdapter allEventsAdapter
  - SwipeRefreshLayout swipeRefreshLayout
  - RecyclerView allEventsList
  - setupSwipeRefreshLayout(View) void
  - fetchAllEvents() void
  - initializeApp() void
  - setupEventList(View) void
  - displayEvents(ArrayList~Event~) void
  + onItemClick(Event, adapterType) void
  + onCreateView(LayoutInflater, ViewGroup, Bundle) View?
}
class EventFetcher {
  + EventFetcher(PlaceholderApp, Context) 
  - fetchEventData(Profile, List~String~, EventType, AtomicInteger) void
  + fetchAllEvents(Profile) void
  + fetchEventType(Profile, EventType) void
  - fetchEventsOfType(Profile, List~String~, EventType, AtomicInteger) void
}
class EventMenuActivity {
  + EventMenuActivity() 
  ~ Toolbar toolbar
  ~ DrawerLayout drawerLayout
  - int totalProgress
  - TextView textViewEventLocation
  - TextView eventName
  - CardView viewAnnouncments
  - CardView viewQRCodes
  - CardView mileStones
  - Button viewAttendanceButton
  - TextView textViewEventAuthor
  ~ NavigationView navigationView
  - EventTable eventTable
  - CardView signIns
  - CardView viewLocations
  - CircularProgressIndicator circularProgressBar
  ~ Event curEvent
  ~ Intent fromIntent
  ~ ActionBarDrawerToggle toggle
  - CardView editEvent
  - int currentProgress
  - TextView attendeeCount
  - TextView attendeeFraction
  - TextView textViewEventDetails
  - Button buttonBack
  - TextView textViewEventDate
  - ImageView eventPoster
  ~ PlaceholderApp app
  # onCreate(Bundle?) void
  - animateProgress(int, int) void
  - setUpButtons() void
  - setUpPoster(Event) void
  - setUpText() void
}
class EventOrganizedFragment {
  + EventOrganizedFragment() 
  - PlaceholderApp app
  - EventAdapter organizedEventsAdapter
  - EventFetcher eventFetcher
  - ExtendedFloatingActionButton organizeEventButton
  - SwipeRefreshLayout swipeRefreshLayout
  + onResume() void
  + onDestroy() void
  + onItemClick(Event, adapterType) void
  + onCreateView(LayoutInflater, ViewGroup, Bundle) View?
  + onEventFetchError(Exception) void
  + onProfileFetchFailure(Exception) void
  + onNoIdFound() void
  + refreshEventList() void
  + onEventFetched(Profile) void
  + onProfileFetched(Profile) void
  + onPictureLoaded(Bitmap) void
}
class EventPosterImageHandler {
  + EventPosterImageHandler() 
  + uploadPoster(Uri, Event, Context) void
  + getPosterPicture(Event, Context, ImageCallback) void
  + removeEventPoster(Event, Context, ImageDeletionCallback) void
}
class EventTable {
  + EventTable() 
  - Collections COLLECTION
  + fetchAllDocuments(DocumentCallback~ArrayList~Event~~) void
  + getCollectionReference() CollectionReference
  # documentFromSnapshot(DocumentSnapshot) Event
}
class EventType {
<<enumeration>>
  + EventType() 
  +  HOSTED_EVENTS
  +  INTERESTED_EVENTS
  +  JOINED_EVENTS
  + valueOf(String) EventType
  + values() EventType[]
}
class FirebaseMessaging {
  + FirebaseMessaging() 
  + onNewToken(String) void
  + onMessageReceived(RemoteMessage) void
}
class HostedEventCardViewHolder {
  + HostedEventCardViewHolder(View) 
  ~ TextView interested_number
  ~ TextView attended_number
  + bindView(int) void
}
class HttpNotificationHandler {
  + HttpNotificationHandler() 
  + sendNotificationToUser(Notification, String, httpHandlercallback) void
  + sendNotificationTopicToServer(Notification, httpHandlercallback) void
}
class ImageCallback {
<<Interface>>
  + onImageLoaded(Bitmap) void
  + onError(Exception) void
}
class ImageDeletionCallback {
<<Interface>>
  + onImageDeleted() void
  + onError(Exception) void
}
class ImageDetailTable {
  + ImageDetailTable() 
  - String PATHTODETAILS
  - Collections COLLECTION
  - String HIGHESTIDNAME
  + getCollectionReference() CollectionReference
  + deleteImage(ImageDetails, DocumentCallback) void
  # documentFromSnapshot(DocumentSnapshot) ImageDetails
}
class ImageDetails {
  + ImageDetails() 
  + ImageDetails(DocumentSnapshot) 
  + ImageDetails(Uri, String) 
  - String ImagePath
  - Calendar uploadTime
  - String objectID
  - Uri imageUri
  - String id
  - ArrayList~String~ metadata
  + getImageUri() Uri
  + fromDocument(DocumentSnapshot) void
  + getObjectID() String
  + toDocument() Map~String, Object~
  + setImagePath(String) void
  + getMetadata() ArrayList~String~
  + getId() String
  + getImagePath() String
  + getUploadTime() Calendar
  + setImageUri(Uri) void
  + setObjectID(String) void
  + addMetadata(String) void
}
class ImageType {
<<enumeration>>
  + ImageType() 
  +  POSTER
  +  PROFILE
  + values() ImageType[]
  + valueOf(String) ImageType
}
class JoinedEventCardViewHolder {
  + JoinedEventCardViewHolder(View) 
  ~ TextView interested_number
  ~ TextView attending_number
  ~ ImageView attendedIcon
  ~ ImageView interestedIcon
  + bindView(int) void
}
class LoadingScreenActivity {
  + LoadingScreenActivity() 
  - EventFetcher eventFetcher
  ~ ArrayList~Notification~ notifications
  ~ ArrayList~Milestone~ milestones
  - String TAG
  ~ Calendar now
  ~ PlaceholderApp app
  ~ int numAttendees
  ~ int numRegistered
  ~ int capacity
  - ProfileFetcher profileFetcher
  ~ Calendar cal
  # onCreate(Bundle?) void
  + onProfileFetched(Profile) void
  - startMainActivity() void
  - checkMilestones(Event) void
  + onProfileFetchFailure(Exception) void
  - fetchNotifications(Profile) void
  + containsMilestoneType(MilestoneType) boolean
  - getMilestoneByCondition(boolean, MilestoneType, Event) Optional~Milestone~
  + addMilestone(Milestone) void
  + onEventFetchError(Exception) void
  # onDestroy() void
  - setMilestones() void
  + onNoIdFound() void
  - addMilestoneIfPresent(Optional~Milestone~) void
  + onPictureLoaded(Bitmap) void
  + onEventFetched(Profile) void
}
class MainActivity {
  + MainActivity() 
  - PlaceholderApp app
  - ActivityResultLauncher~Intent~ eventInfoSheetLauncher
  - setupBottomNavigationView() void
  # onCreate(Bundle) void
}
class Milestone {
  + Milestone(UUID, UUID, MilestoneType, String) 
  - Calendar expectedDate
  - MilestoneType mType
  - PlaceholderApp app
  - String eventName
  + getMType() MilestoneType
  + setMType(MilestoneType) void
  - generateMessage(MilestoneType, String) String
}
class MilestoneType {
<<enumeration>>
  + MilestoneType() 
  +  FULLCAPACITY
  +  EVENTSTART
  +  HALFWAY
  +  FIRSTATTENDEE
  +  FIRSTSIGNUP
  +  EVENTEND
  + values() MilestoneType[]
  + valueOf(String) MilestoneType
}
class NewHomeFragment {
  + NewHomeFragment() 
  - TextView currentEventsHeader
  - SwipeRefreshLayout swipeRefreshLayout
  - RecyclerView futureEventsView
  - RecyclerView currentEventsView
  - CustomNestedScrollView nestedScrollView
  - PlaceholderApp app
  - EventFetcher eventFetcher
  - TextView futureEventsHeader
  - EventAdapter currentEventsAdapter
  - MaterialToolbar topBar
  - EventAdapter futureEventsAdapter
  - initializeViews(View) void
  - populateLists() void
  + onProfileFetchFailure(Exception) void
  + onNoIdFound() void
  + onProfileFetched(Profile) void
  + onEventFetched(Profile) void
  + onItemClick(Event, adapterType) void
  + onCreateView(LayoutInflater, ViewGroup?, Bundle?) View?
  + onPictureLoaded(Bitmap) void
  + onEventFetchError(Exception) void
}
class Notification {
  + Notification(String, UUID, UUID) 
  + Notification(DocumentSnapshot) 
  + Notification(Map~String, String~) 
  + Notification(Notification) 
  - UUID notificationID
  - Calendar timeCreated
  - UUID creatorID
  - UUID fromEventID
  - boolean isPinned
  - boolean isRead
  - boolean isPush
  - String message
  + setTimeCreated(Calendar) void
  + setFromEventID(UUID) void
  + getTimeCreated() Calendar
  + setPush(boolean) void
  + fromDocument(DocumentSnapshot) void
  + getCreatorID() UUID
  + toDocument() Map~String, Object~
  + isPinned() Boolean
  + getFromEventID() UUID
  + getNotificationID() UUID
  + setCreatorID(UUID) void
  + setRead(boolean) void
  + isPush() boolean
  + setNotificationID(UUID) void
  + setMessage(String) void
  + setPinned(boolean) void
  + getMessage() String
  + isRead() boolean
}
class NotificationTable {
  + NotificationTable() 
  - Collections COLLECTION
  # documentFromSnapshot(DocumentSnapshot) Notification
}
class OnItemClickListener {
<<Interface>>
  + onItemClick(Event, adapterType) void
}
class PlaceholderApp {
  + PlaceholderApp() 
  - EventTable eventTable
  - LocationManager locationManager
  - ImageDetailTable imageDetailTable
  - NotificationTable notificationTable
  - Event cachedEvent
  - Profile userProfile
  - HashMap~UUID, Event~ hostedEvents
  - ArrayList~Notification~ userNotifications
  - EventFetcher eventFetcher
  - DeviceIDManager idManager
  - EventPosterImageHandler posterImageHandler
  - ArrayList~Milestone~ userMilestones
  - ProfileTable profileTable
  - ProfileFetcher profileFetcher
  - Uri picCache
  - ArrayList~holdNotiEvent~ notificationEventHolder
  - ProfileImageHandler profileImageHandler
  - HashMap~UUID, Event~ interestedEvents
  - HashMap~UUID, Event~ joinedEvents
  + getJoinedEvents() HashMap~UUID, Event~
  + setUserNotifications(ArrayList~Notification~) void
  + getNotificationEventHolder() ArrayList~holdNotiEvent~
  + getProfileTable() ProfileTable
  + getNotificationTable() NotificationTable
  + getPicCache() Uri
  + refreshNotifications(appCallback) void
  + getCachedEvent() Event
  + getUserProfile() Profile
  + getProfileImageHandler() ProfileImageHandler
  + getHostedEvents() HashMap~UUID, Event~
  + getEventTable() EventTable
  + setUserProfile(Profile) void
  + getEventFetcher() EventFetcher
  + onCreate() void
  + getIdManager() DeviceIDManager
  + setCachedEvent(Event) void
  + getLocationManager() LocationManager
  + getInterestedEvents() HashMap~UUID, Event~
  + currentProfileExists() boolean
  + getPosterImageHandler() EventPosterImageHandler
  + setNotificationEventHolder(ArrayList~holdNotiEvent~) void
  + getUserMilestones() ArrayList~Milestone~
  + getUserNotifications() ArrayList~Notification~
  + addMilestone(Milestone) void
  + getImageDetailTable() ImageDetailTable
  + getProfileFetcher() ProfileFetcher
  + setPicCache(Uri) void
}
class Profile {
  + Profile(DocumentSnapshot) 
  + Profile() 
  + Profile(String, UUID) 
  - UUID profileID
  - String name
  - List~String~ joinedEvents
  - UUID profilePictureID
  - List~String~ hostedEvents
  - ArrayList~String~ notifications
  - String messagingToken
  - Bitmap profilePictureBitmap
  - String homePage
  - String contactInfo
  - List~String~ interestedEvents
  ~ boolean isAdmin
  + setProfilePictureFromUri(Uri, Context) void
  + setName(String) void
  + fromDocument(DocumentSnapshot) void
  + setContactInfo(String) void
  + setProfilePictureID(UUID) void
  + setAdmin(boolean) void
  + setNotifications(ArrayList~String~) void
  + joinEvent(Event) void
  + setProfilePictureToDefault() void
  + getContactInfo() String
  + hasProfileBitmap() boolean
  + setProfilePictureBitmap(Bitmap) void
  + setProfileID(UUID) void
  + removeNotification(String) void
  + isAdmin() boolean
  + addNotification(String) void
  + getProfileID() UUID
  + hostEvent(Event) void
  + setMessagingToken(String) void
  + getJoinedEvents() List~String~
  + setJoinedEvents(List~String~) void
  + leaveEvent(Event) void
  + getName() String
  + setInterestedEvents(List~String~) void
  + getMessagingToken() String
  + getHomePage() String
  + getInterestedEvents() List~String~
  + getProfilePictureBitmap() Bitmap
  + unHostEvent(Event) void
  + getProfilePictureID() UUID
  + setHomePage(String) void
  + getHostedEvents() List~String~
  + getNotifications() ArrayList~String~
  + removeInterestedEvent(Event) void
  + toDocument() Map~String, Object~
  + addInterestedEvent(Event) void
  + setHostedEvents(List~String~) void
}
class ProfileFetcher {
  + ProfileFetcher(PlaceholderApp, Context) 
  + fetchProfileIfDeviceIdExists() void
  + fetchProfile(UUID) void
  + fetchProfileImage(Profile) void
}
class ProfileImageHandler {
  + ProfileImageHandler() 
  + getProfilePicture(Profile, Context, ImageCallback) void
  + removeProfilePic(Profile, Context, ImageDeletionCallback) void
  + uploadProfilePicture(Uri, Profile, Context) void
}
class ProfileTable {
  + ProfileTable() 
  + Collections COLLECTION
  # documentFromSnapshot(DocumentSnapshot) Profile
  + getCollectionReference() CollectionReference
}
class ProfileViewFragment {
  + ProfileViewFragment() 
  - TextView contact
  - EventAdapter joinedEventsAdapter
  - TextView homepage
  - FloatingActionButton edit
  - PlaceholderApp app
  - SwipeRefreshLayout swipeRefreshLayout
  - Profile profile
  - ProfileFetcher profileFetcher
  - ImageView profilePic
  - TextView name
  - TextView middleSeparator
  - EventFetcher eventFetcher
  - RecyclerView joinedEventsList
  + onCreateView(LayoutInflater, ViewGroup?, Bundle?) View?
  + onEventFetchError(Exception) void
  - setUp() void
  + onProfileFetchFailure(Exception) void
  + onResume() void
  + onItemClick(Event, adapterType) void
  + onEventFetched(Profile) void
  - setProfileUpdate() void
  + onProfileFetched(Profile) void
  - updateEventsToUI(ArrayList~Event~) void
  + onDestroy() void
  - initializeComponents(View) void
  - setupListeners() void
  + onNoIdFound() void
  + onPictureLoaded(Bitmap) void
}
class PushNotificationManager {
  + PushNotificationManager() 
  + FirebaseMessaging fbm
  - PushNotificationManager instance
}
class QRCode {
  + QRCode(Event, String) 
  - UUID eventID
  - QRCodeType type
  - Bitmap bitmap
  - String rawText
  + setType(QRCodeType) void
  + getType() QRCodeType
  + getBitmap() Bitmap
  + getRawText() String
}
class QRCodeManager {
  + QRCodeManager() 
  + generateQRCode(Event, String) QRCode
  + getEventID(String) UUID
  + checkQRcodeType(String) QRCodeType
}
class QRCodeScannerActivity {
  + QRCodeScannerActivity() 
  - PlaceholderApp app
  + String QR_SCANNER_ID_KEY
  + String QRSCANNER_ACTIVITY_EVENTINFO
  ~ CodeScanner mCodeScanner
  + String QRSCANNER_ACTIVITY_CHECKIN
  ~ ActivityResultLauncher~String~ requestPermissionLauncher
  ~ boolean dialogBool
  - handleQRCodeType(QRCodeType, Event) void
  ~ dialogStatus() boolean
  - setupDecodeCallback() void
  ~ initializePermissionLauncher() void
  ~ showPermissionDeniedDialog() void
  ~ checkCurrentPermission() boolean
  - handleQRCodeScan(String) void
  # onCreate(Bundle) void
}
class QRCodeType {
<<enumeration>>
  + QRCodeType() 
  +  ERROR
  +  INFO
  +  CHECK_IN
  + valueOf(String) QRCodeType
  + values() QRCodeType[]
}
class Table~T~ {
  + Table(Collections) 
  # CollectionReference collectionReference
  ~ Collections COLLECTION
  + fetchDocument(String, DocumentCallback~T~) void
  + updateDocument(T, String, DocumentCallback~T~) void
  + pushDocument(T, String, DocumentCallback~T~) void
  + deleteDocument(String, DocumentCallback) void
  # documentFromSnapshot(DocumentSnapshot) T
  + fetchMultipleDocuments(ArrayList~String~, DocumentCallback~ArrayList~T~~) void
  + pushMultipleDocuments(ArrayList~T~, ArrayList~String~, DocumentCallback~ArrayList~T~~) void
}
class UserNotificationAdapter {
  + UserNotificationAdapter(Context, ArrayList~holdNotiEvent~) 
  - Map~Integer, Boolean~ itemExpanded
  - ArrayList~holdNotiEvent~ notiEvents
  - PlaceholderApp app
  - Context context
  + getItemCount() int
  + onCreateViewHolder(ViewGroup, int) UserNotificationHolder
  + updateList(UserNotificationCallback) void
  + onBindViewHolder(UserNotificationHolder, int) void
}
class UserNotificationCallback {
<<Interface>>
  + onError(Exception) void
  + onFinish() void
}
class UserNotificationHolder {
  + UserNotificationHolder(View) 
  ~ TextView eventName
  ~ TextView notificationMessage
  ~ TextView notificationTime
  ~ CardView card
  + bindView(int) void
}
class ViewEventDetailsFragment {
  + ViewEventDetailsFragment() 
  - TextView eventInterestCountView
  - boolean interestedMode
  - TextView eventTitleView
  - TextView eventLocationView
  - ShapeableImageView eventPosterImage
  - ImageView eventOrganizerProfileImage
  - TextView eventDateView
  - TextView eventDescriptionView
  - String LOG_TAG
  - ExtendedFloatingActionButton markInterestedButton
  - TextView eventOrganizerView
  - PlaceholderApp app
  - formatAndDisplayDate(Event) void
  - handleMarkInterestedAction(View, Event) void
  - updateInterestedState(boolean, Event) void
  - retrieveEventOrganizerName(UUID) void
  + onCreateView(LayoutInflater, ViewGroup?, Bundle?) View?
  - getOrganizerProfileImage(Profile) void
  - updateInterestedButtonView(boolean) void
  - updateEventPoster(Event) void
  - retrieveAndSetPosterImage(Event) void
  - initTextViews(View) void
  - updateEventDetails(Event) void
  + onViewCreated(View, Bundle?) void
}
class adapterType {
<<enumeration>>
  + adapterType() 
  +  HOSTED
  +  ATTENDING
  + values() adapterType[]
  + valueOf(String) adapterType
}
class appCallback {
<<Interface>>
  + onFailure() void
  + onSuccess() void
}
class httpHandlercallback {
<<Interface>>
  + onError(Exception) void
  + onSuccess() void
}

AbstractFetcher "1" *--> "callbacks *" DataFetchCallback 
AbstractFetcher "1" *--> "app 1" PlaceholderApp 
BaseImageHandler  ..>  DatabaseManager 
BaseImageHandler  ..>  ImageCallback 
BaseImageHandler  ..>  ImageDeletionCallback 
BaseImageHandler  ..>  ImageDetails : «create»
BaseImageHandler  ..>  PlaceholderApp 
BaseImageHandler  ..>  Table~T~ 
DataFetchCallback  ..>  Profile 
Table~T~  -->  DocumentCallback~T~ 
Event  ..>  BaseImageHandler 
Event  -->  DocumentSerializable 
Event  ..>  Profile 
EventAdapter "1" *--> "eventList *" Event 
EventAdapter  ..>  EventCardViewHolder 
EventAdapter  ..>  HostedEventCardViewHolder : «create»
EventAdapter  ..>  JoinedEventCardViewHolder : «create»
EventAdapter "1" *--> "listener 1" OnItemClickListener 
EventAdapter "1" *--> "type 1" adapterType 
EventCardViewHolder  ..>  BaseImageHandler 
EventCardViewHolder  ..>  Event 
EventAdapter  -->  EventCardViewHolder 
EventCardViewHolder  ..>  EventPosterImageHandler 
EventCardViewHolder  ..>  OnItemClickListener 
EventCardViewHolder "1" *--> "app 1" PlaceholderApp 
EventExploreFragment  ..>  Event 
EventExploreFragment "1" *--> "allEventsAdapter 1" EventAdapter 
EventExploreFragment  ..>  EventAdapter : «create»
EventExploreFragment  ..>  EventMenuActivity 
EventExploreFragment  ..>  EventTable 
EventExploreFragment  ..>  OnItemClickListener 
EventExploreFragment "1" *--> "app 1" PlaceholderApp 
EventExploreFragment  ..>  Table~T~ 
EventExploreFragment  ..>  ViewEventDetailsFragment : «create»
EventExploreFragment  ..>  adapterType 
EventFetcher  -->  AbstractFetcher 
EventFetcher  ..>  DataFetchCallback 
EventFetcher  ..>  Event 
EventFetcher  ..>  EventType 
EventFetcher  ..>  PlaceholderApp 
EventFetcher  ..>  Profile 
EventFetcher  ..>  Table~T~ 
EventMenuActivity  ..>  BaseImageHandler 
EventMenuActivity "1" *--> "curEvent 1" Event 
EventMenuActivity  ..>  EventPosterImageHandler 
EventMenuActivity "1" *--> "eventTable 1" EventTable 
EventMenuActivity "1" *--> "app 1" PlaceholderApp 
EventMenuActivity  ..>  Table~T~ 
EventOrganizedFragment  ..>  AbstractFetcher 
EventOrganizedFragment  ..>  DataFetchCallback 
EventOrganizedFragment  ..>  Event 
EventOrganizedFragment  ..>  EventAdapter : «create»
EventOrganizedFragment "1" *--> "organizedEventsAdapter 1" EventAdapter 
EventOrganizedFragment "1" *--> "eventFetcher 1" EventFetcher 
EventOrganizedFragment  ..>  EventMenuActivity 
EventOrganizedFragment  ..>  OnItemClickListener 
EventOrganizedFragment "1" *--> "app 1" PlaceholderApp 
EventOrganizedFragment  ..>  Profile 
EventOrganizedFragment  ..>  adapterType 
EventPosterImageHandler  -->  BaseImageHandler 
EventPosterImageHandler  ..>  DatabaseManager 
EventPosterImageHandler  ..>  Event 
EventPosterImageHandler  ..>  ImageCallback 
EventPosterImageHandler  ..>  ImageDeletionCallback 
EventTable "1" *--> "COLLECTION 1" Collections 
EventTable  ..>  DocumentCallback~T~ 
EventTable  ..>  Event : «create»
EventTable  -->  Table~T~ 
EventFetcher  -->  EventType 
FirebaseMessaging  ..>  MainActivity 
FirebaseMessaging  ..>  Notification : «create»
FirebaseMessaging  ..>  PlaceholderApp 
FirebaseMessaging  ..>  Profile 
FirebaseMessaging  ..>  Table~T~ 
HostedEventCardViewHolder  ..>  Event 
EventAdapter  -->  HostedEventCardViewHolder 
HostedEventCardViewHolder  -->  EventCardViewHolder 
HttpNotificationHandler  ..>  Notification 
HttpNotificationHandler  ..>  httpHandlercallback 
BaseImageHandler  -->  ImageCallback 
BaseImageHandler  -->  ImageDeletionCallback 
ImageDetailTable "1" *--> "COLLECTION 1" Collections 
ImageDetailTable  ..>  DatabaseManager 
ImageDetailTable  ..>  DocumentCallback~T~ 
ImageDetailTable  ..>  ImageDetails : «create»
ImageDetailTable  -->  Table~T~ 
ImageDetails  -->  DocumentSerializable 
JoinedEventCardViewHolder  ..>  Event 
EventAdapter  -->  JoinedEventCardViewHolder 
JoinedEventCardViewHolder  -->  EventCardViewHolder 
LoadingScreenActivity  ..>  AbstractFetcher 
LoadingScreenActivity  ..>  DataFetchCallback 
LoadingScreenActivity  ..>  Event 
LoadingScreenActivity "1" *--> "eventFetcher 1" EventFetcher 
LoadingScreenActivity  ..>  HttpNotificationHandler 
LoadingScreenActivity  ..>  MainActivity 
LoadingScreenActivity  ..>  Milestone : «create»
LoadingScreenActivity "1" *--> "milestones *" Milestone 
LoadingScreenActivity  ..>  MilestoneType 
LoadingScreenActivity "1" *--> "notifications *" Notification 
LoadingScreenActivity "1" *--> "app 1" PlaceholderApp 
LoadingScreenActivity  ..>  Profile 
LoadingScreenActivity "1" *--> "profileFetcher 1" ProfileFetcher 
LoadingScreenActivity  ..>  Table~T~ 
MainActivity  ..>  EventExploreFragment : «create»
MainActivity  ..>  EventOrganizedFragment : «create»
MainActivity  ..>  NewHomeFragment : «create»
MainActivity "1" *--> "app 1" PlaceholderApp 
MainActivity  ..>  Profile 
MainActivity  ..>  ProfileViewFragment : «create»
MainActivity  ..>  QRCodeScannerActivity 
MainActivity  ..>  ViewEventDetailsFragment : «create»
Milestone "1" *--> "mType 1" MilestoneType 
Milestone  -->  Notification 
Milestone "1" *--> "app 1" PlaceholderApp 
NewHomeFragment  ..>  AbstractFetcher 
NewHomeFragment  ..>  DataFetchCallback 
NewHomeFragment  ..>  Event 
NewHomeFragment "1" *--> "futureEventsAdapter 1" EventAdapter 
NewHomeFragment  ..>  EventAdapter : «create»
NewHomeFragment "1" *--> "eventFetcher 1" EventFetcher 
NewHomeFragment  ..>  EventMenuActivity 
NewHomeFragment  ..>  OnItemClickListener 
NewHomeFragment "1" *--> "app 1" PlaceholderApp 
NewHomeFragment  ..>  Profile 
NewHomeFragment  ..>  ViewEventDetailsFragment : «create»
NewHomeFragment  ..>  adapterType 
Notification  -->  DocumentSerializable 
NotificationTable "1" *--> "COLLECTION 1" Collections 
NotificationTable  ..>  Notification : «create»
NotificationTable  -->  Table~T~ 
OnItemClickListener  ..>  Event 
EventAdapter  -->  OnItemClickListener 
OnItemClickListener  ..>  adapterType 
PlaceholderApp  ..>  DeviceIDManager : «create»
PlaceholderApp "1" *--> "idManager 1" DeviceIDManager 
PlaceholderApp "1" *--> "joinedEvents *" Event 
PlaceholderApp "1" *--> "eventFetcher 1" EventFetcher 
PlaceholderApp  ..>  EventFetcher : «create»
PlaceholderApp  ..>  EventPosterImageHandler : «create»
PlaceholderApp "1" *--> "posterImageHandler 1" EventPosterImageHandler 
PlaceholderApp "1" *--> "eventTable 1" EventTable 
PlaceholderApp  ..>  EventTable : «create»
PlaceholderApp  ..>  ImageDetailTable : «create»
PlaceholderApp "1" *--> "imageDetailTable 1" ImageDetailTable 
PlaceholderApp "1" *--> "userMilestones *" Milestone 
PlaceholderApp "1" *--> "userNotifications *" Notification 
PlaceholderApp "1" *--> "notificationTable 1" NotificationTable 
PlaceholderApp  ..>  NotificationTable : «create»
PlaceholderApp "1" *--> "userProfile 1" Profile 
PlaceholderApp  ..>  ProfileFetcher : «create»
PlaceholderApp "1" *--> "profileFetcher 1" ProfileFetcher 
PlaceholderApp  ..>  ProfileImageHandler : «create»
PlaceholderApp "1" *--> "profileImageHandler 1" ProfileImageHandler 
PlaceholderApp  ..>  ProfileTable : «create»
PlaceholderApp "1" *--> "profileTable 1" ProfileTable 
PlaceholderApp  ..>  Table~T~ 
PlaceholderApp  ..>  appCallback 
Profile  ..>  BaseImageHandler 
Profile  -->  DocumentSerializable 
Profile  ..>  Event 
ProfileFetcher  -->  AbstractFetcher 
ProfileFetcher  ..>  BaseImageHandler 
ProfileFetcher  ..>  DataFetchCallback 
ProfileFetcher  ..>  DeviceIDManager 
ProfileFetcher  ..>  PlaceholderApp 
ProfileFetcher  ..>  Profile 
ProfileFetcher  ..>  ProfileImageHandler 
ProfileFetcher  ..>  Table~T~ 
ProfileImageHandler  -->  BaseImageHandler 
ProfileImageHandler  ..>  DatabaseManager 
ProfileImageHandler  ..>  ImageCallback 
ProfileImageHandler  ..>  ImageDeletionCallback 
ProfileImageHandler  ..>  Profile 
ProfileTable "1" *--> "COLLECTION 1" Collections 
ProfileTable  ..>  Profile : «create»
ProfileTable  -->  Table~T~ 
ProfileViewFragment  ..>  AbstractFetcher 
ProfileViewFragment  ..>  DataFetchCallback 
ProfileViewFragment  ..>  Event 
ProfileViewFragment "1" *--> "joinedEventsAdapter 1" EventAdapter 
ProfileViewFragment  ..>  EventAdapter : «create»
ProfileViewFragment "1" *--> "eventFetcher 1" EventFetcher 
ProfileViewFragment  ..>  EventMenuActivity 
ProfileViewFragment  ..>  OnItemClickListener 
ProfileViewFragment "1" *--> "app 1" PlaceholderApp 
ProfileViewFragment "1" *--> "profile 1" Profile 
ProfileViewFragment "1" *--> "profileFetcher 1" ProfileFetcher 
ProfileViewFragment  ..>  ViewEventDetailsFragment : «create»
ProfileViewFragment  ..>  adapterType 
QRCode  ..>  Event 
QRCode "1" *--> "type 1" QRCodeType 
QRCodeManager  ..>  Event 
QRCodeManager  ..>  QRCode : «create»
QRCodeManager  ..>  QRCodeType 
QRCodeScannerActivity  ..>  Event : «create»
QRCodeScannerActivity  ..>  EventTable 
QRCodeScannerActivity "1" *--> "app 1" PlaceholderApp 
QRCodeScannerActivity  ..>  QRCodeManager : «create»
QRCodeScannerActivity  ..>  QRCodeType 
Table~T~ "1" *--> "COLLECTION 1" Collections 
Table~T~  ..>  DatabaseManager 
Table~T~  ..>  DocumentCallback~T~ 
Table~T~  ..>  DocumentSerializable 
UserNotificationAdapter  ..>  Event 
UserNotificationAdapter  ..>  Notification 
UserNotificationAdapter "1" *--> "app 1" PlaceholderApp 
UserNotificationAdapter  ..>  Profile 
UserNotificationAdapter  ..>  Table~T~ 
UserNotificationAdapter  ..>  UserNotificationCallback 
UserNotificationAdapter  ..>  UserNotificationHolder : «create»
UserNotificationAdapter  -->  UserNotificationCallback 
UserNotificationHolder  ..>  Event 
UserNotificationHolder  ..>  Notification 
UserNotificationAdapter  -->  UserNotificationHolder 
ViewEventDetailsFragment  ..>  BaseImageHandler 
ViewEventDetailsFragment  ..>  Event 
ViewEventDetailsFragment  ..>  EventPosterImageHandler 
ViewEventDetailsFragment "1" *--> "app 1" PlaceholderApp 
ViewEventDetailsFragment  ..>  Profile 
ViewEventDetailsFragment  ..>  ProfileImageHandler 
ViewEventDetailsFragment  ..>  Table~T~ 
EventAdapter  -->  adapterType 
PlaceholderApp  -->  appCallback 
HttpNotificationHandler  -->  httpHandlercallback 
```