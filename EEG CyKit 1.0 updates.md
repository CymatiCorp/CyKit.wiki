<img src=http://blueskynet.org/edu/emotkit.png></img>

<img src='http://blueskynet.org/edu/emotKit1.png' width=80% height=80%></img>


Update Sep 17, 2014:
====================

I've removed the mIRC visual for displaying sensor quality, I may decide to bring it
back in the future, but as it stands the stream only sends the data.  I figure
I can live without the quality to increase processing time for mIRC. May make more
sense to have a seperate Python script to send the quality bits, so it can have an
independant socket stream.  

Training
========
Have set up a new script for EEG training. By using incredibly shorter bursts of
training than emotiv's training, I believe it may be more accurate, as their
training gives too much time for irradic thoughts and may cause the user to change
mid-way different thoughts on how to initiate the command. End result is mixed
results, causing potentially more false positives.  

By having shorter bursts of training, I can have more training results at half the time
with more accuracy. With these results my script then loops through them all and
averages them together, to create one unique fingerprint. Which can be used for later
comparison.  I now have several unique patterns (mental fingerprints) already set up 
that I can compare.  

Comparison
==========

The comparing process will be a bit harder, as you are trying to match in real-time 
one or even many patterns. Where we may even need to have some wiggle room (a thresh-hold)
for matching neural patterns.  I am fairly certain mIRC is not up to the task,
as its CPU is throttled and being a higher level language, is quite slow. However, I
am trying a different method that I am hoping will yield some interesting results. Currently
I have a script that uses genetic algorithms thats ideal goal will be to find the 
optimum solution for matching said patterns in the least amount of time. I have also given
it lease to use a sort of thresh-hold for finding the patterns. Where the smallest thresh-hold
is ideal.   The script then attempts to trigger the patterns that was used during the 
training process  while the genetic algorithm hunts for an ideal solution to the problem.
I have throttled mIRC's CPU issues with timers, which may not be as efficient as a dedicated
program, but will still yield results. 

I had to create another script for handling the incoming packet buffer, as matching patterns
does require a "grouping" of data opposed to trying to match against the single incoming
data points.  Once the buffer is full, it sends the neural data to be analyzed by the 
genetic algorithm. Then giving the "okay" to delete the buffer to receive more. This isn't
very efficient and will lead to skipped packets, but over time may not become an issue. 
This is also why its ideal to have shorter training sessions, as the scanning for 
comparisons can be handled quickly enough to refresh the buffer for the next sample.

also there's the matter of shifting, that is... a pattern might be within the buffer but
on a different X offset. so you would have to shift the pattern until it matches something
within the buffer. That is part of the beauty of the genetic algorithm, is that I've given
it access to both pattern and buffer, so it can choose its own sample data. That is the 
theory anyways. 

I also eliminated the idea of matching by placing patterns in the picture buffers, and
then trying to XOR the patterns and shifting patterns to match. This was fairly blunt and
very slow.  I may still use a XOR method in analysis, and adding the remainder to try to
identify an ideal match. My approach now is using a polygonal function that will allow the
genetic algorithm to resize at will, its an unusual approach, but should prove interesting.

To Do:
======

Everything I discussed is already in place and more or less requires testing, however I am
now considering an additional approach during comparison.  I am currently taking training
samples+averaging, and then trying to match them. I am debating whether I should also merge
the training with the matching session.  I would have to put buffering/matching on standby
while it trains.  Another thought occurs to me, that I may yield quicker results further by
giving the genetic algorithm influence over the recorded neural patterns to modulate it to
meet an ideal pattern.  I will hold off until I can experiment with the present method, as
the genetic algorithm goal needs to be reconfigured. 


Note
====
It turns out I was displaying the data values incorrectly for quite some time.
I had been splitting the data into two segments thinking one
was quality and one was data, when they were both data.
i just had to divide the 8000 value and reposition and it was all set.

Since I had the data configured incorrectly, all of the images below
featuring the SIN/COS wave of the EEG are not
actual depictions of what was really being sent, however I will
still feature them to show the projects progress. 
(Plus they look cool and give me some ideas)

Also Special thanks to Bill Schumacher for fixing the Render.py

Python TCP Streaming to mIRC using Sine/Cosine functions <br>
for the Data and Quality channels.<br><br>
<img src = http://blueskynet.org/edu/wave2.png  width=100% height=100% />
<br><br>

Python code for TCP Streaming plus demonstrating use with mIRC.<br>
Vgraph monitors the activity with blinking lights.<br><br>
<img src = http://blueskynet.org/edu/emotivmirc.png width=100% height=100% />
<br><br>

The bottom window (ugraph) is an RGB gradient of the data channels with all
the patterns mixed. not very useful.<br><br>
The top window(vraph) is the activity monitor but with the circle size and RGB colors<br>
controlled by the data/quality lines, each circle is then inverted.<br>
Not practical or useful, but is interesting.<br>
<br><br>

<img src = http://blueskynet.org/edu/gradient.png width=100% height=100% />
<br><br>


