<style type="text/css">
tab { left-padding: 4em; }
</style>
##Use Cases

###Actors:
A1. **Manager:** A manager has administrator rights and can perform all data management operations on all data types including "User" profiles and "Employee" information.

A2. **Employee:** An employee is a typical day-to-user with permissions to perform a limited set of operations on a limited set of data types. They are not allowed to change user profile data other than their own. They cannot update or delete "Owners", "Yards", nor "Employees".
 
A3. **Dropper:** A dropper is an employee who adds bee hive drop locations in the field while at "Yard" locations. A dropper is limited to performing data management operations on "DropSites" only. 

***

###UC.1.0 - Manage Yard Data:
**Created by:** Robert Wilk

**Actors:** A1, A2, A3

**Description:** Users perform data management operations on data related to a Yard. The system uses a role-based authorization system to ensure only the appropriate actors can perform certain operations.

**Related use cases:** UC1.1, UC1.2, UC1.3, UC1.4, UC1.5

**Typical flow:**

1. The user logs in.
2. The user navigates to the appropriate Yard management interface (create, read, update, delete, or list).
3. The user performs the desired operations on the Yard data.
4. System carries out desired operations and returns the user to the previous page.
5. User continues using the system or logs out.

**Alternate flow:**

1. The user logs in.
2. The user navigates to the appropriate Yard management interface (create, read, update, delete, or list).
3. The user performs the desired operations on the Yard data.
4. The user lacks the required role and is prohibited from performing the operation. 
5. The system notifies the user of the error and returns them to their previous screen.

**Functional requirements:**

1. The system shall persist any changes made to the data.

**Non-functional requirements:** 

1. The system secures the system from unauthorized access. 

###UC.1.1 - Create Yard:
**Created by:** Robert Wilk

**Actors:** A1

**Description:** The user can add a Yard including all the related data into the system.

**Related use cases:** UC.1.0

**Typical flow:**

1. The user logs in.
2. The user navigates to the Create Yard interface.
3. The user enters the required data for a Yard creation.
4. The user confirms the Yard creation.
5. System saves the newly created yard to the database and returns the user to the previous page.
6. User continues using the system or logs out.

**Alternate flow:**

1. The user logs in.
2. The user navigates to the Create Yard interface.
3. The user fails to enter all the required data for a Yard creation.
4. The user confirms the Yard creation.
4. System warns the user about the errors and returns the user to finish entering the data.
5. The user continues at step 4 from the typical flow.

**Functional requirements:**

1. See UC.1.0 Functional requirements.
2. The system shall ensure validity of all related data for the Yard (Owner, DropSite, etc.).

**Non-functional requirements:**

1. See UC.1.0 Functional requirements.
2. System shall provide UI aspects that make relating existing data to the newly created Yard.

###UC.1.2 - Read Yard:
**Created by:** Robert Wilk

**Actors:** A1, A2, A3

**Description:** The user can view the Yard data for a specific Yard.

**Related use cases:** UC.1.0

**Typical flow:**

1. The user logs in.
2. The user navigates to the Read Yard interface.
3. The user looks through the current data on the yard.
4. The user is satisfied with the data they've read.
5. The user navigates away from the page.

**Alternate flow:**

1. The user logs in.
2. The user navigates to the Read Yard interface.
3. The user looks through the current data on the yard and notices a problem.
4. The user navigates to the Update Yard interface and continues through its typical flow.

**Functional requirements:**

**Non-functional requirements:**

###UC.1.3 - Update Yard:
**Created by:** Robert Wilk

**Actors:** A1

**Description:** The user changes data currently held within the system to be more accurate.

**Related use cases:** UC.1.0

**Typical flow:**

1. The user logs in.
2. The user navigates to the Update Yard interface.
3. The user changes data related to that specific yard.
4. The user accepts the new changes.
5. The system updates the specified Yard to the database and redirects the user to the previous page.
6. The user continues using the system.

**Alternate flow:**

1. The user logs in.
2. The user navigates to the Update Yard interface.
3. The user changes data related to that specific yard.
4. The user realizes they've made a mistake and cancels the update.
5. The system makes no changes to the database and redirects the user to the previous page.
6. The user continues using the system.

**Functional requirements:**

**Non-functional requirements:**

###UC.1.4 - Delete Yard:
**Created by:** Robert Wilk

**Actors:** A1

**Description:** The user deletes a Yard from the database.

**Related use cases:** UC.1.0

**Typical flow:**

1. The user logs in.
2. The user navigates to the Delete Yard interface.
3. The user presses a delete button.
4. The system prompts the user for confirmation.
5. The user accepts the confirmation.
6. The system deletes the Yard from the database and redirects the user to the previous page.
7. The user continues using the system.

