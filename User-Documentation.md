# Overview

The CommunityCalendar is a .NET CLI application which allows event organizers to post and view their events, and allows community members to search events that have been posted by date.

# Requirements

* [.NET installed](https://learn.microsoft.com/en-us/dotnet/core/install/windows)

# Run the Application
`dotnet run --project CommunityCalendar/CommunityCalendar.csproj`

# Mode Select
## On launch, you will be able to select the mode you would like to use: event organizer or community member.
`Please Select Mode: Event Organizer or Community Member (Type event organizer or community member, or type exit to leave the application.)`
* Typing "event organizer" will take you to the [Event Organizer Experience](https://github.com/ljsmith2013/CS690FinalProject/wiki/User-Documentation#event-organizer-experience)
* Typing "community member" will take you to the Community Member Experience
* Typing "exit" will leave the application

# Event Organizer Experience
1. Choose whether you are a new or existing user
`Are you a new or existing user? (type new or existing, or type back to return)`
* Existing
  * You will be prompted to enter your username
  * The entered username will be checked against existing usernames
  * If found, a "Welcome back!" message displays
  * If not found, the option to create the username or try again is presented
* New
  * 
