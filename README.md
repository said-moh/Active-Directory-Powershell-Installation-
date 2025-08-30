<h1>Active Directory Powershell Installation</h1>

<h2>Description</h2>
This project consists of a simple PowerShell script that installs Active Directory using the Server Manager GUI
<br />


<h2>Languages and Utilities Used</h2>

- <b>PowerShell</b> 
- <b>Server Manager</b>

<h2>Environments Used </h2>

- <b>Windows Server 2022</b>

<h2>Program walk-through:</h2>

<p align="center">
Click on Promote this server to a domain controller : <br/>
<img src="https://i.imgur.com/lnKnXia.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Click on Create a new forest and name your forest whatever you want:  <br/>
<img src="https://i.imgur.com/sAJIqpc.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Leave the options as is and create a passowrd: <br/>
<img src="https://i.imgur.com/C2gMMkV.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Skip through this option and click next:  <br/>
<img src="https://i.imgur.com/PnF9ROr.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Enter your domain name:  <br/>
<img src="https://i.imgur.com/bX05ad5.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
You can change the paths if you know what are you doing. I just chose to leave it default:  <br/>
<img src=https://i.imgur.com/QHvS1CZ.png" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Now heres where the magic happens, click on view script to get the script to use in powershell:  <br/>
<img src="https://i.imgur.com/tdF4bsz.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Copy the script and open powershell as a admin:  <br/>
<img src=https://i.imgur.com/qPhqtO1.png" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Right-click to paste the script and hit enter. It should prompt you to enter your password:  <br/>
<img src=https://i.imgur.com/fFYReMs.png" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
All you have to do now is just wait for it to do its thing:  <br/>
<img src="https://i.imgur.com/YHtuE4W.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Once its done it will force you to sign out. Thats how you know you did everything correct:  <br/>
<img src=https://i.imgur.com/0XymJIL.png" width="80%" alt="Disk Sanitization Steps"/>
</p>

<!--
 ```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```
--!>
