##UC-OB01
**Use case Name**: ViewAcceptanceHistory  
**User Story**: US08.01.01  
**Test case**: 
[testViewAcceptanceHistory()](https://github.com/CMPUT301F16T14/Project/blob/master/app/src/androidTest/java/ca/ualberta/project/cmput301f16t14/beep/OfflineBehaviorTest.java#L32)  
**Participating actor**: Driver  
**Goal**: Driver can view acceptance histories  
**Trigger**: Driver chooses the acceptance history option  
**Precondition**: There are requests in list accepted by Driver  **AND** Driver has signed in  
**Postcondition**: On success, acceptance histories displayed  
**Basic Flow**:  
1. System scans all requests and lists acceptance histories of the Driver  
**Exception**:  
Null   

##UC-OB02
**Use case Name**: ViewRequestHistory   
**User Story**: US08.02.01  
**Test case**: 
[testViewRequestHistory()](https://github.com/CMPUT301F16T14/Project/blob/master/app/src/androidTest/java/ca/ualberta/project/cmput301f16t14/beep/OfflineBehaviorTest.java#L62)  
**Participating actor**: Rider  
**Goal**: Rider can view request histories   
**Trigger**: Rider chooses the request history option  
**Precondition**: There are requests in list made by Rider  **AND** Rider has signed in  
**Postcondition**: On success, request histories displayed  
**Basic Flow**:  
1. System scans all requests and lists request histories made by the Rider  
**Exception**:  
Null  
