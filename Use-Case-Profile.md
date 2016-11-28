##UC-P01  
**Use case Name**: CreateProfile  
**User Story**: US03.01.01  
**Test case**: 
[testCreateProfile()](https://github.com/CMPUT301F16T14/Project/blob/master/app/src/test/java/ca/ualberta/cs/linkai/beep/ProfileTest.java#L29)  
**Participating actor**: User  
**Goal**: User can create a profile  
**Trigger**: User first sign up an account  
**Precondition**: User must has a username and contact information **AND** System is online  
**Postcondition**: User's profile was created  
**Basic Flow**:  
1. The system prompts the user to submit an username and contact information  
2. User submits an username and contact information  
3. System creates and stores the profile  
**Exception**:  
3.1 If the username is not unique in the database  
3.1.1 System displays an error  
3.1.2 System returns to step 1  
3.2 If the phone number is non-numeric  
3.2.1 System displays an error  
3.2.2 System returns to step 1  
**Include**:  
UC-SI01: SignUp  

##UC-P02  
**Use case Name**: EditProfile  
**User Story**: US03.02.01 US03.04.01  
**Test case**: 
[testEditProfile()](https://github.com/CMPUT301F16T14/Project/blob/master/app/src/test/java/ca/ualberta/cs/linkai/beep/ProfileTest.java#L81)  
**Participating actor**: User  
**Goal**: User can edit a profile  
**Trigger**: User chooses the edit option  
**Precondition**: User has a profile **AND** User has a contact information he/she wants to change  **AND** User has signed in  **AND** System is online  
**Postcondition**: User's profile was edited  
**Basic Flow**:  
1. The system prompts the user to submit a new contact information  
2. User submits a new contact information  
3. System stores the modified profile  
**Exception**:  
Same as the exception in the UC03.01.01: CreateProfile  
**Includes**:  
UC-P01: CreateProfile  

##UC-P03    
**Use case Name**: ViewProfile  
**User Story**: US03.03.01  
**Test case**: 
[testViewProfile()](https://github.com/CMPUT301F16T14/Project/blob/master/app/src/test/java/ca/ualberta/cs/linkai/beep/ProfileTest.java#L129)  
**Participating actor**: User  
**Goal**: User can view a profile  
**Trigger**: User chooses a username presented for a thing  
**Precondition**: there is a username displayed on the screen  **AND** User has signed in  **AND** System is online  
**Postcondition**: On success, User's profile was displayed  
**Basic Flow**:  
1. The system displays the profile details  
**Exception**:  
Null  

##UC-P02-01  
**Use case Name**: EditProfileAboutVehicle  
**User Story**: US03.04.01  
**Test case**: 
[testEditProfileAboutVehicle()](https://github.com/CMPUT301F16T14/Project/blob/master/app/src/test/java/ca/ualberta/cs/linkai/beep/ProfileTest.java#L163)  
**Participating actor**: Driver  
**Goal**: Driver can provide details about his vehicle in his profile    
**Trigger**: Diver selects to enter detail about his vehicle   
**Precondition**: Driver has a profile **AND** Driver has a contact information he/she wants to change **AND** Driver wishes to enter detail about his vehicle **AND** Driver has signed in  **AND** System is online  
**Postcondition**: The vehicle detail in Driver's profile was edited  
**Basic Flow**:  
1. The system prompts the user to submit a detail about his vehicle  
2. Driver submits a vehicle detail information  
3. System stores the vehicle detail  
**Exception**:  
Same as the exception in the UC03.02.01: EditProfile  
**Includes**:  
UC-P01: CreateProfile  