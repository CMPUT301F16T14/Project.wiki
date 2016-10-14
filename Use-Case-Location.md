##UC-L01   
**Use case Name**: ViewRequestRoute  
**User Story**: US10.02.01    
**Test case**: 
[testViewRequestRoute()](https://github.com/CMPUT301F16T14/Project/blob/master/app/src/androidTest/java/ca/ualberta/project/cmput301f16t14/beep/LocationTest.java#L21)  
**Participating actor**: Driver  
**Goal**: Driver can view start and end geo location on a map for a request    
**Trigger**: Driver chooses the view route option  
**Precondition**: Driver has searched for available requests  **AND** Driver has signed in  **AND** System is online  
**Postcondition**: On success, the start and end geo locations for the target request displayed    
**Basic Flow**:  
1. System displays the start and end geo locations for the target request  
**Exception**:  
Null  
**Includes**:  
UC-SE01: SearchRequests  