**Alternate flow:**

1. The user logs in.
2. The user navigates to the Delete Yard interface.
3. The user presses a delete button.
4. The system prompts the user for confirmation.
5. The user denies the confirmation.
6. The system makes no changes to the database and redirects the user to the previous page.
7. The user continues using the system.

**Functional requirements:**

**Non-functional requirements:**

###UC.1.5 - List Yards:
**Created by:** Robert Wilk

**Actors:** A1, A2, A3

**Description:** The system displays all current yards contained in the database.

**Related use cases:** UC.1.0

**Typical flow:**

1. The user logs in.
2. The user navigates to the List Yards interface.
3. The user selects an operation to do on a listed Drop.
4. The user does their desired operation.
5. The user continues using the system.

**Alternate flow:**

1. The user logs in.
2. The user navigates to the List Yard interface.
3. The user checks the validity of the list of drops.
4. The user continues using the system.

**Functional requirements:**

**Non-functional requirements:**

***

###UC.2.0 - Manage Hive Data:
**Created by:** David Koretsky

**Actors:** A1, A2, A3

**Description:** Users perform data management operations on data related to a Hive. The system uses a role-based authorization system to ensure only the appropriate actors can perform certain operations.

**Related use cases: None

**Typical flow:**

1. The user logs in.
2. The user navigates to the appropriate Hive management interface.
3. The user performs the desired operations on the Hive data.
4. System carries out desired operations and returns the user to the previous page.
5. User continues using the system or logs out.

**Alternate flow:**

1. The user logs in.
2. The user navigates to the appropriate Hive management interface (create, read, update, delete, or list).
3. The user performs the desired operations on the Hive data.
4. The user lacks the required role and is prohibited from performing the operation. 
5. The system notifies the user of the error and returns them to their previous screen.

**Functional requirements:**

1. The system shall persist any changes made to the data.

**Non-functional requirements:** 

1. The system secures the system from unauthorized access. 
***

###UC.3.0 - Manage Nucing Data:
**Created by:**

**Actors:**

**Description:**

**Related use cases:**

**Typical flow:**

**Alternate flow:**

**Functional requirements:**

**Non-functional requirements:**

***

###UC.4.0 - Manage Drop Data:
**Created by:** Oscar Solorzano

**Actors:** A1, A2, A3

**Description:** Users perform Drop data management. This system is typically open to all actors to edit at their own discretion.

**Related use cases:** UC.4.1, UC.4.2, UC.4.3, UC.4.4, UC.4.5

**Typical flow:**

1. The user logs in.
2. The user navigates to one of the Drop management interfaces (create, read, update, delete, or list).
3. The user performs the desired operations on the Drop data.
4. System carries out operations and returns user to previous page.
5. User logs out.

**Alternate flow:**

1. The user logs in.
2. The user navigates to one fo the Drop management interfaces (create, read, update, delete or list).
3. The user starts to perform a desired operation on a Drop.
4. The user decides to back away from that decision.
5. The user presses a cancel button.
6. The system redirects the user to the previous page without making any changes.
7. The user continues using the system.

**Functional requirements:**

1. The system shall persist any changes made to the data.

**Non-functional requirements:** 

1. The system secures the system from unauthorized access.
2. The system will provide a friendly UI to all users.


###UC.4.1 - Create Drop Point:
**Created by:** Oscar Solorzano

**Actors:** A1, A2, A3

**Description:** The user creates a new Drop point and all of its related data.

**Related use cases:** UC.4.0

**Typical flow:**

1. The user logs in.
2. The user navigates to the Create Drop interface.
3. The system pre-defines some data for a newly created Drop. Specifically its geographical location.
4. The user enters the required fields for Drop creation.
5. The user confirms the Drop creation.
6. System saves the newly created Drop to the database and redirects the user to the previous page.
7. The user continues using the system.

**Alternate flow:**

1. The user logs in.
2. The user navigates to the Create Drop interface.
3. The system predefines some data for a newly created Drop. Specifically its geographical location.
4. The user enters the required fields for Drop creation.
5. The user edits the predefined information to make it more accurate.
6. The user confirms the Drop creation.
7. System saves the newly created Drop to the database and redirects the user to the previous page.
8. The user continues using the system. 

**Functional requirements:**

1. See UC.4.0 Functional Requirements.
2. The system will ensure valid data during creation of a new Drop.

**Non-functional requirements:** 

1. See UC.4.0 Non-Functional Requirements.

###UC.4.2 - Read Drop Point:
**Created by:** Oscar Solorzano

**Actors:** A1, A2, A3

**Description:** The user reads Drop data.

