##UC 01.01.01 
**Use case Name**: RequestRides  
**Use case label**: UC01.01.01  
**Use Story**: US01.01.01  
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
3. System places the request on the request list  
**Exception**:  
3 If owner enters invalid locations  
3.1 System displays an error message  
3.2 System return to step 1

##UC 01.02.01
**Use case Name**: ShowCurrentRequestsList  
**Use case label**: UC01.02.01  
**Use Story**: US01.02.01  
**Test case**: testShowCurrentRequestsList()   
**Participating actor**: rider  
**Goal**: Rider sees the current requests list  
**Trigger**: Rider chooses to see the current requests which he has opened  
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

##UC 01.03.01
##UC 01.04.01
##UC 01.05.01
##UC 01.06.01
##UC 01.07.01
##UC 01.08.01




