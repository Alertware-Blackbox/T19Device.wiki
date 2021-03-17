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


    
    

     

