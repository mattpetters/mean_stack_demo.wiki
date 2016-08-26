#Roles
- Admin
- Host
- Passenger
- Client

#Models
- User
- Trip
- Destination
- Bill
- Report
- Travel Document

#Features
- Scheduling
- Planning
- Paying Bills
- Uploading travel documents
- Downloading information


#Relationships
- A **trip** has a destination
- A **user** has **travel documents** that they upload
- An _admin_ can create a **report**
- A **user** gets a **bill** they can pay
- A **trip** has a **bill** that gets paid by the **user**
- A **user** can be an _admin_, a _host_, a _passenger_, or a _client_