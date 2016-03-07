Tools used: [PlantText](http://www.planttext.com/planttext)

# Person and Events
`

	' ========================================
	' === Persons 
	' ========================================

	class Person {
	  Lastname
	  Firstname
	  Country
	  ZIP
	  City
	  Street
	  EMail
	  Phone
	  Mobile
	  Birthday
	  Region
	  --
	  AssignToEvent(Event)
	  AssignToTeam(Team, StartDate)
	  
	}

	class Company {
	  Name
	  Discount
	}

	class Address {
	  Name
	  Country
	  ZIP
	  City
	  Street
	}

	enum Region {
	  Deutschland 
	  Österreich
	  Schweiz
	  UK
	  Hamburg
	  HH-Berlin
	  Frankfurt
	  München
	}

	Person  -up- Company
	Company -up- Address
	Person  -up- Region

	' ========================================
	' === Events
	' ========================================
	class Event { 
	  Name
	  StartDate
	  EndDate
	  BasePrice
	  --
	  PrintAttandees
	  PrintAssistants
	}

	class EventDate {
	  Date
	  StartTime
	  EndTime
	}

	enum EventState {
	  Planning
	  Open
	  Started
	  Ended
	  Closed
	}

	enum EventType {
	  Forum
	  Seminar
	  ILP
	  ...
	}

	class Location {
	  Code
	  Address
	}


	enum EventRoleType {
	  Interested
	  Potential
	  Attandee
	  Event Leader
	  CoLeader
	  Course Supervisor
	  Finance Manager
	  Room Manager
	  Sound Supervisor
	  WelcomeCall
	  Production Team
	  --
	  AssistanceManager
	}

	class PersonEventAssignment {
	  Date startdate
	  Date enddate
	}


	Person "many" -right- "many" PersonEventAssignment
	PersonEventAssignment  "many" -right- "many"  Event
	PersonEventAssignment -up- EventRoleType

	Event -up- EventState
	Event -up- EventType
	Event -up- Location
	EventDate "many" -up- "1" Event


	' ==============================================
	' === Teams
	' ==============================================

	class Team {
	  Name
	  Title
	  Description
	  ForEvent
	}

	enum TeamType {
	  AssistentenProgramm
	  CPTeam
	  Finanzen
	  ProdKurse
	  ForumLeiter
	  SeminarLeiter
	  EinführungsLeiter
	  ...
	}

	enum TeamRoleType {
	  Assistant
	  Leader
	}

	class PersonTeamAssignment {
	  Date startdate
	  Date enddate
	}

	Person "many" -right- "many" PersonTeamAssignment
	PersonTeamAssignment "many" -right- "many" Team
	PersonTeamAssignment -up- TeamRoleType

	Team -up- TeamType
	Team - Event

	' ===============================================
	' === Event Informations
	' ===============================================

	EventAttandee         -up-|> PersonEventAssignment
	EventLeader           -up-|> PersonEventAssignment
	EventFinanceManager   -up-|> PersonEventAssignment
	EventRoomManager      -up-|> PersonEventAssignment
	EventSupervisor       -up-|> PersonEventAssignment
	EventAssistant        -up-|> PersonEventAssignment

	class EventAttandee {
	  RegisteredDate
	  PaidDate
	  PaidAmount
	  ContactedDate
	  ContactedFrom
	  Notes
	  Goal
	}
	class EventFinanceManager {
	  UpdatedPaymentsAt
	  --
	  PrintInvoices
	}
	class EventRoomManager {
	  LocationName
	  LocationBookedAt
	  LocationCosts
	}
	class EventSupervisor {
	  --
	  PrintAttandeeBadges
	}
	class EventLeader {

	  --
	  ShowStatistics
	}
	class EventAssistant {
	  Notes
	}

	enum AttandeeState {
	  Registered
	  Paid
	  Cancelled
	  In
	  WellBeingOut
	  AdminOut
	  Passed
	}

	class AttandeeDates {
	  Attanded?
	}

	EventAttandee -down- AttandeeState
	EventAttandee -down- AttandeeDates
	AttandeeDates "many" - "many" EventDate

	' ===============================================
	' === Team Informations
	' ===============================================

	TeamAssistant     -up-|> PersonTeamAssignment
	TeamLeader        -up-|> PersonTeamAssignment

	class TeamAssistant {
	  BrandBuddy
	  BrandChampion
	  PersonalGoal
	}

`

# Teams (Simple)
`

	' ========================================
	' === Persons 
	' ========================================

	class Person {
	  pid
	  Lastname
	  Firstname
	  --
	  AssignToTeam(Team, StartDate)
	  
	}

	' ==============================================
	' === Teams
	' ==============================================

	class Team {
	  tid
	  Name
	  Function
	  Description
	  ForEvent
	  TeamLeader
	  DataManager
	  Brandchampion
	}


	class PersonTeamAssignment {
	  av_id
	  Date startdate
	  Date enddate
	  Signature
	  Filename_AV
	  Date completed_at
	  Person completed_with
	}



	class GoogleDriveAccount {
	  ga_id
	  loginname
	  password
	  changed_at
	  changed_reason
	  changed_by
	  (birthday)
	  (phone_number)
	}

	Person "many" -right- "many" PersonTeamAssignment
	PersonTeamAssignment "many" -right- "many" Team
	' PersonTeamAssignment -up- AV
	' PersonTeamAssignment -up- TeamRoleType

	' Team -up- TeamType
	Team - Event
	' Team -right- PersonLeader
	' Team -right- PersonData
	' Team -right- PersonChampion

	GoogleDriveAccount - Team
	GoogleDriveAccount -left- PersonTeamAssignment


`