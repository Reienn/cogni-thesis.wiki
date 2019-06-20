# Application structure

Used technology: MEAN stack
* Front-end: Angular 6
* Back-end: Node.js, Express
* Database: MongoDB

## Front-end
1. **AuthModule**
* Components
  * **SignupComponent** - displaying signup form
  * **LoginComponent** - displaying login form and forgot password form, redirecting logged user
  * **NewPasswordComponent** - displaying new password form
  * **EditUserComponent** - displaying user data form
* Services
  * **AuthenticationService** - sending signup/login data to the server, receiving the token and saving it in browser's localStorage
  * **AuthInterceptorService** - adding the token header to the HTTP requests
  * **AuthGuardService** - checking if localStorage contains the token
  * **LoggedGuardService** - navigating logged player to GameplayModule, educator to ControlPanelModule
  * **EducatorAuthGuardService** - checking if user is educator before navigating to ControlPanelModule

2. **StartModule**
* Components
  * **StartComponent** - displaying start page with login, signup and about buttons, redirecting logged user
  * **AboutComponent** - displaying information about the game
  * **NotFoundComponent** - displaying 'page not found' message
  * **ErrorMsgComponent** - displaying error message with report button, sending error report

3. **GameplayModule**
* Components
  * **MenuComponent** - displaying game menu
  * **CasesListComponent** - displaying list of cases and player's sum of points
  * **GameTaskComponent** - container for the tasks, displaying current task, instructions, updating points
  * **GuideComponent** - displaying instruction for the task
  * **AbstractTaskComponent** - abstract component for all tasks, outputting points change and next task event
  * **FirstTaskComponent** - displaying image of the character with speech bubble and notepad component
  * **NotepadComponent** - displaying questions and available answers for the first task
  * **SecondTaskComponent** - displaying image of the scene, search instruction and found clues' bar
  * **ThirdTaskComponent** - displaying suspects' cards and found clues' bar
  * **FourthTaskComponent** - displaying questions with available answers and a safe with stolen item
  * **CompletedComponent** - displaying message after task is completed
* Services
  * **CasesService** - getting task data, generating task content for requested task

4. **ControlPanelModule**
* Components
  * **ControlPanelComponent** - displaying players' list component and export button
  * **PlayersListComponent** - displaying table with players' data with show performance and edit buttons
  * **PerformanceTableComponent** - displaying player's performance in a table
  * **PerformanceChartComponent** - displaying player's performance in a chart
  * **ModifyTasksComponent** - displaying edit tasks content form
* Services
  * **ControlService** - getting players' data, updating task content, exporting data to excel file

5. **SurveyModule**
* Components
  * **SurveyFormComponent** - displaying survey form for educator
  * **PlayerSurveyFormComponent** - displaying simplified survey form for player
* Services
  * **SurveyService** - sending survey data

## Back-end
1. **index.js** - initiating the server
2. Routing
* **routes.js** - handling HTTP requests, running controllers
3. Controllers
* **signup** - checking if user name is unique, hashing password with salt, saving user data in database
* **login** - finding in database user with given user name, comparing passwords with bcrypt, generating and sending the token
* **newPassword** - finding user with given name and email, generating and sending by email link to new password form, saving request in database
* **resetPassword** - if request found in database, updating user's password in database
* **authUser** - returning verified token
* **updateUser** - updating user data in database
* **getCustomTaskData** - sending custom task data available for player
* **updatePerformance** - updating player's performance in database
* **playersPerformance** - finding and sending players' performance available for educator
* **customTaskData** - updating player's custom task data in database
* **survey** - saving survey data in database
* **reportBug** - saving error report in database

## Database
1. **User**
* mail - type: string, required
* name - type: string, required, unique
* psw - type: string, required
* group - type: string, required
* educator - type: string
* students - type: string[]
* lastActivityAt - type: date
* currentCase - type: number
* bestScores - type: number[]
* performance - type: {
    case: number,
    task: number,
    timestamp: date,
    points: number,
    maxPoints: number
  }[]
* customTaskData - type: {}
* customTaskModified - type: {
    contentType: string,
    date: date
  }[]

2. **Survey**
* userName - type: string, required
* userGroup - type: string, required
* date - type: date
* surveyData - type: {
    likert: {},
    comments: string
  }

3. **ResetPassword**
* userName - type: string, required, unique
* resetPswToken - type: string
* expire - type: date

4. **BugReport**
* userName - type: string, required
* date - type: date
* message - type: string, required
* url - type: string, required: true