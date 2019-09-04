# User
* Name: String
* Password: String
* Role: String/Enum
* Mail: String
* Phone: String ?
* ...

# Ressort
* Name: String
* Place: String
* Coordinates: String ?
* ...

# Shift
* Ressort: Foreign Key to Ressort
* Starttime: Date
* Enddtime: Date
* workerNeeded: number
* worker: Map<AssignState: User>

# AssignState : Enum
* Requested
* Approved
* Denied

