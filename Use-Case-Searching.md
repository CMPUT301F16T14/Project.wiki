##UC-SE01   
**Use case Name**: SearchRequests  
**User Story**: US04.01.01  US04.02.01 US04.04.01  
**Test case**: 
[testSearchRequestsByGeo()](https://github.com/CMPUT301F16T14/Project/blob/master/app/src/test/java/ca/ualberta/cs/linkai/beep/SearchingTest.java#L36)
[testSearchRequestsByKeyword()](https://github.com/CMPUT301F16T14/Project/blob/master/app/src/test/java/ca/ualberta/cs/linkai/beep/SearchingTest.java#L72)  
**Participating actor**: Driver  
**Goal**: Driver can browse and search for open requests  
**Trigger**: Driver chooses the search option  
**Precondition**: Driver has signed in **AND** System is online  
**Postcondition**: On success, the requests that meet the search conditions displayed    
**Basic Flow**:  
1. The system prompts the user to submit search conditions  
2. Driver submits search conditions  
3. System lists requests that meet the search conditions with its addresses  
**Exception**:  
Null   

##UC-SE01-A  
**Use case Name**: SearchRequestsByGeo  
**User Story**: US04.01.01 US04.05.01   
**Test case**: 
[testSearchRequestsByGeo()](https://github.com/CMPUT301F16T14/Project/blob/master/app/src/test/java/ca/ualberta/cs/linkai/beep/SearchingTest.java#L36)  
**Participating actor**: Driver  
**Goal**: Driver can browse and search for open requests by geo-location   
**Trigger**: Driver chooses the geographical search option   
**Precondition**: Driver wished to search requests by geo-location **AND** Driver has signed in **AND** System is online  
**Postcondition**: On success, the requests that meet the geographical search conditions displayed    
**Basic Flow**:  
1. The system prompts the user to submit geographical search conditions  
2. Driver submits geographical search conditions  
3. System lists requests that meet the geographical search conditions with its addresses   
**Exception**:  
3 If the geo-location does not exist  
3.1 System displays an error  
3.2 System returns to step 1   

##UC-SE01-B  
**Use case Name**: SearchRequestsByKeyword  
**User Story**: US04.01.01  
**Test case**: 
[testSearchRequestsByKeyword()](https://github.com/CMPUT301F16T14/Project/blob/master/app/src/test/java/ca/ualberta/cs/linkai/beep/SearchingTest.java#L72)   
**Participating actor**: Driver  
**Goal**: Driver can browse and search for open requests by keyword     
**Trigger**: Driver chooses the searching by keyword option   
**Precondition**: Driver wished to search requests by keyword  **AND** Driver has signed in **AND** System is online  
**Postcondition**: On success, the requests that meet the keyword-search conditions displayed    
**Basic Flow**:  
1. The system prompts the user to submit keyword-search conditions  
2. Driver submits keyword-search conditions  
3. System lists requests that meet the keyword-search conditions with its addresses   
**Exception**:  
Null   

   