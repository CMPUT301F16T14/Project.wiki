##UC-A01
**Use case Name**: AcceptRequest  
**User Story**: US05.01.01  US01.03.01  US08.04.01  
**Test case**: 
[testAcceptRequest()](https://github.com/CMPUT301F16T14/Project/blob/master/app/src/androidTest/java/ca/ualberta/project/cmput301f16t14/beep/AcceptingTest.java#L32)  
**Participating actor**: Driver  
**Goal**: Driver can accept a request he agrees with  
**Trigger**: Driver chooses the accept option  
**Precondition**: There are requests in list requested by rider **AND** Driver has signed in  
**Postcondition**: On success, request accepted, status of the request changes to "Accepted"  
**Basic Flow**:  
1. System sets the target request's status to "Accepted"  
2. System notifies the Rider that his/her request has been accepted  
**Exception**:  
1.1 If the request is canceled by the Rider  
1.1.1 System displays an error  
1.1.2 AcceptRequest function exits  
1.2 If the Driver is offline  
1.2.1 Add the acceptance to the pending list  
1.2.2 System continuously check whether the system is back online  
1.2.3 If the system is online, push the pending list to the server  
**Includes**:  
UC-SE01: SearchRequests  


##UC-A02  
**Use case Name**: AcceptPayment  
**User Story**: US05.01.01   
**Test case**: 
[testAcceptPayment()](https://github.com/CMPUT301F16T14/Project/blob/master/app/src/androidTest/java/ca/ualberta/project/cmput301f16t14/beep/AcceptingTest.java#L63)  
**Participating actor**: Driver  
**Goal**: Driver can accept the offered payment upon completion  
**Trigger**: Driver chooses to accept offered payment  
**Precondition**: The Rider has confirmed completion of a request and enable payment **AND** Driver has signed in **AND** System is online  
**Postcondition**: On success, transaction completed  
**Basic Flow**:  
1. System completes the request  
2. System finishs he transaction  
**Exception**:  
2 If an error occurs during the transaction  
2.1 System displays an error  
2.2 Waiting Rider and Driver to do further actions  
**Includes**:  
UC-R07: ConfirmCompletion

##UC-A03  
**Use case Name**: ViewPendingRequest  
**User Story**: US05.02.01  
**Test case**: 
[testViewPendingRequest()](https://github.com/CMPUT301F16T14/Project/blob/master/app/src/androidTest/java/ca/ualberta/project/cmput301f16t14/beep/AcceptingTest.java#L96)  
**Participating actor**: Driver  
**Goal**: Driver can view a list of accepted requests that are pending, with its description and locations  
**Trigger**: Driver chooses to view the pending requests  
**Precondition**: There are requests in list accepted by Driver which are still in pending **AND** Driver has signed in **AND** System is online  
**Postcondition**: On success, pending request list displayed and Driver sees the detailed information  
**Basic Flow**:  
1. System lists matching requests, prompting for a selection  
2. Driver browses and selects a request  
3. System displays its detailed information (locations, Rider, status and so on)  
**Exception**:  
3 If the request has been completed by the Rider  
3.1 System displays an error  
3.2 ViewPendingRequest function exits  

##UC-A04  
**Use case Name**: ViewAcceptanceStatus  
**User Story**: US05.03.01  
**Test case**: 
[testViewAcceptanceStatus()](https://github.com/CMPUT301F16T14/Project/blob/master/app/src/androidTest/java/ca/ualberta/project/cmput301f16t14/beep/AcceptingTest.java#L118)  
**Participating actor**: Driver  
**Goal**: Driver can view the status of his acceptances  
**Trigger**: Driver chooses to view the status of his acceptances  
**Precondition**: There are acceptance in list **AND** Driver has signed in **AND** System is online  
**Postcondition**: On success, acceptance list displayed and Driver sees the status of the target acceptance  
**Basic Flow**:  
1. System lists acceptances, prompting for a selection  
2. Driver browses and selects an acceptance  
3. System displays its status    
**Exception**:  
Null  


