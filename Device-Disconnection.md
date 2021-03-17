**To Disconnect Alert wear, just put this piece of code**

  try {
                                    

    unbindService(mServiceConnection);
                                    
    mBluetoothLeService = null;
                                    
    if(bluetooth != null) {
                                        
    bluetooth.disconnect();
                                    
    }
                                    
    Toast.makeText(getApplicationContext(),"Device is disconnected successfully!",Toast.LENGTH_SHORT).show();                           
   }                          
    catch(IllegalArgumentException ex){
                                    
    Toast.makeText(getApplicationContext(),"Device is already disconnected!",Toast.LENGTH_SHORT).show();
                               
   }