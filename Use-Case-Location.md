##UC-L01   
**Use case Name**: ViewRequestRoute  
**User Story**: US10.02.01    
**Test case**: testViewRequestRoute()    
**Participating actor**: Driver  
**Goal**: Driver can view start and end geo location on a map for a request    
**Trigger**: Driver chooses the view route option  
**Precondition**: User has logged in as a Driver **AND** Driver has searched for available requests  
**Postcondition**: On success, the start and end geo locations for the target request displayed    
**Basic Flow**:  
1. System displays the start and end geo locations for the target request  
**Exception**:  
Null  
**Includes**:  
UC-SE01: SearchRequests  