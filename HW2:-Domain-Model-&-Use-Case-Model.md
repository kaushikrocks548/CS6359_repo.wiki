# DOMAIN MODEL #

List of Revised Functional Requirements
---------------------------------------

| FR# | Description           | Priority#  |
| ----| ------------------- | --------- |
| FR1 | The customers must be able to rent the available cars from their mobile, browser, or any device of their choice.  | 2 |
| FR2 | The customer must be allowed to select the duration for which they want to book the car.  | 5 | 
| FR3 | The customer must get an invoice stating the overall cost breakdown along with the taxes. | 6 |
| FR4 | The customer must have the option to include a maintenance or service contract for the rental unit. | 7 |
| FR5 | The customer must be able to view the availability of the models (at least 10000 models and 1000 brands) <br/> a) Available model at all locations <br/> b) Available models based on time and date | 1 |
| FR6 | The customer must be able to raise a dispute | 9 |
| FR7 | The system must perform live backups and archive the data properly to make sure that the system experiences minimum downtime. | 10 |
| FR8 | The customer must be able to modify their trip/booking 2 hours prior to the start time. | 3 |
| FR9 | The customer must get an accurate and consistent estimate of all the expenses that they will incur based on the Model, duration, location, and type of car they are booking. | 4 |
| FR10 | The customer must be able to view the contact support number and email | 8 |

Brainstorming Results
----------------------

| Noun | Verb  | Verb/Noun/Phrase  |
| ----| ------------------- | --------- |
| Customer | rents | car |
| Customer | views | Invoice |
| Customer | Includes | Contract |
| Customer | views | car availability |
| Customer | logs into | application |
| Customer | gets | cost estimate |
| Customer | modifies | Booking |
| Customer | Contacts | Customer Support |
| Customer | creates | Dispute |
| Car | | |
| Invoice | | |
| Contract | | |
| Employee | | |
| Dispute | | |

Classification Results
-----------------------

Classes/Attributes
------------------

Classes | Attributes |
-------|-------------|
Customer | Customer Number<br/> Name <br/> Age <br/> Address <br/> Phone Number <br/> Email <br/> Driving License |
Car | Car ID <br/> Make <br/> Model <br/> Serial No_ <br/> License Plate Number <br/> isAvailable <br/> Location |
Booking | Booking ID <br/> Duration <br/> Car ID(s) <br/> Estimated Amount <br/> Invoiced Amount |
Invoice | Invoice Number <br/> Customer Number <br/> Cars ID(s) <br/> Amount Charged |
Contract | Contract Number <br/> Type <br/> Frequency <br/> Amount |
Employee | Employee Number <br/> Position </br> Name <br/> Age <br/> Address <br/> Phone Number <br/> Email <br/> |
Dispute | Dispute Number <br/> Customer Number <br/> Booking ID <br/> Dispute Reason <br/> Dispute Description |

Associations
-------------

| Noun | Association | Noun / Association Class |
| -----|-------------|-----|
| Customer | Rents | Car |
| Customer | views | Invoice |
| Customer | Includes | Contract |
| Customer | sees | Car |
| Customer | modifies | Booking |
| Customer | Contacts | Customer Support |
| Customer | creates | Dispute |

DOMAIN MODEL
------------

![Domain Model](https://user-images.githubusercontent.com/41428751/225510618-3145e958-8414-4dc9-9190-faa3f299ab6d.jpg)

# USE CASE MODEL #

ABSTRACT USE CASES
------------------

| ID | ABSTRACT USE CASE |
|----|-------------------|
| UC1 | Check Car Availability |
| UC2 | Book a Car |
| UC3 | Create a Dispute |
| UC4 | Get the Invoice |
| UC5 | Include Contract |
| UC6 | Edit Rent a Car Reservation |

HIGH-LEVEL USE CASES
---------------------

| ID | HIGH - LEVEL USE CASE |
|----|-----------------------|
| UC1 | TUCBW: This use case begins when the customer clicks on "Availability" feature <br/> TUCEW: This use case ends when the customer sees the list of available cars and other details |
| UC2 | TUCBW: This use case begins when the customer selects a car from the list of available ones <br/> TUCEW: This use case ends when the customer sees a message saying that the booking is successful |
| UC3 | TUCBW: This use case begins when the customer clicks on the "Raise a Dispute" button <br/> TUCEW: This use case ends when the customer gets a message saying that the dispute has been sent to the company |
| UC4 | TUCBW: This use case begins when the customer clicks on the button "Show the Invoice" button <br/> TUCEW: This use case ends when the customer is able to see the invoice and the costs |
| UC5 | TUCBW: This use case begins when the customer clicks on the '+' sign to add a contract. <br/> TUCEW: This use case ends when the customer gets the invoice of the contract being added |
| UC6 | TUCBW: This use case begins when the customer clicks on the "Modify Booking" button <br/> TUCEW: This use case ends when the customer is able to see the modified booking details reflected in his booking. |

EXPANDED USE CASE (MAIN SUCCESS SCENARIO)
-----------------------------------------

**UC6**: Edit Rent a Car Reservation <br/>
*Precondition*: The customer should have booked a car and is able to see the invoice generated for that particular booking

| Actor: Customer | Car Rental System |
|-----------------|-------------------|
| 1. TUCBW: This use case begins when the customer clicks on the "Modify Booking" button | 2. The system gets the request and pops up the window to modify the details of the booking |
| 3. The customer fills out the different fields to change and clicks on submit | 4. The system receives the request and modifies the booking and stores the information |
| 5. TUCEW: This use case ends when the customer is able to see the modified booking details reflected in his booking. | |

Use Case Diagram
----------------

![Use Case Model Updated](https://user-images.githubusercontent.com/41428751/225514243-8dd3b561-b7d6-4bd8-8f8f-0ae52a25489b.jpg)


Functional Requirement and Usecase Traceability Matrix
------------------------------------------------------

**Traceability Matrix**

| Requirement ID | Requirement Priority | UC1 | UC2 | UC3 | UC4 | UC5 | UC6 |
|----------------|----------------------|-----|-----|-----|-----|-----|-----|
| FR1 | 2 | N | Y | N | N | N | N |
| FR2 | 5 | N | N | N | N | N | N |
| FR3 | 6 | N | N | N | Y | N | N |
| FR4 | 7 | N | N | N | N | Y | N |
| FR5 | 1 | Y | N | N | N | N | N |
| FR6 | 9 | N | N | Y | N | N | N |
| FR7 | 10 | N | N | N | N | N | N |
| FR8 | 3 | N | N | N | N | N | Y |
| FR9 | 4 | N | N | N | N | N | N |
| FR10 | 8 | N | N | N | N | N | N |
| | Use Case Score | 1 | 2 | 9 | 6 | 7 | 3 |