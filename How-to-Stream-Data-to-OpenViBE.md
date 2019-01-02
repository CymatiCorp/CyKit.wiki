Step 1.
-
[Install CyKIT](https://github.com/CymatiCorp/CyKit/wiki/How-to-Install-CyKIT)

Step 2.
-

* Run `CyKIT.py` from its project folder.

`cd CyKIT-Master`

* Include the folder to Python.exe 

`C:\CyKit-master\Py3>c:\Python372x32\Python.exe .\CyKIT.py 127.0.0.1 5151 6 openvibe+generic+nocounter+noheader+nobattery+ovdelay:100+float+ovsamples:004 `

Use `+float` if you plan to stream `32 bits float`  <br> 
Use `+integer` if you plan to stream `16 bit unsigned integer` <br><br>
(Tip: Streaming 32 bits float seemed to offer slightly better performance.)

Use the correct Keymodel (`6 `is used for EPOC+ in 16-bit mode, `7` would be used for EPOC+ 14-bit EPOC mode) <br>
Premium models are likely prototypes, that are not often used. If you are in doubt, always try the consumer model.<br>
```
          1 - Epoc    (Premium  Model)

          2 - Epoc    (Consumer Model)

          3 - Insight (Premium  Model)

          4 - Insight (Consumer Model)

          5 - Epoc+   (Premium  Model)

          6 - Epoc+   (Consumer Model) [16-bit EPOC+ mode]

          7 - EPOC+   (Consumer Model) [14-bit EPOC  mode]

```

Understanding Config Flags for OpenViBE.
-
`+openvibe` 
This option indicates an OpenViBE data stream will be sent in a format readable by the 
`Generic Raw Telnet Reader` format. (More information in Step 5.)

`+generic` 
This option indicates a generic TCP stream has been created. (This is set by default for the `+openvibe` option) <br>
Mainly used to differentiate between a generic TCP stream, that anything can connect to <br>
and between a TCP stream that may be used by an HTTP web socket. (Requiring a handshake.)  <br><br>

`+nocounter` This flag 

This option is used to remove the first two bytes of data that is typically sent in the data stream. <br>
Where the two bytes are [COUNTER] [INTERPOLATE]  <br><br>
[COUNTER] being the EEG packet number 0 - 127 (or 0 - 255 for 256hz mode) <br>
[INTERPOLATE] being the number `16` for EEG data, and `32` to indicate data is gyro data. <br><br>

by default, this option enables `+eegmode` which will send only EEG data, (ignoring Gyro data <br>
which could potentially corrupt the stream of data.)  It sets this to EEG data by default, because<br>
otherwise there would be no way to indicate if the data stream is for EEG data, or Gyro data. <br><br>

`+noheader` by default, CyKIT will send header information to both "Generic" TCP servers, and a websocket <br>
server.  This header information includes various useful information about what config settings were set <br>
to run the CyKIT server. This header information is passed along, so that other programs can make use of<br>
the various settings available to CyKIT. 

The header information is not however useful to programs like OpenViBE, so we include this config flag to<br>
disable sending this extra info. <br><Br>

`+nobattery` by default, the battery and quality settings are mixed into the data. CyKIT sorts this data <br>
and sends it via two bytes, which is appended to the EEG data packet.  <br><br>

The battery and quality information are not in any format recognizable by OpenViBE, so this data should be removed<br>
to satisfy the OpenViBE format. <br><br>

`+ovdelay:NNN` is a custom delay counter, designed to work in milliseconds, but results may vary by CPU speed. <br>
Where NNN is a number between 001 and 999. This delay will occur before each packet is sent to OpenViBE. <br><br>

`+float` determines the format the microvoltage data will be sent in. (32-bit big-endian float)  "Big Endian"

`+integer` determines the format the microvoltage data will be sent in. (16-bit unsigned integer) "Big Endian"

`+ovsamples:NNN` defines how many samples will be collected in a block of data, before sending <br>
to the openViBE server. (This will relate to Step 5. determining `Sample counter per sent block`) <br><br>
Default for ovsamples is 004. <br><br>
CyKIT can set the sample block to any number between 001 and 999. However OpenViBE only allows specific block sizes.<br><br>
OpenViBE allows for the following sample block sizes: `004, 016, 032, 064, 128, 256, 512` Where the larger the<br>
packet block is, the longer it will take to be processed by OpenViBE functions.<br><br>
(See below, for altering OpenViBE to accept 001 packet samples, for faster stream processing.)
<br><br>

Step 3.
-
<img src="https://raw.githubusercontent.com/CymatiCorp/CyKit/git-images/HowTo/B/step1.png"><br>

3. Download and Install the latest  supported releases. <br>
   Last tested with:
``` 
Python   version 3.7.2  (Dec.2018)
OpenViBE version 2.2.0  (Dec.2018)
```

 <br><br><br>
Step 4.
-
<img src="https://raw.githubusercontent.com/CymatiCorp/CyKit/git-images/HowTo/B/step2.png"><br>

4. Start Programs.

* Start OpenViBE (Acquisition Server) <br>
"C:\Program Files (x86)\openvibe-2.2.0\openvibe-designer.cmd" <br>

<br>

* Start OpenViBE (Designer) <br>
"C:\Program Files (x86)\openvibe-2.2.0\openvibe-designer.cmd" <br><br>

(Must be started from their own folder, or by using shortcuts started from
the OpenViBE program folder.)

<br><br><br>


Step 5.
-
<img src="https://raw.githubusercontent.com/CymatiCorp/CyKit/git-images/HowTo/B/step3.png"><br>

5. In the `OpenViBE (Acquisition Server)` program, select the `Generic Raw Telnet Reader` as the driver. <br><br>

The Connection Port (1024) is a local port, that the `OpenViBE Designer` application will connect to. <br>
The `Sample count per sent block` will be `4` by default.  This is how many samples must be sent from CyKIT <br>
at one time, before being processed by the OpenViBE functions. <br><br>

(Optional: See below for more information on altering the sample count to 1)

<br><br><br>

Step 6.
-
<img src="https://raw.githubusercontent.com/CymatiCorp/CyKit/git-images/HowTo/B/step4.png"><br>

6. Open `Driver Properties` for the `Generic Raw Telnet Reader` Driver. <br><br>
Set the `Device Configuration` as follows:

○  Number of channels: `14` <br>
○  Sampling frequency: `128` (Use 256 if using EPOC+ in 256hz mode) <br>
○  Telnet host name: `localhost` <br>
○  Telnet host port: `5151` (a local port used to stream the CyKIT.py server) <br>
○  Endianess: Big Endian <br>
○  Sample type: `32 bits float` (if CyKIT.py is using `+float` parameter) <br>
○  Sample type: `16 bits unsigned integer` (if CyKIT.py is using `+integer` parameter) <br>
○  Skip at start (bytes): `0` <br>
○  Skip header (bytes): `0` <br>
○  Skip footer (bytes): `0` <br>

* Click `Apply` button.

* Click `Connect` button on the `OpenVIBE Acquisition Server` (CyKIT.py server should already be running.)

<br><br><br>

Step 7.
-

7. Verify the Acquisition Log says `Connection succeeded !`

<img src="https://raw.githubusercontent.com/CymatiCorp/CyKit/git-images/HowTo/B/step6.png"><br>


Step 8.
-
In `OpenViBE Designer` We will create a scenario by dragging and dropping functions into the window.

* Drag and drop `Acquisition Client` from `[-] Acquisiton and network IO` into the window space on the left.

* Drag and drop `Signal Display` and `Matrix Display` from `[-] Visualization [-] Basic`  into the window space.

* Hover over the pink arrow, indicating `Signal Stream [signal]` on `Acquisition Client` and drag a line from<br>
that arrow, to the single green arrow on `Matrix Display` 

* Hover over the pink arrow, indicating `Signal Stream [signal]` on Acquisition Client` and drag a line from<br>
that arrow, to the pink arrow that says `Data [Signal]` on `Signal Display` 

* Double click `Acquisition Client` replace `${AcquisitionServer_HostName}` with the text: `localhost` 

* `Acquisition server port` should be `1024`,  unless you changed it in the `Acquisition Server` 

* Click `Apply` on `Configure Acquisition client settings`

<img src="https://raw.githubusercontent.com/CymatiCorp/CyKit/git-images/HowTo/B/step7.png"><br>

Step 9.
-

* Turn on EEG device.

* Return to `OpenViBE Acquisition Server` and click `Play` (Verify you are already Connected.)

* Return to `OpenViBE Designer` and click `Play` button (in the top menu).

<img src="https://raw.githubusercontent.com/CymatiCorp/CyKit/git-images/HowTo/B/step9.png"><br>

If your device is properly paired and streaming data, two OpenViBE windows will open and start <br>
displaying data from your EEG device. <br><br>

<img src="https://raw.githubusercontent.com/CymatiCorp/CyKit/git-images/HowTo/B/step10.png"><br>

If data is being streamed properly, data should look similar to this. <br><br>

`Matrix Display` 
For EPOC+ headset, you would see the microvoltage leveling off somewhere around `4200 uv` in the `Matrix Display` <br>
Results will of course vary, but for EPOC+ it is typical for the EEG device to start somewhere around `2000 uv` <br>
before it levels off at `4200 uv` <br><br>

`Signal Display`
This window renders the microvoltage data to a graph. OpenViBE does a lot of "scaling" behind the scenes. <br>
This is why when it first begins rendering the data, you will see thick black data plots. This is normal, <br>
it is what the data rendering would look like if you were zoomed in close.   After a number of seconds of <br>
data collection, you should notice the data plots start to look more like EEG data plots that you'd expect to see. br>
If you tap the headset, the static electricity from your fingertip should send a spike in the data. which may be<br>
visible as both a negative and positive plot. Indicating it detected both a negative and positive static charge<br>
relative to the headsets averaged baseline it has been collecting from the reference sensors. <br><br>
If you tap the headset sensors, it is normal for `all` of the sensors to seem to be affected.<br> 
This typically occurs when the reference sensor has not been grounded like it normally would be to the scalp
of the user. <br><br>

Exiting OpenViBE and CyKIT Programs
-

The correct procedure is as follows:

* Click `Stop` on the `Acquisition Server`
* Click `Disconnect` on `Acquisition Server`
* Close `Acquisition Server` Click (X)
* Save any Scenarios you want saved, and Close `OpenViBE Designer` Click (X)
* Press `CTRL + BREAK (PRT SCR)` for a clean break from CyKIT, or Click (X)

```
Note: Closing these programs in any other order, will likely end with  
program hangups, or a variety of error messages.  It is not crucial to close 
these programs in this order, but will just not be clean exits, and you may have 
to re-insert some settings that would ordinarily have been saved by a clean exit.
```

Including Counter as a Channel (Optional Step)
-
In the `Driver Properties` of the `Acquisition Server`, you can set 

○  Number of channels: `14` <br>

instead to:

○  Number of channels: `16` <br>

Then remove the `+nocounter` from the CyKIT server config parameters.

<img src="https://raw.githubusercontent.com/CymatiCorp/CyKit/git-images/HowTo/B/step11.png"><br>

This will incorporate the `[Counter]` data into your OpenViBE signal,  <br>
This is useful if you want to verify all of your packets are being sent. <br>
It will however throw some of OpenViBE's signal detection off balance <br>
(Matrix data entries red), that is to be expected. <br><br>



Override OpenViBE Sample Block (Optional Step)
-
The lowest number of samples that can be sent at one time to OpenViBE is 4 samples. <br>
That means that there must be 4 packets of EEG data stored up, before it can be sent and then<br>
processed by OpenViBE.  This can be overridden by making a modification to the OpenViBE interface.<br><br>

* Close any OpenViBE applications.

* Open a word document a word document program (ie Notepad.exe) in Administrator mode.<br>

* Open `C:\Program Files (x86)\openvibe-2.2.0\share\openvibe\applications\acquisition-server\interface.ui` 

```
 Navigate to Line 53  and edit the '4' digit, to '1'
  Example:
    <col id="0" translatable="yes">1</col>
```

* Restart the `OpenViBE Acquisition Server`