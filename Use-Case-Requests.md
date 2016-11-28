##UC-R01
**Use case Name**: RequestRides  
**User Story**: US01.01.01  US08.03.01 US10.01.01 US10.02.01  
**Test case**:  
[testRequestRide()](https://github.com/CMPUT301F16T14/Project/blob/master/app/src/test/java/ca/ualberta/cs/linkai/beep/RequestsTest.java#L35)
[testRequestRideOffline()](https://github.com/CMPUT301F16T14/Project/blob/master/app/src/test/java/ca/ualberta/cs/linkai/beep/RequestsTest.java#L69)
[testRequestByLocations()](https://github.com/CMPUT301F16T14/Project/blob/master/app/src/test/java/ca/ualberta/cs/linkai/beep/RequestsTest.java#L115)
[testViewRequestRoute()](https://github.com/CMPUT301F16T14/Project/blob/master/app/src/test/java/ca/ualberta/cs/linkai/beep/LocationTest.java#L22)  
**Participating actor**: rider  
**Goal**: Rider is able to request rides between two locations on map  
**Trigger**: Rider chooses the request option  
**Precondition**: Rider needs to know the address of the two locations **AND** Rider has signed in  
**Postcondition**: Request order was placed  
**Basic Flow**:  
1. The system prompts the user to pick a start and end locations  
2. Rider picks two locations  
3. System places the request on the request list  
**Exception**:  
3.1 If owner enters invalid locations  
3.1.1 System displays an error message  
3.1.2 System returns to step 1  
3.2 If the Rider is offline  
3.2.1 Add the request to the pending list  
3.2.2 System continuously checks whether the system is back online  
3.2.3 If the system is online, push the pending list to the server  

##UC-R02
**Use case Name**: ShowCurrentRequests  
**User Story**: US01.02.01  
**Test case**: 
[testRequestRide()](https://github.com/CMPUT301F16T14/Project/blob/master/app/src/test/java/ca/ualberta/cs/linkai/beep/RequestsTest.java#L35)     
**Participating actor**: rider  
**Goal**: Rider sees the current requests  
**Trigger**: Rider chooses to see the current requests which he has opened  
**Precondition**: Rider has signed in **AND** System is online  
**Postcondition**: On success, current requests displayed  
**Basic Flow**:  
1. System looks up the current requests list on the storage  
2. System lists the current requests  
**Exception**:  
1 If rider has not opened any request  
1.1 System displays a list empty message  

##UC-R04 
**Use case Name**: CancelRequest  
**User Story**: US01.04.01  
**Test case**: 
[testCancelRequest()](https://github.com/CMPUT301F16T14/Project/blob/master/app/src/test/java/ca/ualberta/cs/linkai/beep/RequestsTest.java#L131)  
**Participating actor**: rider  
**Goal**: Rider is able to cancel requests  
**Trigger**: Rider chooses the cancel requests option  
**Precondition**: Rider needs to know which requests he wants to cancel **AND** the user's app is in the current requests activity **AND** Rider has signed in **AND** System is online  
**Postcondition**: The target requests are canceled  
**Basic Flow**:  
1. System prompts for a selection  
2. Rider browses and selects requests he wants to cancel  
3. System deletes the target requests from requests list  
**Exception**:  
Null  
**Includes**:  
UC-R02: ShowCurrentRequests  


##UC-R05
**Use case Name**: ContactDriver  
**User Story**: US01.05.01  
**Test case**: 
[testContactDriver()](https://github.com/CMPUT301F16T14/Project/blob/master/app/src/test/java/ca/ualberta/cs/linkai/beep/RequestsTest.java#L169)  
**Participating actor**: rider  
**Goal**: Rider is able to contact the driver who accepted a request    
**Trigger**: Rider chooses the contact driver option  
**Precondition**: Rider's requests has been accepted by a driver **AND** and the driver has email or phone information in his profile **AND** Rider has signed in **AND** System is online  
**Postcondition**: On success, Rider reaches the driver he wants to contact  
**Basic Flow**:  
1. The system displays email address and phone number (if exists) of the driver, prompting for a selection  
2. Rider browses and selects a way to contact  
3. The system opens the phone or email application on the phone
**Exception**:  
1 If there is no contact information of the driver  
1.1 System displays an error  
1.2 ContactDriver function exit  

##UC-R06
**Use case Name**: EstimateFare   
**User Story**: US01.06.01  
**Test case**: 
[testEstimateFare()](https://github.com/CMPUT301F16T14/Project/blob/master/app/src/test/java/ca/ualberta/cs/linkai/beep/RequestsTest.java#L188)  
**Participating actor**: rider  
**Goal**: Rider is able to get an estimate of a fair fare of a request   
**Trigger**: Rider chooses the estimate option  
**Precondition**: The system has a start and an end to estimate **AND** Rider has signed in **AND** System is online  
**Postcondition**: On success, estimated fare displayed  
**Basic Flow**:  
1. The system calculates a fair fare  
2. The system displays the fare  
**Exception**:  
1 If the start and end are located in the same place, fare equals to zero  
1.1 System displays an error message  
1.2 EstimateFare function exit  

##UC-R07
**Use case Name**: ConfirmCompletion  
**User Story**: US01.07.01  
**Test case**: 
[testConfirmCompletion()](https://github.com/CMPUT301F16T14/Project/blob/master/app/src/test/java/ca/ualberta/cs/linkai/beep/RequestsTest.java#L200)  
**Participating actor**: rider  
**Goal**: Rider is able to confirm the completion of a request and enable payment  
**Trigger**: Rider chooses the confirm option  
**Precondition**: Rider has a request in progress **AND** Rider has signed in **AND** System is online  
**Postcondition**: On success, the completion of a request has been confirmed, payment is paid  
**Basic Flow**:  
1. System set the status of the request to "completed", and prompts the rider to choose a payment option  
2. Rider browses and selects a payment option  
3. System completes the payment  
**Exception**:  
3 The rider has insufficient funds  
3.1 System displays an error  
3.2 System returns to step 2  
**Includes**:  
UC-R01: RequestRides  

##UC-R08
**Use case Name**: ConfirmDriverAcceptance  
**User Story**: US01.08.01  
**Test case**: 
[testConfirmDriverAcceptance()](https://github.com/CMPUT301F16T14/Project/blob/master/app/src/test/java/ca/ualberta/cs/linkai/beep/RequestsTest.java#L228)  
**Participating actor**: rider  
**Goal**: Rider is able to choose from a list of acceptances   
**Trigger**: Rider chooses the accept option  
**Precondition**: Rider's request has at least one available acceptance **AND** Rider has signed in **AND** System is online  
**Postcondition**: On success, the rider accepts only one offer  
**Basic Flow**:  
1. The system lists available acceptances, prompting for a selection  
2. Rider browses and selects an offer  
3. The system confirms the acceptance  
**Exception**:  
1. If there are no available acceptances  
1.1 System displays an error  
1.2 ConfirmDriverAcceptance function exit  
3. If the driver is no longer available  
3.1 System displays an error  
3.2 System returns to step 1  

##UC-R09
**Use case Name**: DisplayDriverVehicleDescription   
**User Story**: US01.09.01  
**Test case**: 
[testDisplayDriverVehicleDescription()](https://github.com/CMPUT301F16T14/Project/blob/master/app/src/test/java/ca/ualberta/cs/linkai/beep/RequestsTest.java#L246)  
**Participating actor**: rider  
**Goal**: Rider is able to get a description of the driver's vehicle   
**Trigger**: Rider chooses the vehicle detail option  
**Precondition**: Driver has entered his vehicle detail **AND** Rider's request has been accepted by at least one driver **AND** Rider has signed in **AND** System is online  
**Postcondition**: On success, the vehicle detail displayed  
**Basic Flow**:  
1. The system searches the vehicle detail online   
2. The system displays the vehicle detail  
**Exception**:  
Null   

##UC-R10
**Use case Name**: ViewDriverRating  
**User Story**: US01.10.01  
**Test case**: 
[testViewDriverRating()](https://github.com/CMPUT301F16T14/Project/blob/master/app/src/test/java/ca/ualberta/cs/linkai/beep/RequestsTest.java#L169)  
**Participating actor**: rider  
**Goal**: Rider is able to see some summary rating of the drivers who accepted his offers    
**Trigger**: Rider chooses the view Driver Rating option    
**Precondition**: Rider's requests has been accepted by a driver **AND** Rider has signed in **AND** System is online      
**Postcondition**: On success, Rider get the summary rating of the drivers who accepted his offers     
**Basic Flow**:    
1. The system calculates a summary rating for each drivers who accepted Rider's offers  
2. The system displays the summary rating  
**Exception**:  
1 If the driver has never been rated before  
1.1 System displays a message to show the driver is new  

##UC-R11  
**Use case Name**: RateDriver  
**User Story**: US01.11.01  
**Test case**: 
[testRateDriver()](https://github.com/CMPUT301F16T14/Project/blob/master/app/src/test/java/ca/ualberta/cs/linkai/beep/RequestsTest.java#L169)  
**Participating actor**: rider  
**Goal**: Rider is able to rate a driver for his/her service    
**Trigger**: Rider chooses the Rating Driver option  
**Precondition**: The request is complete **AND** Rider has signed in **AND** System is online  
**Postcondition**: On success, Rider rates a driver for his/her service   
**Basic Flow**:  
1. The system promotes Rider to rate the driver of that request  
2. Rider rates the Driver   
3. The system upload the rating to server   
**Exception**:  
Null  
***

