##UC-ST01
**Use case Name**: DisplayRequestStatus  
**User Story**: US02.01.01  
**Test case**: 
[testDisplayRequestStatus()](https://github.com/CMPUT301F16T14/Project/blob/master/app/src/androidTest/java/ca/ualberta/project/cmput301f16t14/beep/StatusTest.java#L22)  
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