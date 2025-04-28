# Overview
The CommunityCalendar is a .NET CLI application which allows event organizers to post and view their events, and allows community members to search events that have been posted by date.

# Requirements
* [.NET installed](https://learn.microsoft.com/en-us/dotnet/core/install/windows)
* Download the [release you intend to run.](https://github.com/ljsmith2013/CS690FinalProject/releases)

# Run the Application
[Follow the directions in the deployment documentation.](https://github.com/ljsmith2013/CS690FinalProject/wiki/Deployment-Documentation)

# Mode Select
## On launch, you will be able to select the mode you would like to use: event organizer or community member.
`Please Select Mode: Event Organizer or Community Member (Type event organizer or community member, or type exit to leave the application.)`

**For v1.0.0:**
* Typing "event organizer" will take you to the [Event Organizer Experience](https://github.com/ljsmith2013/CS690FinalProject/wiki/User-Documentation#event-organizer-experience)
* Typing "community member" will take you to the [Community Member Experience](https://github.com/ljsmith2013/CS690FinalProject/wiki/User-Documentation#community-member-experience)
* Typing "exit" will leave the application
**For v2.0.0 and above:**
*** Options and outcomes remain unchanged from v1.0.0, but are now selector-based, so there is no need for text entry.**

# Event Organizer Experience
1. Choose whether you are a new or existing user
**For v1.0.0:**
`Are you a new or existing user? (type new or existing, or type back to return)`
* `existing`
  * You will be prompted to enter your username
  * The entered username will be checked against existing usernames
  * If found, a "Welcome back!" message displays
  * If not found, the option to create the username or try again is presented
* `new`
  * You will be prompted to enter your desired username, which will be checked for uniqueness
  * If the entered username is unique, a success message will display
  * If the entered username is not unique, you will be asked to enter a different username
* `back`
  * Returns you to the main menu
**For v2.0.0 and above:**
*** Options and outcomes remain unchanged from v1.0.0, but are now selector-based, so there is no need for text entry.**

2. After logging in or creating your profile, you can choose to view your events or create a new event
**For v1.0.0:**
`Would you like to view your existing events, or create a new one? (Type view or create, or type back to return)`
* `view`
  * Lists all events associated with your username
* `create`
  * Takes you through the event creation process, where you'll enter event name, date, time, and details (pay close attention to required formatting; formatting checks forthcoming in ver.2)
* `back`
  * Returns you to the main menu
**For v2.0.0 and above:*
* Options and outcomes from v1.0.0 are still available and lead to identical outputs, but are now selector-based, so there is no need for text entry (except for event information).
* Additionally, "edit" and "delete" options are now included.
  * If "edit" is selected, you will be taken through options to choose an event, edit the fields for that event, and save your changes
  * If "delete" is chose, you can choose an existing event and delete it
  * Note: If you have no events and select either of these options, you'll be presented with the option to create an event or return to the main menu.

# Community Member Experience
1. Date Search
`Please enter a date to see what events are happening on that day. (MM/DD/YYYY, or type back to return)`
* Shows any events that match the requested date, and their subsequent details
* If no matching events are found `No events found on [date]` returns
2. Perform Another Search or Exit
**For v1.0.0:**
`Would you like to search for another event? (type yes or no)`
* `Yes` allows another search to be performed
* `No` returns you to the main menu
**For v2.0.0 and above:**
* Options and outcomes remain unchanged from v1.0.0, but are now selector-based, so there is no need for text entry.

