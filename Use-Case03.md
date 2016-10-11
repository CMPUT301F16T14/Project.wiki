##UC 03.01.01  
**Use case Name**: CreateProfile  
**Use case label**: UC03.01.01  
**User Story**: US03.01.01  
**Test case**: testCreateProfile()   
**Participating actor**: User  
**Goal**: User can create a profile  
**Trigger**: User first sign up an account  
**Precondition**: User must has a username and contact information    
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

##UC 03.02.01  
**Use case Name**: EditProfile  
**Use case label**: UC03.02.01  
**User Story**: US03.02.01  
**Test case**: testEditProfile()  
**Participating actor**: User  
**Goal**: User can edit a profile  
**Trigger**: User chooses the edit option  
**Precondition**: User has a profile **AND** User has a contact information he/she wants to change  
**Postcondition**: User's profile was edited  
**Basic Flow**:  
1. The system prompts the user to submit a new contact information  
2. User submits a new contact information  
3. System stores the modified profile  
**Exception**:  
Same as the exception in the UC03.01.01: CreateProfile  
**Includes**:  
UC03.01.01: CreateProfile  

##UC 03.03.01   
**Use case Name**: ViewProfile  
**Use case label**: UC03.03.01  
**User Story**: US03.03.01  
**Test case**: testViewProfile()   
**Participating actor**: User  
**Goal**: User can view a profile  
**Trigger**: User chooses a username presented for a thing  
**Precondition**: there is a username displayed on the screen  
**Postcondition**: On success, User's profile was displayed  
**Basic Flow**:  
1. The system displays the profile details  
**Exception**:  
Null  