**Related use cases:** UC4.0

**Typical flow:**

1. The user logs in.
2. The user navigates to the Read Drop interface.
3. The user looks through the current data on the drop.
4. The user is satisfied with the data they've read.
5. The user navigates away from the page.

**Alternate flow:**

1. The user logs in.
2. The user navigates to the Read Drop interface.
3. The user looks through the current data on the drop and notices a problem.
4. The user navigates to the Update Drop interface and continues through its typical flow.

**Functional requirements:**

1. See UC.4.0 Functional Requirements.
2. The system will ensure valid data displayed.

**Non-functional requirements:** 

1. See UC.4.0 Non-Functional Requirements.

###UC.4.3 - Update Drop Point:
**Created by:** Oscar Solorzano

**Actors:** A1, A2, A3

**Description:** The user changes data currently held within the system to be more accurate.

**Related use cases:** UC4.0

**Typical flow:**

1. The user logs in.
2. The user navigates to the Update Drop interface.
3. The user changes data related to that specific drop.
4. The user accepts the new changes.
5. The system updates the specified Drop to the database and redirects the user to the previous page.
6. The user continues using the system.

**Alternate flow:**

1. The user logs in.
2. The user navigates to the Update Drop interface.
3. The user changes data related to that specific drop.
4. The user realizes they've made a mistake and cancels the update.
5. The system makes no changes to the database and redirects the user to the previous page.
6. The user continues using the system.

**Functional requirements:**

1. See UC.4.0 Functional Requirements.
2. The system will ensure user input data is valid for each field.
3. The system will ensure proper database update functionality.

**Non-functional requirements:** 

1. See UC.4.0 Non-Functional Requirements.

###UC.4.4 - Delete Drop Point:
**Created by:** Oscar Solorzano

**Actors:** A1, A2, A3

**Description:** The user deletes a Drop from the database.

**Related use cases:** UC4.0

**Typical flow:**

1. The user logs in.
2. The user navigates to the Delete Drop interface.
3. The user presses a delete button.
4. The system prompts the user for confirmation.
5. The user accepts the confirmation.
6. The system deletes the Drop from the database and redirects the user to the previous page.
7. The user continues using the system.

**Alternate flow:**

1. The user logs in.
2. The user navigates to the Delete Drop interface.
3. The user presses a delete button.
4. The system prompts the user for confirmation.
5. The user denies the confirmation.
6. The system makes no changes to the database and redirects the user to the previous page.
7. The user continues using the system.

**Functional requirements:**

1. See UC.4.0 Functional Requirements.
2. The system will ensure proper database delete functionality.

**Non-functional requirements:** 

1. See UC.4.0 Non-Functional Requirements.

###UC.4.5 - List Drop Points:
**Created by:** Oscar Solorzano

**Actors:** A1, A2, A3

**Description:** The system displays all current drop locations contained in the database.

**Related use cases:** UC4.0

**Typical flow:**

1. The user logs in.
2. The user navigates to the List Drop interface.
3. The user selects an operation to do on a listed Drop.
4. The user does their desired operation.
5. The user continues using the system.

**Alternate flow:**

1. The user logs in.
2. The user navigates to the List Drop interface.
3. The user checks the validity of the list of drops.
4. The user continues using the system.

**Functional requirements:**

1. See UC.4.0 Functional Requirements.
2. The system will ensure valid data displayed.

**Non-functional requirements:** 

1. See UC.4.0 Non-Functional Requirements.

***

###UC.5.0 - Manage Employee Data:
**Created by:** Robert Wilk

**Actors:** A1

**Description:** Users perform Employee data management. This system is typically closed to users with administration duties.

**Related use cases:** UC.5.1, UC.5.2, UC.5.3, UC.5.4, UC.5.5

**Typical flow:**

1. The user logs in.
2. The user navigates to one of the Employee management interfaces (create, read, update, delete, or list).
3. The user performs the desired operations on the Employee data.
4. System carries out operations and returns user to previous page.
5. User logs out.

**Alternate flow:**

1. The user logs in.
2. The user navigates to one of the Employee management interfaces (create, read, update, delete or list).
3. The user starts to perform a desired operation on an Employee.
4. The user decides to back away from that decision.
5. The user presses a cancel button.
6. The system redirects the user to the previous page without making any changes.
7. The user continues using the system.

**Functional requirements:**

1. The system shall persist any changes made to the data.

**Non-functional requirements:** 

1. The system secures the system from unauthorized access.
2. The system will provide a friendly UI to all users.

###UC.5.1 - Create Employee:
**Created by:** Oscar Solorzano

**Actors:** A1

**Description:** The user creates a new Employee and all of its related data.

