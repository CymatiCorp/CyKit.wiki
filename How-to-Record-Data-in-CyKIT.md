
Step 1.
-
 Pair the device to the dongle. [device pairing](https://github.com/CymatiCorp/CyKit/wiki/How-to-Pair-USB-device)

Step 2.
-
 * Navigate to your project folder.

    ```cd CyKIT-Master\py3```

 * Include your path to Python.exe
  ```C:\CyKit-master\Py3>c:\python38x64\python.exe .\CyKIT.py 127.0.0.1 54123 4 ```

     Note: If you are unsure of where your python executable is located type: `where python`

           You don't necessarily need to enter the full path, but it ensures you know what 
           version of python you are using and solves for other path related issues. 

Step 3.
-

 * Open the `CyKIT-Master\Web\CyKIT.html` file in your browser. [ Firefox/Chrome supported ] 
  

             Note:  this page makes use of Javascript and Websockets to connect to CyKIT.py 
             Make appropriate changes if you have any extensions that may block these. 

Step 4. 
-

 * Verify IP is correct: `127.0.0.1` and the port `54123`
  In the browser, press the `Connect` button. 
   
Step 5. 
-
   
      EEG data should be visibly streaming in the EEG tab.

 * Click the `Recording` tab, and press the `Record` button.

 * When recording is complete press `Stop`

Step 6.
-

    You can navigate to the file you created in the right pane
    and click on the CSV file to open it and verify data was recorded.


