# Context Diagram

![context_diagram_v3.png](https://i.loli.net/2021/09/29/BVo5a7lz4AFUJjr.png)

# User Personas
##  User
In our application, users are any individuals seeking comfortable, proximity-based work/study environments. The individuals we anticipate composing our core user base include university students, freelancers, and remote workers. Users can register an account on the platform and create a profile from which they can manage their personal information and account preferences. Users can then search for nearby work/study option spaces by either allowing the application to track their location or entering an address manually. Users can browse and sort through businesses such as restaurants, hotels, cafes, co-working spaces and after having visited a location can then rate, review, and recommend a StudySpace. A longer term aspiration for the application is to build out a user reputation and achievement badge system that would serve two purposes: 1) add credibility to a user’s reviews, 2) create a sense of community and stickiness by gamifying consistent contribution.

## Business
On StudyCity, businesses constitute the backbone of the application though there is likely to be a varying degree of direct application engagement. We anticipate that the primary business participants will be those with operations focused within the restaurant, cafe, and hotel verticals. Businesses interested in engaging with application users can register a “Business Account” on the platform and claim a location through a formal verification process - these businesses will then be considered StudyCity “StudySpaces”. After claiming a location, the business will have access to detailed reviews and user feedback as well as insight into how the location ranks against similar, local establishments. StudySpaces owners can leverage user feedback to improve upon their offered accommodations and services to better meet customers needs and attract more regular users. The application will maintain ratings and reviews for any business location in our database that users choose to provide feedback for regardless of whether the location is claimed.

StudySpace businesses can utilize the application to market their location to our user-base by purchasing available advertising space on the StudyCity website. Advertised StudySpace will be featured more prominently when users search in a particular area and businesses will have a paid option to emphasize their pin on our map interface. Users will be notified if they are being served an ad.

## Administrator
Administrators will verify and authenticate claimed business accounts, ensuring they are the true owners of the respective StudySpaces.

Administrators will also moderate and review user reviews and ratings. If the reviews and ratings violate community guidelines and StudyCity’s Terms and Conditions, administrators have the ability to mute associated accounts and remove reviews. The system will also have an automated system to detect certain keywords and flag inappropriate posts, alleviating the administrator from having to review all content manually.

## Database
The database system will be the backbone of the StudyCity application, handling the StudySpace bootstrapping, managing user and business accounts, allowing all users to search and access location-level information, and provide the administrators with the ability to moderate the platform and track verified and unverified claim locations.

# Epics
## Profile Registration & Management - User & Business
Users and Businesses aspiring to be StudySpaces can register on our website by providing a username and password. Each can reset their accounts if they forget the password. They can log in to our website with the accounts they created. They can also edit their profile and add extra security.
* As a user, I want to be able to register an account by providing an email, username, and password.
* As a user, I want to be able to edit and update my account profile.
* As a user, I want to be able to log into my account using my username and password.
* As a user, I want to be able to reset my password if I forget the password or want to change it.

By claiming a location’s profile, the business will be able to provide a brief description of the location, upload a photo, and update important information such as operating hours and phone numbers.
* As a business owner, I want to be able to register for a StudySpace ‘business account’ by providing a business email, username, and password.
* As a business owner, I want to be able to log into my account using my username and password.
* As a business owner, I want to add an extra layer of security by adding security questions to the account registration process.
* As a business owner, I want to be able to reset my password if I forget the password or want to change it.
* As a business owner, I want to be able to claim a location, customize my page, including editing the description and featured photos.
* As a business owner, I want to update my StudySpace profile such as the location’s name, address, business hours, and phone number.

## Search for StudySpaces - User
Users can either find suitable StudySpaces by either authorizing the application to geolocate the user by their IP address or by supplying their current location in the search bar in the format of a street address. Users can refine this search by filtering for specific StudySpace attributes. For example, when a user clicks ‘search’, the map will populate with local options within a specifiable range (e.g., 1 mile). In terms of refining a search further, a user can enter specific attributes they are seeking for their StudySpace environment. For example, a user can specify “coffee” and “outdoor space” filter options and the StudySpaces within their specified range will appear on the map. Once the user selects a location the wireframe will change to a location-specific overview where overall attribute ratings and reviews will be displayed.
* As a user, I want to be able to provide my location via IP address or inputting an address into a search bar to find a local StudySpace option
* As a user, I want to be able to search for StudySpaces based on filterable attributes

