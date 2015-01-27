URL: **/users**       
Method: _GET_                    
Return: all users

         
URL: **/messages/:id/:coef**              
Method: _GET_                       
Params: id, coef              
Return: last 30 messages of the user with the user hwo has id from params      

            
URL: **/messages**               
Method: _GET_                   
Return: last messages of user with all users who he has had dialogue with            

             
URL: **/owner**          
Method: _GET_               
Return: the owner of this session            
         
      
   
URL: **/user/:id**          
Method: _GET_                 
Params: id            
Return: the user with id from params         

                             
URL: **/login**     
Method: _POST_                
Params: email, password           
Return: if user with email and password from params is registered, return user, else text of error          
      
                  
URL: **/user**   
Method: _POST_                 
Params: first_name, last_name, email, password            
Description: save the user         
Return: saved user           
     
                   
URL: **/users/:filtered_data**         
Method: _GET_      
Params: filtered_data - text, witch user typed in search line          
Return: all users, whose names are satisfied to request          
       
     
          
URL: **/sign_out**     
Method: _POST_        
Description: do logout from the session        
Return: text of success         

   
URL: **/add_friend**     
Method: _PUT_               
Params: friends object, which consist from id of friend, confirm status false, new status false             
Description: add new friend to user            
Return: this user         

   
URL: **/confirm_friend**         
Method: _PUT_             
Params: friends object, which consist from id of friend, confirm status true, new status false          
Description: confirm request of adding friend. pull existed note from database and push new        
Return: this user         
     
           
URL: **/kill_friend**      
Method: _PUT_        
Params: friends object, which consist from id of friend          
Description: delete users from each other         
Return: text of success        




          
         

      
      
 