# Requirements

* .NET SDK Installed
* Git for versioning

# Setup
1. Clone Repo:
`git clone https://github.com/ljsmith2013/CS690FinalProject`
2. Run the application:
`dotnet run --project CommunityCalendar/CommunityCalendar.csproj`

# Structure
All C# files for the application are located at the project root (CommunityCalendar/):
* Program.cs is the main project file and determines which "flow" a user will enter. Looped until the user chooses to exit.
* PromptFuncitons.cs contains helper functions using Spectre.Console prompts. These handle a majority of user prompts.
* OrganizerFlow.cs contains the general flow for the event organizer user experience (includes "login"/"signup", view existing events, create events, and manage events).
* CommunityFlow.cs contains the general flow for the community member user experience (searching for/viewing events).
* EventFunctions.cs contains functions that help with file read/write for event data.
* UserFunctions.cs contains functions that help with file read/write for event data.

# Modules
* Program.cs
  * Main utilizing a while(true) loop to control mode selection or exit of program.
  * Calls OrganizerFlow.Run() or CommunityFlow.Run() depending on user selection.
* PromptFunctions.cs()
  * SelectMode(): Allows user to select community member or event organizer.
  * SelectUserStatus(): Allows user to select new or existing user.
  * SelectNextAction(): Allows user to select their next action.
  * YesNoPrompt(string question): Simple y/n selection.
* OrganizerFlow.cs
  * NewOrExisting(): handles whether the user is new or existing.
  * ShowEvents(): Retrieves and displays the user's existing events.
  * ManageEvents(): Allows user to edit/delete their existing events.
* UserFunctions.cs
  * UserExists(string username, string fileName = OrganizerFile)
  * CreateUser(string username, string fileName = OrganizerFile)
* EventFunctions.cs
  * GetUserEvents(string username, string fileName = OrganizerFile)
  * NewEvent(string username, string eventname, string date, string time, string details, string fileName = OrganizerFile)
  * GetEventsforDate(string date, string fileName = OrganizerFile)
# Testing
* Run `dotnet test` after setting your working directory to the CommunityCalendar.Tests folder