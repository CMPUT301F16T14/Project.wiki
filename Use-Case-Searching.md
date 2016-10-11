##UC-SE01   
**Use case Name**: SearchRequests  
**User Story**: US04.01.01  US04.02.01  
**Test case**: testSearchRequestsByGeo() testSearchRequestsByKeyword()  
**Participating actor**: Driver  
**Goal**: Driver can browse and search for open requests  
**Trigger**: Driver chooses the search option  
**Precondition**: User has logged in as a Driver  
**Postcondition**: On success, the requests that meet the search conditions displayed    
**Basic Flow**:  
1. The system prompts the user to submit search conditions  
2. Driver submits search conditions  
3. System lists requests that meet the search conditions  
**Exception**:  
Null  
**Includes**:  
UC-L01: LogIn  

--------------------------------------------
##UC-SE01-A  
**Use case Name**: SearchRequestsByGeo  
**User Story**: US04.01.01  
**Test case**: testSearchRequestsByGeo()   
**Participating actor**: Driver  
**Goal**: Driver can browse and search for open requests by geo-location   
**Trigger**: Driver chooses the geographical search option   
**Precondition**: User has logged in as a Driver and wished to search requests by geo-location  
**Postcondition**: On success, the requests that meet the geographical search conditions displayed    
**Basic Flow**:  
1. The system prompts the user to submit geographical search conditions  
2. Driver submits geographical search conditions  
3. System lists requests that meet the geographical search conditions  
**Exception**:  
3 If the geo-location does not exist  
3.1 System displays an error  
3.2 System returns to step 1  
**Includes**:  
UC-L01: LogIn  

--------------------------------------------------

##UC-SE01-B  
**Use case Name**: SearchRequestsByKeyword  
**User Story**: US04.01.01  
**Test case**: testSearchRequestsByKeyword()   
**Participating actor**: Driver  
**Goal**: Driver can browse and search for open requests by keyword     
**Trigger**: Driver chooses the searching by keyword option   
**Precondition**: User has logged in as a Driver and wished to search requests by keyword  
**Postcondition**: On success, the requests that meet the keyword-search conditions displayed    
**Basic Flow**:  
1. The system prompts the user to submit keyword-search conditions  
2. Driver submits keyword-search conditions  
3. System lists requests that meet the keyword-search conditions  
**Exception**:  
Null  
**Includes**:  
UC-L01: LogIn  



##UC 04.02.01

