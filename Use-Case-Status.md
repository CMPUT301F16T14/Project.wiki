##UC-ST01
**Use case Name**: DisplayRequestStatus  
**User Story**: US02.01.01  
**Test case**: testDisplayRequestStatus()   
**Participating actor**: User (rider or driver)  
**Goal**: User can see the status of a request which he involved in  
**Trigger**: User chooses the status option  
**Precondition**: User involves in at least a request **AND** User has signed in **AND** System is online  
**Postcondition**: On success, status displayed  
**Basic Flow**:  
1. System lists all the requests of the user, prompting for a selection  
2. User browses and selects a request where he wants to check status    
3. System displays the status of the target request     
**Exception**:  
Null  