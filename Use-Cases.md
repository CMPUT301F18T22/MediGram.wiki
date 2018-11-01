## Use Cases

## Project name: MediGram

## Team 22


---------------------------------------------------------------------------------------------------------------------
### **UC-01**  
|Use case name | Sign in  |
|------------- | :------ |
|Actors |   Patient   |
|       |Care provider|
|Goal   |  Log the user into APP and take them to their corresponding page  |
|Triggers | User starts the APP  
|Preconditions | All user has the APP installed
|       | Care provider has internet access (not necessary for the patient) |
|Postconditions  | Take the patient to patient page
|   | Take care provider to care provider page |
|    |Take the unregistered user to sign up page |
|Basic flow |1. Starts APP
|       | 2. Enter user ID |
|       | 2.1. If the user has no id, they can choose to sign up |
|       | 2.2 Click “create an account” button |
|       | 3. Click “Sign in” button |
|Exception  | 3: User ID not found
|       |3.1: Take the user to sign up page|

---------------------------------------------------------------------------------------------------------------------
### **UC-02** (US 03.01.01, US 03.01.02, US 03.01.03)  
|Use case name| Sign up new account |
| ------| :----|
|Actors  | New user |
|Goal |  User creates a new account   |
|Triggers| Create an account button in start page  |
|Preconditions| New user does not already have a user ID|
|Postconditions | New user ID created and saved by the APP |
|       | Take the user to start page |
|Basic flow|  1. Enter new user ID |
|       | 2. Enter email |
|       | 3. Enter phone number |
|       | 4. Choose a role from “patient” and “care provider” |
|       | 5. Click “Create an account” button |
|Exception |  1: User ID not valid (too short or already taken) |
|       | 1.1: Shows warning message to user |
|       | 1.2: Go back to Basic flow 1 |

---------------------------------------------------------------------------------------------------------------------
### **UC-03**(US 03.02.01)    
|Use case name| View profile |
| ---- | :--- |
|Actors | Patient |
|Goal|  Review patient profile, the patient can select a specific body area to see its problems  |
|Triggers | “Sign in” button in start page |
|Preconditions | Patient is signed in |
| Postconditions | If patient sign out, take patient to start page|
|       | If patient search a problem, take the patient to view problem page |
|       | If patient edit profile, a keyboard pops up and the user can type in new information |
|Basic flow | 1. The patient reads the page
|       |   2. Review profile
|       |   3. Reads body map
|      | 4. Patient clicks one of the buttons/text input box
|       | 4.1. Click “sign out” button to log out and go back to sign in page
|       | 4.2. Click “edit” button to edit user profile
|       | 4.3. Enter a body area keyword and click “search” button to search specific problems |
|Exception| 4.3: User input invalid (no such keyword) |
|       | 4.3.1: Enter again |

---------------------------------------------------------------------------------------------------------------------
### **UC-04** (US 01.02.01, US 02.09.01)  
|Use case name| View problem list |
| ------ | :----- |
|Actors | Patient |
|Goal | Show list of problems with titles, dates, and number of records |
|Triggers | “Search” button in patient home page |
|Preconditions | Patient entered valid body area keyword |
|Postconditions | New problem is added
|       | Existing problem is edited
|       | Search an existing problem
|       | Show records of a problem
|       | A problem is deleted
|       | A daily reminder is added
|Basic flow| 1. Read the history of problems
|       | 2. Make a decision
|       | 2.1. Add a new problem by clicking plus button
|       | 2.2. Edit a problem by holding press on the problem icon, and choose “edit problem” option in the pop up menu
|       | 2.3. Search problem(s) by typing keywords in the search box (nothing shows up if no matching results)
|       | 2.4. View records of a problem by clicking on the problem icon
|       | 2.5. Delete a problem by holding press on the problem icon, and choose “delete problem” option in the pop-up menu
|       | 2.6. Add a daily reminder by holding press on the problem icon, and choose “add daily reminder” option in the pop-up menu
Exception | 
---------------------------------------------------------------------------------------------------------------------
### **UC-05** (US 01.01.01, US 01.01.02, US 01.01.03, US 09.03.01, US 11.03.01)  
|Use case name| Add problem
|--- |:----|
|Actors| Patient
|Goal| Add a new problem with title, date & time, and description
|Triggers| Plus button in patient’s problem viewing page
|Preconditions|
|Postconditions | A new problem is added to the list of problems
|Basic flow | 1. Enter a problem title
|       | 2. Set date & time with pop-up calendar and clock
|       | 3. Write a description of the problem
|       | 4. Confirm changes
|       | 5. New problem added to the list of problems
|       | 6. Add at least two pictures 
|Exception| 1: Problem title too long (limit 30 chars)
|       | 1.1: Go back to flow 1, choose another title
|       | 3: Description too long (limit 300 chars)
|       | 3.1: Go back to flow 3, write description again
|       | 6: Less than 2 pictures or picture size too big
|       | 6.1: Ask the user to re-add

