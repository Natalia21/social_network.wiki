Method: GET        
URL: /users   
Return: all users
      
         
Method: GET       
URL: /messages/:id/:coef                 
Params: id, coef              
Return: last 30 messages of the user with the user hwo has id from params      

      
Method: GET               
URL: /messages            
Return: last messages of user with all users who he has had dialogue with            

       
Method: GET            
URL: /owner          
Return: the owner of this session            
         
      
 
Method: GET          
URL: /user/:id          
Params: id            
Return: the user with id from params         

                           
Method: POST           
URL: /login         
Params: email, password           
Return: if user with email and password from params is registered, return user, else text of error          
      
             
Method: POST              
URL: /user           
Params: first_name, last_name, email, password            
Description: save the user         
Return: saved user           
     
          
Method: GET               
URL: /users/:filtered_data         
Params: filtered_data - text, witch user typed in search line          
Return: all users, whose names are satisfied to request          
       
     
Method: POST            
URL: /sign_out        
Description: do logout from the session        
Return: text of success         


Method: PUT        
URL: /add_friend          
Params: friends object, which consist from id of friend, confirm status false, new status false             
Description: add new friend to user            
Return: this user         


Method: PUT           
URL: /confirm_friend            
Params: friends object, which consist from id of friend, confirm status true, new status false          
Description: confirm request of adding friend. pull existed note from database and push new        
Return: this user         
     
    
Method: PUT            
URL: /kill_friend       
Params: friends object, which consist from id of friend          
Description: delete users from each other         
Return: text of success        




          
         

      
      
 