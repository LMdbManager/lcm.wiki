![](http://www.plantuml.com/plantuml/img/bLBBQiCm4BphAqGkIQ3-X1xIfkabBQK9lPgDlRK5jYGaES6K_dkrUgIac9Be8FOrgzdHpldzbOVDgPI_eR5AMXxTwv2iwi3Q1ELVZ7CjQdzlmJe9FNfp8ypPBWf_hQmLZTohFKA_eEkExnmOjmQ7Ivzdt-m62XSZK3TxEpXDGUWmWmipl2R-WwoSKDARQxIL4Jfv6sMUZYYTDmcvHQZHK1KuU049JV0U3CYwQg7NXFAZNKX6mAX7xpk5n-5OXkT93cv9cDfREO2oJkxEWy0D9chS8KbShZvoOQLwtQ73kWHYc7xeDteIhWrq4fzdfPeErqOSSLLLQaXi6eXiEjK8cNvH-_gJCXJsWyaclv4TWs23GZbm6BspE0ZZsXf6-kE5RfN4KWxz0SsIU2I2inxaEEE54KthYknEYSKc5Pp6Kv5VYqb4CUY2Uzt-IrFiNNMu7pNISePDEMT2D8Put8XSaLZ4ncb19dEqCzEPnxmwREA7ulkJcGu_ppt-2CT-0000)

Tools used: [PlantText](http://www.planttext.com/planttext)

# Person and Events

[Person and Events](http://www.planttext.com/planttext?text=bLBBQiCm4BphAqGkIQ3-X1xIfkabBQK9lPgDlRK5jYGaES6K_dkrUgIac9Be8FOrgzdHpldzbOVDgPI_eR5AMXxTwv2iwi3Q1ELVZ7CjQdzlmJe9FNfp8ypPBWf_hQmLZTohFKA_eEkExnmOjmQ7Ivzdt-m62XSZK3TxEpXDGUWmWmipl2R-WwoSKDARQxIL4Jfv6sMUZYYTDmcvHQZHK1KuU049JV0U3CYwQg7NXFAZNKX6mAX7xpk5n-5OXkT93cv9cDfREO2oJkxEWy0D9chS8KbShZvoOQLwtQ73kWHYc7xeDteIhWrq4fzdfPeErqOSSLLLQaXi6eXiEjK8cNvH-_gJCXJsWyaclv4TWs23GZbm6BspE0ZZsXf6-kE5RfN4KWxz0SsIU2I2inxaEEE54KthYknEYSKc5Pp6Kv5VYqb4CUY2Uzt-IrFiNNMu7pNISePDEMT2D8Put8XSaLZ4ncb19dEqCzEPnxmwREA7ulkJcGu_ppt-2CT-0000)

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