---------------------------------------------------------------------------------------------------------------------
### **UC-06** (US 01.01.02, US 01.01.03, US 01.03.01, US 09.03.01, US 11.03.01)  
Use case name| Edit problem
-----|:----
Actors | Patient
Goal | Make a change on an existing problem
Triggers | “edit” button for a problem
Preconditions | There is at least one problem
Postconditions | Edited problem updated to the list of problems
Basic flow | 1. Edit title
|     | 2. Edit date & time
|     | 3. Edit description
|     | 4. Edit pictures
|     | 5. Confirm changes
|     | 6. Problem updated
Exception | 1: Problem title too long
|     | 1.1: Go back to flow 1, choose another title
|     | 3: Description too long
|     | 3.1: Go back to flow 3, write description again
|     | 4: Less than 2 pictures or picture size too big
|     | 4.1: Ask the user to re-add
--------------------------------------------------------------------------------------------------------------------
### **UC-07** (US 04.01.01, US 04.02.01, US 04.03.01)  
Use case name | Search problem
|----|:----|
Actors | Patient
Goal | Search a problem from the list of problems
Triggers | Press enter key after typing the problem’s keyword(s) in the text input box at the top
Preconditions |
Postconditions | Problems matching with keywords shown in the list
Basic flow | 1. User taps on the search box
|     | 2. Enter keywords (can include geo-location/body-location keywords)
|     | 3. Press “enter” key on the virtual keyboard
|     | 4. Search results show up (nothing shows up if no matching problems)
Exception|
--------------------------------------------------------------------------------------------------------------------
### **UC-08** (US 02.01.01, US 10.03.01, US 11.01.01)  
Use case name | View record list
|-----|:----|
Actors | Patient
Goal | View list of records of a problem
Triggers | Click on a problem icon in UC-P-02
Preconditions | There is at least one problem
Postconditions | Slideshow mode
|     | One specific record is shown
|     | A new record added
|     | Geo-locations for all records shown
|     | Details of one specific record shown
Basic flow | 1. User reads the list of records
|     | 2. User can make a decision
|     | 2.1. User can use slideshow mode by clicking the “slideshow” button
|     | 2.2. User can go to one record by clicking on record icon and can see its geo-location on a map
|     | 2.3. User can add a record by clicking add record button (UC-P-08)
|     | 2.4. User can see geo-locations for all records by clicking the map button
|     | 2.5. User can see details of one record by clicking on the record icon (UC-P-11)
Exception |
---------------------------------------------------------------------------------------------------------------------
### **UC-09** (US 01.04.01)  
Use case name | Delete problem
|----|:---|
Actors | Patient
Goal | Delete a problem from the list of problems
Triggers | “delete problem” option in the pop-up menu after holding press on a problem in problem viewing page
Preconditions | At least one problem is in the list
Postconditions | The problem selected is deleted from the list
Basic flow | 1. Hold press a problem on the list
|     | 2. Click “delete problem” option in the pop-up menu
Exception |
--------------------------------------------------------------------------------------------------------------------
### **UC-10** (US 01.01.02, US 01.01.03, US 01.05.01, US 02.02-06.01, US 02.08.01, US 09.01.02, US 09.03.01, US 10.01.01, US 11.02.01)  
Use case name | Add record 
----|:----
Actors | Patient
Goal | Add a detailed record to a problem
Triggers | Add record button in record viewing page
Preconditions | Current record is in the scope of a problem
Postconditions | A new record with a title, body location, picture, geo-location, date & time, and description is added to the record list
Basic flow | 1. Click add record button
|     | 2. Enter the title
|     | 3. Choose to add picture(s) that indicate a specific part on body location photo
|     | 4. Take a photo
|     | 5. Indicate body location number.
|     | 6. Add geo-location
|     | 7. Add date & time
|     | 8. Write a description
|     | 9. Confirm changes
|     | 10. New record added
Exception | 2: Title too long
|     | 2.1: Re-enter tile
|     | 4: The total number of photos more than 10 or photo size exceeds 65536 kb
|     | 4.1: Refuse to save the photo
|     | 5: User input body location not found
|     | 5.1: Re-enter a body location
|     | 8: Description too long
|     | 8.1: Go flow 8
--------------------------------------------------------------------------------------------------------------------
### **UC-11** (US 10.01.01, US 01.01.02, US 01.01.03, US 09.01.02, US 09.03.01)  
Use case name | Edit record
---|:---
Actors | Patient
Goal | Make change(s) to an existing record
Triggers | “edit” button on the record icon in record viewing page
Preconditions | There is at least one record in the record list
Postconditions | Edited record with new information is updated
Basic flow | 1. Click on the edit record button
|     | 2. Edit title (user may leave it unchanged)
|     | 3. Edit picture/photo that indicates a specific part on body location photo
|     | 4. Edit geo-location (user may leave it unchanged)
|     | 5. Edit date & time (user may leave it unchanged)
|     | 6. Edit comment  (user may leave it unchanged)
|     | 7. Confirm changes
|     | 8. Record updated
Exception | 2: Title too long
|     | 2.1: Go 2 in Basic flow again
|     | 3: Total number of photos more than 10 or photo size exceeds 65536 kb
|     | 3.1: Refuse to save the photo
|     | 6: Comment too long
|     | 6.1: Do flow 6 again
--------------------------------------------------------------------------------------------------------------------
### **UC-12** (US 04.01.01, US 04.02.01, US 04.03.01)  
Use case name | Search record
----|:----
Actors | Patient
Goal | Search a record from the list of record
Triggers | Enter the record’s keyword in the text input box at the top
Preconditions |
Postconditions | Records matching with keywords shown in the list
Basic flow | 1. User press on the search box
|     | 2. Enter keywords (can include geo-location/body-location keywords)
|     | 3. Press “enter” key on the virtual keyboard
|     | 4. Searching results show up (nothing shows up if no matching records)
Exception |
--------------------------------------------------------------------------------------------------------------------
### **UC-13** (US 02.04.01, US 09.02.01, US 09.03.01, US 10.01.01, US 10.02.01, US 11.04.01)  
Use case name | View one record
----|:----
Actors | Patient
Goal | See details of one record
Triggers | Clicking on a record in record viewing page
Preconditions | There is at least one record in the list of records
Postconditions | Add a photo and select corresponding body location
|     | Gallery of patient’s body location pictures
|     | Add comment dialog
|     | Add geo-location
Basic flow | 1. Add a comment by clicking add comment button
|     | 2. Add a picture
|     | 3. Select body location
|     | 4. See timestamp
|     | 5. Add geo-locations
|     | 6. See gallery of pictures (up to 10 pictures, each under 65536 kb in size)
|     | 7. Read care provider’ comment(s)
Exception | 2: Picture too big in size or more than 10 pictures in total
|     | 2.1: Refuse to add the picture
--------------------------------------------------------------------------------------------------------------------
### **UC-14**  (US 06.01.01)
Use case name | View patient
----|:----
Actors | Care providers
Goal | The care provider can view the list of patients that he is assigned to
Triggers | Care provider is logged in
Preconditions | Internet access
Postconditions | If the add button is clicked, take the care provider to add patient page
|    | If some keywords are typed in the searching bar, take the care provider to UC-C-02
Basic flow | 1. The care provider logged in 
|    | 2. The system will show the searching bar at the top of the screen and provide the list of patient names with the edit button and a add patient button on the button to the user
Exception | 
---------------------------------------------------------------------------------------------------------------------
### **UC-15**  (US 07.01.01)
Use case name | Add patient 
----|:----
Actors | Care provider
Goal | Care provider can add a new patient to his list of assigned patient
Triggers | Care provider click the add button on the right side of the screen(UC-C-01)
Preconditions | The system will pop up a new activity that allow the care provider to add a patient
Postconditions | After the system received the input from the user, it append the new information into care provider’s list.
|    | The care provider will have the the patient USER ID showing  on view patient (UC-C-01)
Basic flow | 1. The care provider click on the add button in view patient (UC-C-01)
|    | 2. The system generate a new activity that allow the care provider to input Patient User ID
|    | 3. The care provider input these informations
|    | 4. The system generate a new tag for the new patient in the view patient screen (UC-C-01)
Exception | 1. The minimum user id should be at least 8 characters
|    | 2. The description should be no more than 300 words otherwise the information will not be solved
---------------------------------------------------------------------------------------------------------------------
### **UC-16**     (US 07.01.02 )
Use case name | Browse patient problems 
----|:----
Actors | Care provider
Goal | The care provider will find the target patient by typing the user id in the searching bar and browse the patient problems
Triggers | The care provider starts to type in the searching bar
Preconditions | There is a list of patient who have already assign to the care provider
Postconditions | Display the target patient
Basic flow | 1. The care provider type the target patient’s user id in the searching bar
|    | 2. The system finds the target patient and display him on the top of the list
|    | 3. The care provider click the target patient 
|    | 4. The system will show the contact information including the email and phone number of the patient
|    | 5. The care provider click view problem
|    | 6. A list of the problem that the patient has
|    | 7. For specific problems, the care provider will type the keywords for the problem 
|    | 8. The system will find the specific problem
|    | 9. The care provider click into the problem
|    | 10. The system display information includes GPS location and the picture
Exception |
---------------------------------------------------------------------------------------------------------------------
### **UC-17**  (US 07.01.03 )
Use case name | Add comment records to patient problems  
----|:----
Actors | Care provider
Goal | The care provider will be able to add comment to patient's problem
Triggers | The care provider find the specific problem he wants to comment
Preconditions | The patient has new record updated
Postconditions | The record of the patient will be updated and then the system will pop a message to indicate the patient that his record has been commented
Basic flow | 1. The care provider noticed that there is a new record to be commented after he find the specific problems
|    | 2. The care provider click the problem that needs to be commented
|    | 3. The system will show all the record of the problem in a list and pop up a window which ask the care provider to type in comment
|    | 4. The care provider type his comment and submit the comment
|    | 5. The system update the comment to the list of the problem
Exception | 
---------------------------------------------------------------------------------------------------------------------
### **UC-18** (US 04.01.01,US 04.02.01,US 04.03.01)  
Use case name | search problem
----|:----
Actors | Care provider 
Goal | Search problems and records according to specific keywords
Triggers | When the care provider start to type in the searching bar
Preconditions | There is a search function based on geo locations and body parts
Postconditions | problems matching with keywords shown in the list
Basic flow | 1. The care provider type in the searching box with keywords (can include geo-location and body parts for problem and records keywords)
|    | 2. The system  pops up the problem or the records which matches the keywords
Exception | 
---------------------------------------------------------------------------------------------------------------------
### "Wow" Factor
A nice UI for the paper-cut-out-doll view in selecting body parts for the records, with numbered body map for precise body location for records.

### Note:
US 08.01.01 is not explicitly written in any use cases above, but it’s implicitly implemented by not adding a precondition of internet access for patient’s use cases.


