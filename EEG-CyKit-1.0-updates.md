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

