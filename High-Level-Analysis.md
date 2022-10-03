# High-Level Context Diagram
![](https://pdf-service-lucidchart-com.s3.amazonaws.com/3e9daec7-7a50-413e-a13b-ca9a858d4d48?X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLWVhc3QtMSJIMEYCIQDTs51MppqQRwuPTevlonLJeCGFboBewr%2BMlXo%2FQXlIbQIhANWD87ZJqqAclxcK708cmofcmOPXUcayZiik9L6WMxNPKtUECJn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMOTM1NjA2OTI2MTgyIgwjapj%2BSryI4pgS5MMqqQS4UnIrGVB3YeVMKphHpKvs0NWNRLFqjdY%2BsV06IgtLMw4C6fE1khMx3HFQWRMEFRUaybiu1TSzv%2BJXyhdyJedLaGe4D7ap84ZQ1fnqo0RUKqfPKcRhUNQU%2BG9qERxAPPsIpDDtdzPV4qiUoTvRxeqAXvfdl%2F9uLs7u4a%2BqkjqlJJinfNoe9saLnhjmphDcM3zo2jN7VotRHWOSOeTocfxZ%2FMcnDl%2FEmqI6ZLb2xyXBfcWngRiWPLIl%2FriTbfYVorqYZAKiDP6Lwo7Y8qpPyHT8kQruvNer%2FwFXBuEBuHUHBvm0BGnxaQZDT%2FWedvhK0LdDFfu0RSITZjPZrHUK6xHjaSN2KgAu47gpGrlsWiG%2FLp9fcmjTkYHHs47VSa98g8iY1TbQ0CE%2FMeH5i1IV1%2BBfhYRAuFvDZ%2F7G48R%2Bfd%2BspFX0qL8NStXQsMnlxivscFLB%2FrZLZBAsj6Yuboumo02xDvJFbnc45lE4Vb2%2B1oY4EkS0Tta%2BQ1A66Dlrdzg6sGsrP2zp4zS%2BI5QVbmBLHU1ux%2FTt9ggfF5HhbWn705q4yqUMQHVJZDHQlBa5gDTfY5IwAC0rFlc8IB7HumJbT2ppR3%2FLbAOQROWfhtwCmQdUUJtH2OeBjOJSjT9spPt1IhpGNLBF1YSVDO2dUsPliEXAO2bPW4xuZcF9QyuuLyPKBztqdCCWLlxFix25y%2BV1tmFc%2BCxVBZdK%2BdA1r2r%2BEXxi9E17X91Uo88pMJfN6JkGOqgBkfk7JI7LqEbAJ8bCXlyymRbBq5cZurWDKhfvKKCixUpYYPhf0j8xO%2BM5A%2FDklcyCIoWaRwHdmGD4B4xg1OF86fgMDOoNnrSJY%2FBZLlueHTeHE8L4wDSvzaeciOUdyDguuSQM8UgKvo0chVT%2BRJgQrTlWc0O3P0ArWs1R%2BrDjc7FyU%2FGDhryrILYfgquheeNe3mzCiNA%2BsYTw4e2aLaXgWi343r4zg%2BNM&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Date=20221003T012804Z&X-Amz-SignedHeaders=host&X-Amz-Expires=86400&X-Amz-Credential=ASIA5TVUEXNTHTUINVLX%2F20221003%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Signature=0331dd0d9f5ecbb001545d6d466f6d64a62089e8a4c8330bd93db797a7df86b5)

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
