# High-Level Context Diagram

[Time&Place Epics Diagram.pdf](https://github.com/gcivil-nyu-org/INET-Team-1-F2022/files/9727835/Time.Place.Epics.Diagram.pdf)


# User Personas 

## User
Our application focuses on a single generic user persona. The user is an adult looking for a potential partner to go on a date with. Users register on the platform and create a profile. While creating a profile, they select a time, place, and activity that correspond to their preferred first date arrangement. The user is presented with two views: (1) a list of users featuring their date proposals, (2) a list of peers who have expressed an interest in the user and their date proposal. The user browses through either list to find suitable matches. Once the users match, they can immediately proceed to arranging their meetup at the proposed time and place. Users are also able to provide the platform with feedback on a match (e.g. did not show, inappropriate, etc.)

## Admin
The administrator has visibility over the feedback and reports users provide. If the nature of the feedback necessitates (e.g. no-show, inappropriate behavior), then the admin has the ability to reprimand, suspend, or even remove the concerned user from the platform. 


# Epics

## List of NYC Meeting Options
* As a user, I want an up-to-date list of bars / restaurants / cafes along with: opening times, location
* As a user, I want an available list of parks
* As a user, I want a list of upcoming activities in the city
* As a user, I want to be able to view suggestions based on my preferences
* As a user, I would want to see business logos
* As a user, I want to be able to suggest new meeting places that aren't currently listed 

## Sign up / Create Profile
* As a user, I want to create an account through providing an email and login password
* As a user, I want to log in to my account using the email and password I registered with
* As a user, I want to verify my account through the email I provided
* As a user, I want to be able to update my profile

## Browse through eligible profiles
* As a user, I want to have an available list of eligible user profiles to browse through
* As a user, I want to be able to view another user’s detailed profile page
* As a user, I want to apply filters to the profile list based on specified criteria
* As a user, I want to hides profile that I am not interested in

## View users interested in you and match/decline
As a user, I want to view a list of all other users interested in my profile and date proposal
As a user, I want to hide/remove profiles that I am not interested in from the list
As a user, I want to be able to view another user’s detailed profile page

## Like users they are interested in 
* As a user, I want to be able to click a like button corresponding to another user’s profile in either of the two main views 
* As a user, if a match is created, then I want to see that match in a separate list view
* As a user, I want to be prevented from matching with a user if there is a scheduling conflict
* As a user, I want to be prevented from matching with another user if the meeting location is too far from a location associated with another match

## Feedback: Report other users
* As a user, I want to be able to report users who do not show up to the date
* As a user, I want be able to report users who have displayed inappropriate behavior whether online or offline

## Review Feedback / Reports
* As an admin, I want to be able to view all user feedback/reports

## Remove flaky / inappropriate users
* As an admin, I want to be able to reprimand, suspend, or remove a user from the platform if the nature of the reports warrants such action.
* As an admin, I want to delete any accounts that appear to be spam or inactive for a prolonged period
