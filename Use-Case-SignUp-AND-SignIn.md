##UC-SI01   
**Use case Name**: SignUp  
**User Story**: Null    
**Test case**: testSignUp()    
**Participating actor**: User  
**Goal**: User can sign up an account   
**Trigger**: User chooses the sign up option  
**Precondition**: Null   
**Postcondition**: On success, System has prompted user to create a profile  
**Basic Flow**:  
1. System prompts User to create a profile     
**Exception**:  
Null  

##UC-SI01   
**Use case Name**: SignIn  
**User Story**: Null    
**Test case**: testSignIn()    
**Participating actor**: User  
**Goal**: User can sign in his account   
**Trigger**: User chooses the sign in option  
**Precondition**: User has already signed up an account  
**Postcondition**: On success, User signed in his account  
**Basic Flow**:  
1. System prompts User to enter username and password  
2. User enters username and password  
3. System tries to register the user to the server  
**Exception**:  
3. If the username and password do not match  
3.1 System displays an error  
3.2 System returns to step 1  