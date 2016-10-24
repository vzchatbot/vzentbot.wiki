var options =
   
                                     {
    
                                          sessionId: '94642ab5-31b3-4eac-aa1f-d4ef57284007'
   
                                        } 
 
                                  console.log("inside startsession");

                                   var request = app.textRequest(session.message.text, options);

                                   //  console.log(result.fulfilment.data);

                                   request.on('response', function (response)
    
                                            { 
           
                                     var intent = response.result.action;
 
                                     console.log(JSON.stringify(response));

			              console.log(" Attachment :" + JSON.stringify(response.result.fulfillment.data.facebook.attachment.payload.buttons));
 
                                      session.send(response.result.fulfillment.speech); 
  
                                      var msg = new builder.Message(session).sourceEvent( 
 
                                         {              
    
                                             facebook: response.result.fulfillment.data.facebook
 
                                           // facebook: response.result.fulfillment.data.facebook.attachment.payload.buttons 
 
                                        });  
            
                                
   // console.log(JSON.stringify(msg));
     
 
                                     session.send(msg);