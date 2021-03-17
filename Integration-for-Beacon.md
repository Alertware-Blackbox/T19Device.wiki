**Step 1:**

  **Add Dependency**

   Implement dependency implementation **'org.altbeacon:android-beacon-library:2.17.1'** in your Gradle file.
  

   **Step 2:**
   
   **Initialization of variables**
   

     private BeaconManager beaconManager;
     BeaconService beaconService;

**Step 3:**

**Implementation for Beacon Feature**

Need to implement **BeaconConsumer** in your Activity class

**Step 4:**

Write this piece of Code within **onBeaconServiceConnect()** to get **UUID,Major Value,Minor Value** and **Distance** as follows

 //Constructing a new Region object to be used for Ranging or Monitoring


        final Region region = new Region("myBeaons",null, null, null);

        //Specifies a class that should be called each time the BeaconService sees or stops seeing a Region of beacons.
        beaconManager.addMonitorNotifier(new MonitorNotifier() {

            /*
                This override method is runned when some beacon will come under the range of device.
            */
            @Override
            public void didEnterRegion(Region region) {
                System.out.println("ENTER ------------------->");
                try {

                    //Tells the BeaconService to start looking for beacons that match the passed Region object
                    // , and providing updates on the estimated mDistance every seconds while beacons in the Region
                    // are visible.
                    beaconManager.startRangingBeaconsInRegion(region);
                } catch (RemoteException e) {
                    e.printStackTrace();
                }
            }

            /*
                 This override method is runned when beacon that comes in the range of device
                 ,now been exited from the range of device.
             */
            @Override
            public void didExitRegion(Region region) {
                System.out.println("EXIT----------------------->");
                try {

                    //Tells the BeaconService to stop looking for beacons
                    // that match the passed Region object and providing mDistance
                    // information for them.
                    beaconManager.stopRangingBeaconsInRegion(region);
                } catch (RemoteException e) {
                    e.printStackTrace();
                }
            }


            /*
                 This override method will Determine the state for the device , whether device is in range
               of beacon or not , if yes then i = 1 and if no then i = 0
            */
            @Override
            public void didDetermineStateForRegion(int state, Region region) {
                System.out.println( "I have just switched from seeing/not seeing beacons: "+state);
            }
        });



        //Specifies a class that should be called each time the BeaconService gets ranging data,
        // which is nominally once per second when beacons are detected.
        beaconManager.addRangeNotifier(new RangeNotifier() {

            /*
               This Override method tells us all the collections of beacons and their details that
               are detected within the range by device
             */
            @Override
            public void didRangeBeaconsInRegion(Collection<Beacon> beacons, Region region) {
                System.out.println( "AAAAAAAA11111: "+beacons);

                    // Iterating through all Beacons from Collection of Beacons
                    for (Beacon b:beacons){

                        //UUID
                        String uuid = String.valueOf(b.getId1());

                        //Major
                        long major = Long.parseLong(String.valueOf(b.getId2()));

                        long unsignedTemp = Long.parseLong(String.valueOf(major>>8));
                        // long unsignedTemp = Long.parseLong(major);
                        double temperature = unsignedTemp > 128 ?
                                unsignedTemp - 256 :
                                unsignedTemp +(Long.parseLong(String.valueOf(unsignedTemp & 0xff)))/25;
                        //Minor
                        String minor = String.valueOf(b.getId3());

                        //Distance
                        double distance1 =b.getDistance();
                        String distance = String.valueOf(Math.round(distance1*100.0)/100.0);
                    }
               
            }
        });
        try {
            //Tells the BeaconService to start looking for beacons that match the passed Region object.
            beaconManager.startMonitoringBeaconsInRegion(region);
        } catch (RemoteException e) {
        }


    
    

     

