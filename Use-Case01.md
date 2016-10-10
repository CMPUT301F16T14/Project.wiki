##UC 01.01.01 
**Use case Name**: RequestRides  
**Use case label**: UC01.01.01  
**User Story**: US01.01.01  
**Test case**: testRequest()   
**Participating actor**: rider  
**Goal**: Rider is able to request rides between two locations  
**Trigger**: Rider chooses the request option  
**Precondition**: Rider needs to know the address of the two locations  
**Postcondition**: Request order was placed  
**Basic Flow**:  
1. The system prompts the user to describe the start and end locations  
2. Rider submits the two locations  
3. System checks whether the two locations are valid   
4. System places the request on the request list  
**Exception**:  
3 If owner enters invalid locations  
3.1 System displays an error message  
3.2 System return to step 1

##UC 01.02.01
**Use case Name**: ShowCurrentRequests  
**Use case label**: UC01.02.01  
**User Story**: US01.02.01  
**Test case**: testShowCurrentRequests()   
**Participating actor**: rider  
**Goal**: Rider sees the current requests  
**Trigger**: Rider chooses to see the current requests which he has opened  
**Precondition**: Null  
**Postcondition**: On success, current requests displayed  
**Basic Flow**:  
1. System looks up the current requests list on the storage  
2. System lists the current requests  
**Exception**:  
1 If rider has not opened any request  
1.1 System displays a list empty message

##UC 01.03.01

##UC 01.04.01
**Use case Name**: CancelRequest  
**Use case label**: UC01.04.01  
**User Story**: US01.04.01  
**Test case**: testCancelRequest()   
**Participating actor**: rider  
**Goal**: Rider is able to cancel requests  
**Trigger**: Rider chooses the cancel requests option  
**Precondition**: Rider needs to know which requests he wants to cancel **AND** the user's app is in the current requests activity  
**Postcondition**: The target requests are canceled  
**Basic Flow**:  
1. System prompts for a selection  
2. Rider browers and selects requests he wants to cancel
3. System deletes the target requests from requests list  
**Exception**:  
Null  
**Includes**:  
UC 01.02.01: ShowCurrentRequests  


##UC 01.05.01
**Use case Name**: ContactDriver  
**Use case label**: UC01.05.01  
**User Story**: US01.05.01  
**Test case**: testContactDriver()   
**Participating actor**: rider  
**Goal**: Rider is able to contact the driver who accepted a request    
**Trigger**: Rider chooses the contact driver opinion  
**Precondition**: Rider's requests has been accepted by a driver **AND** and the driver has email or phone information in his profile  
**Postcondition**: On success, Rider reaches the driver he wants to contact  
**Basic Flow**:  
1. The system displays email address and phone number (if exists) of the driver, prompting for a selection  
2. Rider browses and selects a way to contact  
**Exception**:  
1 If there is no contact information of the driver  
1.1 System displays an error
1.2 ContactDriver activity exit

##UC 01.06.01
##UC 01.07.01
##UC 01.08.01





***

***