**Related use cases:** UC.5.0

**Typical flow:**

1. The user logs in.
2. The user navigates to the Create Employee interface.
3. The system pre-defines some data for a newly created Employee. Specifically its User data.
4. The user enters the required fields for Employee creation.
5. The user confirms the Employee creation.
6. System saves the newly created Employee to the database and redirects the user to the previous page.
7. The user continues using the system.

**Alternate flow:**

1. The user logs in.
2. The user navigates to the Create Employee interface.
3. The system predefines some data for a newly created Employee. Specifically its User data.
4. The user enters the required fields for Employee creation.
5. The user edits the predefined information to make it more accurate.
6. The user confirms the Employee creation.
7. System saves the newly created Employee to the database and redirects the user to the previous page.
8. The user continues using the system. 

**Functional requirements:**

1. See UC.5.0 Functional Requirements.
2. The system will ensure valid data during creation of a new Employee.

**Non-functional requirements:** 

1. See UC.5.0 Non-Functional Requirements.

###UC.5.2 - Read Employee:
**Created by:** Robert Wilk

**Actors:** A1, A2

**Description:** The user reads Employee data.

**Related use cases:** UC5.0

**Typical flow:**

1. The user logs in.
2. The user navigates to the Read Employee interface.
3. The user looks through the current data on the employee.
4. The user is satisfied with the data they've read.
5. The user navigates away from the page.

**Alternate flow:**

1. The user logs in.
2. The user navigates to the Read Employee interface.
3. The user looks through the current data on the employee and notices a problem.
4. The user navigates to the Update Employee interface and continues through its typical flow.

**Functional requirements:**

1. See UC.5.0 Functional Requirements.
2. The system will ensure valid data displayed.

**Non-functional requirements:** 

1. See UC.5.0 Non-Functional Requirements.

###UC.5.3 - Update Employee:
**Created by:** Robert Wilk

**Actors:** A1, A2

**Description:** The user changes data currently held within the system to be more accurate.

**Related use cases:** UC.5.0

**Typical flow:**

1. The user logs in.
2. The user navigates to the Update Employee interface.
3. The user changes data related to that specific employee.
4. The user accepts the new changes.
5. The system updates the specified Employee to the database and redirects the user to the previous page.
6. The user continues using the system.

**Alternate flow:**

1. The user logs in.
2. The user navigates to the Update Employee interface.
3. The user changes data related to that specific employee.
4. The user realizes they've made a mistake and cancels the update.
5. The system makes no changes to the database and redirects the user to the previous page.
6. The user continues using the system.

**Functional requirements:**

1. See UC.5.0 Functional Requirements.
2. The system will ensure user input data is valid for each field.
3. The system will ensure proper database update functionality.

**Non-functional requirements:** 

1. See UC.5.0 Non-Functional Requirements.

###UC.5.4 - Delete Employee:
**Created by:** Robert Wilk

**Actors:** A1

**Description:** The user deletes an Employee from the database.

**Related use cases:** UC.5.0

**Typical flow:**

1. The user logs in.
2. The user navigates to the Delete Employee interface.
3. The user presses a delete button.
4. The system prompts the user for confirmation.
5. The user accepts the confirmation.
6. The system deletes the Employee from the database and redirects the user to the previous page.
7. The user continues using the system.

**Alternate flow:**

1. The user logs in.
2. The user navigates to the Delete Employee interface.
3. The user presses a delete button.
4. The system prompts the user for confirmation.
5. The user denies the confirmation.
6. The system makes no changes to the database and redirects the user to the previous page.
7. The user continues using the system.

**Functional requirements:**

1. See UC.5.0 Functional Requirements.
2. The system will ensure proper database delete functionality.

**Non-functional requirements:** 

1. See UC.5.0 Non-Functional Requirements.

###UC.5.5 - List Drop Points:
**Created by:** Robert Wilk

**Actors:** A

**Description:** The system displays all current employees contained in the database.

**Related use cases:** UC.5.0

**Typical flow:**

1. The user logs in.
2. The user navigates to the List Employees interface.
3. The user selects an operation to do on a listed Employee.
4. The user does their desired operation.
5. The user continues using the system.

**Alternate flow:**

1. The user logs in.
2. The user navigates to the List Employees interface.
3. The user checks the validity of the list of employees.
4. The user continues using the system.

**Functional requirements:**

1. See UC.5.0 Functional Requirements.
2. The system will ensure valid data displayed.

**Non-functional requirements:** 

1. See UC.5.0 Non-Functional Requirements.

***

###UC.6.0 - Manage User Data:

***

###UC.7.0 - Manage Shipment Data:

***

###UC.8.0 - Manage Role Data:

***