This is my training script, a window flashes some random colors to initialize
and provides a circle indicating the area that a word will appear.  A word 
flashes on the screen and turns on reading of the EEG and records the 14 data/quality
channels to hash tables. After 1 second of seeing the word, it disables the EEG
and clears the window.  Each time you train it creates more hash table templates
for that single word. Think of it as taking an EEG snapshot for one particular event.<br><br>
<img src = http://blueskynet.org/edu/wordflash.png  width=100% height=100% /><br><br>
<br><br>

With emotiv's EEG training they provide 8-10 seconds, which gives the user too<br>
much time to have stray thoughts and try different ways of thinking to achieve<br>
the result. So when it goes to collect the results its mixing in some false positives.<br>
In this case, we want 'snapshots' that are quick and concise, so when we collect <br>
a lot of them, they will lead to more accurate verifications (in theory).<br><br>
<br><br>

After the training process I use a Compare Training function that dumps all of the<br>
training sessions into another set of window buffers. Then to cross compare, I<br>
copy and invert the images acquired and do a quick scan for artifacts.  The purpose<br>
of this is that although we have similar snapshots, the specific EEG patterns we're<br>
looking for are going to be offset by a matter of pixels. So this shifts the images<br>
and the images with the fewest artifacts, is more desirable.  The amount to shift<br>
is then marked for that specific template.<br><br>
<img src = http://blueskynet.org/edu/evaluation.png width=100% height=100% /><br><br>
<br>

<img src='http://www.blueskynet.org/edu/emotivmirc.png' width=80% height=80%></img>

Update to emotClient.mrc  had to revamp the script to read chunks of packet data.
Now uses Signal event to handle the chunks as lines of data.  There is an obvious
increase in resolution as its no longer missing packet data.

* Fixed stream.py skipping some packet data.

<img src='http://www.blueskynet.org/edu/emotivIRC1.png' width=80% height=80%></img>

* Fixed emotSignal.mrc displaying data incorrectly.

The Hardware
============

Emotiv Epoc EEG Headset

<img src= http://blueskynet.org/edu/emotiv.jpg width=25% height=25% />

International Standard for EEG Sensor Layout <br><br>
<img src = http://blueskynet.org/edu/emotivContacts.png width=25% height=25% />

Sensor Chip for headset (Front)<br><br>
<img src = http://blueskynet.org/edu/IMG_0004.JPG width=25% height=25% />

Contacts and Wiring<br><br>
<img src = http://blueskynet.org/edu/IMG_0015.JPG width=25% height=25% />

Sensor Chip for Headset (Back)<br><br>
<img src = http://blueskynet.org/edu/IMG_0017.JPG width=25% height=25% />

Sensor Chip for Headset (Front)<br><br>
<img src = http://blueskynet.org/edu/IMG_0018.JPG width=25% height=25% />

Sensor Contact (Gold plated silver)<br><br>
<img src = http://blueskynet.org/edu/IMG_0028.JPG width=25% height=25% />

Driver for Sensor Chip. Battery Charging and Delivery.<br>
Red LED to indicate Charging, Blue LED to indicate turned on.<br><br>
<img src = http://blueskynet.org/edu/IMG_0031.JPG width=25% height=25% />

Epoc Headset Frame<br><br>
<img src = http://blueskynet.org/edu/headset.JPG width=25% height=25% />
<br><br>

Modified Epoc Headset Frame<br><br>
<img src = http://blueskynet.org/edu/headset2.JPG width=25% height=25% />
<br><br>

Modified Headset (Out of Order)<br><br>
<img src = http://blueskynet.org/edu/i2.JPG width=25% height=25% />
<br><br>
This headset is now inoperable due to a possible short circuit, I may try to
resurrect it later, but the odds are against it.  I do however like the design
and am reconsidering making another just like it.  My current headsets frame
has already cracked, not once, or twice, but several times, even with using kid
gloves. These headsets are very fragile, inside and out. From their frames even
to their soldering. When I took my last one apart, the solder points literally
fell apart. Which was part of my inspiration for modifying it. As you can see the
frame in this picture has a metal band which is much stronger. the sensor braces
had been shortened which allowed for higher resolution in a smaller area 
(an area of my choice, not because it was convenient). Also the smaller area helped
for a firmer connection to the surface area as the sturdy headband kept more 
ample pressure. As I said, I am still in favor of this design, but I am now 
reconsidering another design that will give me increased flexibility of the area
of research. 

 Consider instead removing all of the (brittle) plastic from the headset, and placing
 the sensors instead in a cluster, roughly the size of your palm.  Not too close
 so that the sensors pick up almost the exact same information that its redundant.
 however not too far that they're picking up unrelated information pertaining to that
 area of the brain. still inside their plastic casings, but perhaps mounted inside a 
 small foam pad, now we attach an elastic band to the foam padding, so that it can 
 keep pressure on the pads as well as giving the user flexibility to rotate around the
 scalp to any location they desire.  The only issue now is where to store the battery
 as well as the control panel (power button+circuit) which could likely just be placed
 along the sides and insulated.

Still deciding which route to go, I wanted to get a lot of testing in before I risk
another mod, but the increasing fractures in the headset may force my hand into one of
these options.