## Rate & Review Location Attributes - User
After a user has been to a StudySpace, they will be able to write a brief review of the location, and rate the location on a number of attributes either on a 1-5 scale, or depending on the particular attribute by providing discrete data (see WiFi speeds and Ambient noise levels). 
These attributes include but are not limited to:
1. Workspace size
1. Seating comfort
1. Overall cleanliness
1. Food/drink availability
1. Lighting/ambience
1. Outdoor seating
1. Complying with Covid mandates
1. WiFi speeds (upload internet speed test screenshot)
1. Ambient noise levels (upload HTML output from free NIOSH SLM app)
* As a user, I want to be able to provide a general review on a StudySpace
* As a user, I want to be able to provide feedback on the attributes of a StudySpace that in a way that will be beneficial to other users

## Search for StudySpaces - Business
Businesses that have registered their location as a StudyCity StudySpace will have the same search capabilities as the standard user, allowing them to see the attributes of local competitors without the ability to review and rate any location. They can use this information to analyze their competitors' relative offerings which could assist in their ability to make sound business decisions about attracting users. StudySpace businesses will also have a dashboard of aggregate user data that gives pertinent information about their customer base, including average age, composition of user-type, user-reputation, etc, as well as time-series ratings for their location.
* As a StudySpace owner, I want to be able to see user feedback on my location as well as high-level insights/data that the business can use to better adapt to user expectations
* As a StudySpace owner, I want to be able to search for competitive locations and view user reviews

## Advertise - Business
Businesses that have registered their account as a StudyCity ‘Business Account’ will have the option to purchase targeted advertising either in the form of a more prominent “pin” located on the map interface or within the websites available ad space. 
* As a StudySpace owner, I want to be able to purchase advertising space on StudyCity’s website
* As a StudySpace owner, I want to be able to pay to emphasize my location and its relative attributes on the map interface relative to other locations

## User & StudySpace Authentication & Profile Management - Administrator
An administrator needs to be able to authenticate StudySpace ‘Business Accounts’ to ensure that they are legitimate owners of the claimed business location.
* As an administrator, I want to be able to quickly verify and authenticate a business’ claim to a StudySpace location
* As an administrator, I want to be able to reset login credentials of StudySpace business accounts on request

## Moderate Reviews - Administrator
Administrators (automated and/or manual) must have the ability to moderate reviews in terms of language used as well as managing “outlier” reviews.
* As an administrator, I want the ability to remove reviews that fall outside of StudySpace guidelines for user reviews
* As an administrator, I want to be able to automate the monitoring of specific words used in reviews

## Maintain Account Login & Profile Data - Database
The database must be constructed in a way to support new account creation, existing account logins, profile-accesses, and profile-updates.

## Maintain Location List & Contextual Data - Database
The database must be constructed in a way that allows for easy access to the entity set of locations as well as all related contextual data (i.e. both from our resources and user reviews and feedback) for those locations. The location list and preloaded contextual data will be generated using the Yelp! Fusion API, NYC Open Data, and Google Maps API. User generated contextual data will coexist with the preloaded contextual data but will not be required entity attributes.

# Activity Diagrams
## Register New Account: handles either ‘User Account’ or StudySpace ‘Business Account’
![reg_new_account.png](https://i.loli.net/2021/09/30/CJIYdD4M3XwWQnc.png)

## Setup Account Profile: ‘User Account’
![setup_acct_user.png](https://i.loli.net/2021/09/30/9g6snwQ2pjcBX1x.png)

## Account Login: for both 'User Account' and StudySpace ‘Business Account’
![acct_login_biz.png](https://i.loli.net/2021/09/30/u7DN2SgoZmehbqU.png)

## Password Reset: User Account
![pw_reset_user.png](https://i.loli.net/2021/09/30/XIwENJdj68TxHbn.png)

## Setup Account Profile: StudySpace ‘Business Account’
![setup_acct_biz.png](https://i.loli.net/2021/09/30/oyCHQVgU89Exlpz.png)

## Password Reset: StudySpace ‘Business Account’
![pw_reset_biz.png](https://i.loli.net/2021/09/30/m7UDogJKhjwpRde.png)