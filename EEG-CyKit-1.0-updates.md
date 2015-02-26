Updates 2015

1. Rewrote the python socket server so it will reconnect<br>
 after being disconnected. <br>
<br>
```See stream.py```

2. Set up Unity to connect and listen to the socket server and displays <br>
  the data in a fancy interface. (Unity Webplayer will require a policy<br>
  request to connect properly, stand-alone should work.) Will update soon.<br>

3. Set up to work with OpenVIBE, now uses the Generic Raw Telnet server.<br>
   It didn't use EBML and just accepted the bytes in a string. With a \n <br>
   terminating byte. Anything more or less would offset all data.<br>

4. Added a print-out of the device information such as product name and the<br>
    hardware paths.  You have to press Enter to continue on from that page.<br>
    this is more debug information than anything. I seemed to have multiple <br>
    product names show up for my device which was creating multiple threads that<br>
    slowed emokit down (ie doing twice the work). <br>
    https://github.com/openyou/emokit/issues/142 <br>
    Check in here, if you discover something similar.<br>

<br>
   ```See Cyos.py```

Unity EEG
----------
<img src='http://blueskynet.org/edu/dash/linear.png' width=80% height=80%></img>
<img src='http://blueskynet.org/edu/dash/particle.png' width=80% height=80%></img>
<img src='http://blueskynet.org/edu/dash/particle2.png' width=80% height=80%></img>
<img src='http://blueskynet.org/edu/dash/particle3.png' width=80% height=80%></img>
<img src='http://blueskynet.org/edu/dash/particle32.png' width=80% height=80%></img>
<img src='http://blueskynet.org/edu/dash/radial.png' width=80% height=80%></img>
<img src='http://blueskynet.org/edu/dash/spiral.png' width=80% height=80%></img>
<br><br>
Socket Connection to unity. Created a dashboard with 7 unique ways of viewing the<br>
data sent.  


mIRC EEG
--------
<img src='http://blueskynet.org/edu/emotKit1.png' width=80% height=80%></img>
<br>
Socket Connection to mIRC displaying EEG data. The peaks in the data were of me blinking.<br>

