## Login screen
```
------------------------------
    NaN Air flights system
------------------------------
Input your ID to login

Input: 
```
## Main menu
```
------------------------------
	Main Menu
------------------------------
   1. View Data
   2. Create Data
   3. Update Data
------------------------------
 (Input number from 1 to 3 or
 input q/Q to quit program)
 For if further information
 input "help".

Input: 
```
```
------------------------------
        View Data
------------------------------


1 View worker
2 View Airplane
3 View Flight routes
4 View Voyages
5 View Flight

Input number to access sublist 
Fx input "1" to access “View worker” sublist
Input "b" to go back or "m" to go to main menu

input: 
 
if input == 1:  
————————————————   
View worker 


1 View pilot
2 View other staff
3 View all staff
Input number to access sublist 
Fx input "1" to access ”View pilot” sublist
Input "b" to go back or "m" to go to main menu

input:   


if input for example 1:  
———————————————   
 View Pilot

please input Pilot´s name or SSN
for example 050400-2250


Input "b" to go back or "m" to go to main menu

input:   

——————————————   
Pilot information:
Name: jón jónsson
Number: 83838327
gmail: jon@nan.is
licence type: 1
available: False
eh meira info sem er úr pilot clasanum
```
## Bæta starfsmanni við vinnuferð

```
Update data
-----------------------------------------------

Input number to access sublist 
Fx input "1" for "Update Worker"
Input "b" to go back or "m" to go to main menu

Update Data Submenu 
-----------------------------------------------
1. Update Worker
2. Update Current Airplanes
3. Update Current Flights routes
4. Update Voyages
5. Update Flights

Input the Voyage ID you wish to change
Fx input "1" for "Update Worker"
Input "b" to go back or "m" to go to main menu

Voyage ID: 






Voyage ID: NA011

Input the number for the preferred action
Fx input "1" for "Add crew members"
Input "b" to go back or "m" to go to main menu

{Data]: {name here}
1. Add crew members
2. Add pilots
3. Remove crew members
4. Remove pilots
5. Cancel flight

Input: 




Current Crew members on voyage NA011
-----------------------------------------------
1. John Johnson, pilot
2. Lucas, flight attendant

Input social security number of employee to add without spaces
Fx input "1234561269" for John Newman
Input "b" to go back or "m" to go to main menu

Social security number: 




Current Crew members on voyage NA011
-----------------------------------------------
1. John Johnson, pilot
2. Lucas, flight attendant
3. John Newman, pilot

Input social security number of employee to add without spaces
Fx input "1234561269" for John Newman
Input "b" to go back or "m" to go to main menu

Social security number: ```



## Breyta upplýsingum starfsmanna


```Update data
-----------------------------------------------

Input number to access sublist 
Fx input "1" for "Update Worker"
Input "b" to go back or "m" to go to main menu

Update Data Submenu 
-----------------------------------------------
1. Update Worker
2. Update Current Airplanes
3. Update Current Flights routes
4. Update Voyages
5. Update Flights

Input: 





Update data
-----------------------------------------------

Input the the social security number of the 
worker you wish to change
Fx input "1234561269" to update John Newman
Input "b" to go back or "m" to go to main menu

Update Data Submenu 
-----------------------------------------------
1. Update Worker
2. Update Current Airplanes
3. Update Current Flights routes
4. Update Voyages
5. Update Flights

Social security number: 




Input the number for the preferred action
Fx input "1" to change home address
Input "b" to go back or "m" to go to main menu

Social security number: 1234561269

{John Newman}
1. Home address
2. Home phone number
3. Mobile phone number
4. E-mail address

Input: 






Input the new value
Fx input "Penny Lane 43" 
Input "b" to go back or "m" to go to main menu

Social security number: 1234561269

Old value: Rasberry Street 1

Input new Value: 





Input the new value
Fx input "Penny Lane 43" 
Input "b" to go back or "m" to go to main menu

Social security number: 1234561269

Old value: Penny Lane 43

Input new Value: 
```
## Create Data
```
Create Data
--------------------------------------------
  1. Create Worker
  2. Create Airplane
  3. Create Flight Route
  4. Create Voyage
  5. Create Flight
--------------------------------------------
Input choice:(b for Back, m for Main Menu)
```
```
1. Create Worker
--------------------------------------------
Please input the following information:
- Social Security Number:
- Name:
- Position:
- Address:
- Phone:
- Cellphone:
- Email:
- PlaneLicence:

Worker successfully created!

Prints out info on the created worker
--------------------------------------------
```
```
2. Create Airplane
--------------------------------------------
- PlaneReg:
- Manufacturer:
- Model:
- NumberOfSeats:
- Odometer:

Airplane successfully created!

Prints info on the created airplane
--------------------------------------------
```
```
3. Create Flight Route
--------------------------------------------
- Country:
- Airport:
- FlightDistance:
- TravelTime:
- EmergencyContact:
- EmergencyNumber:

Flight Route successfully created!

Prints the created flight route
--------------------------------------------
```
```
4. Create Voyage
--------------------------------------------
1. Create Voyage using existing flights
2. Create Voyage by creating 2 flights
Input choice:(b for Back, m for Main Menu)
--------------------------------------------


4.1. Create Voyage using existing flights
--------------------------------------------
- FlightOutID: int
- FlightBackID: int

Add Crew
- Main Pilot:
- Extra Pilot:
- Main Flight attendant:
Enter name to add another flight attendant(q to stop adding attendants):

Crew successfully Added!
Voyage successfully created!

Prints out Voyage info
--------------------------------------------


4.2. Create Voyage by creating 2 flights
--------------------------------------------
Flight 1
- Airplane:
- Origin:
- Destination:
- DepartureTime:

Flight 1 successfully created!

Flight 2
- DepartureTime:

Flight 2 successfully created!

Add Crew
- Main Pilot:
- Extra Pilot:
- Main Flight attendant:
Enter name to add another flight attendant(q to stop adding attendants):

Crew successfully Added!
Voyage successfully created!

Prints out Voyage Info
--------------------------------------------
```
```
5. Create Flight
--------------------------------------------
- Airplane:
- Origin:
- Destination:
- DepartureTime:

Flight successfully created!

Prints out the flight Info
--------------------------------------------
```




