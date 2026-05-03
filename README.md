<h1>Active Directory - Help Desk Tickets & Troubleshooting</h1>

<h2>Overview</h2>
<p>This project simulates real-world help desk tickets within an Active Directory environment. Each scenario represents a common issue encountered in enterprise IT support, including account access, password management, and file share permissions.</p>
<p>The goal is to demonstrate the ability to troubleshoot, resolve, and document user issues using Active Directory tools and standard help desk workflows.</p>

<h2>Objectives</h2>

- <b>Simulate real-world help desk tickets in an Active Directory environment</b>
- <b>Troubleshoot common user account issues</b>
- <b>Perform password resets and account unlocks</b>
- <b>Manage user access and permissions</b>
- <b>Document ticket resolution steps clearly and professionally</b>

<h2>Lab Environment</h2>

- <b>Hypervisor: VirtualBox</b> 
- <b>Server OS: Windows Server 2025 (Domain Controller)</b>
- <b>Client OS: Windows 11</b>
- <b>Domain Name: DanLab.local</b>

<h2>Help Desk Ticket Scenarios</h2>

<h3>Ticket 1: User Account Locked Out</h3>

- <b>Ticket ID:</b> HD-001  
- <b>User:</b> Caleb Williams  
- <b>Department:</b> Sales  
- <b>Issue:</b> User unable to log in, account locked after multiple failed attempts  
- <b>Priority:</b> High  

<h4>Steps Taken</h4>

- Opened Active Directory Users and Computers  
- Located user account  
- Verified account status  
- Unlocked account  
- Confirmed user able to log in  

<br>
<img src="https://i.imgur.com/4WHVMRB.png" height="80%" width="80%" alt="Account Locked"/>
<br />
<img src="https://i.imgur.com/wZOmxSY.png" height="80%" width="80%" alt="Account Unlocked"/>

<h4>Ticket Resolution</h4>

- User account was locked due to failed login attempts  
- Account successfully unlocked in Active Directory  
- User confirmed access restored  

<hr>

<h3>Ticket 2: Password Reset Request</h3>

- <b>Ticket ID:</b> HD-002  
- <b>User:</b> Rome Odunze  
- <b>Department:</b> HR  
- <b>Issue:</b> User forgot password and cannot log in  
- <b>Priority:</b> Medium  

<h4>Steps Taken</h4>

- Opened Active Directory Users and Computers  
- Located user account  
- Reset password  
- Selected “User must change password at next logon”  
- Communicated temporary password to user  

<br>
<img src="https://i.imgur.com/QSlmEny.png" height="80%" width="80%" alt="Password Reset"/>

<h4>Ticket Resolution</h4>

- Password reset completed successfully  
- User prompted to create new password at login  
- Access restored  

<hr>

<h3>Ticket 3: Disable User Account</h3>

- <b>Ticket ID:</b> HD-003  
- <b>User:</b> DJ Moore  
- <b>Department:</b> Sales  
- <b>Issue:</b> User no longer with company, account needs to be disabled  
- <b>Priority:</b> High  

<h4>Steps Taken</h4>

- Opened Active Directory Users and Computers  
- Located user account  
- Disabled account  

<br>
<img src="https://i.imgur.com/nHHdiEp.png" height="80%" width="80%" alt="Disable Account"/>
<br />
<img src="https://i.imgur.com/HcDbvxl.png" height="80%" width="80%" alt="Account Disabled"/>

<h4>Ticket Resolution</h4>

- User account disabled to prevent unauthorized access  
- Access to domain resources revoked  

<hr>

<h3>Ticket 4: Access to Shared Folder Denied</h3>

- <b>Ticket ID:</b> HD-004  
- <b>User:</b> Luther Burden  
- <b>Department:</b> Sales  
- <b>Issue:</b> User unable to access Sales shared folder  
- <b>Priority:</b> Medium  

<h4>Steps Taken</h4>

- Verified user group membership  
- Confirmed Sales group required for access  
- Added user to appropriate security group  
- Ran gpupdate /force on client machine  
- Verified access to shared folder  

<br>
<img src="https://i.imgur.com/BVam97d.png" height="80%" width="80%" alt="No Access"/>
<br />
<img src="https://i.imgur.com/IW1C2DB.png" height="80%" width="80%" alt="Add Group"/>
<br />
<img src="https://i.imgur.com/78xHePb.png" height="80%" width="80%" alt="Access Granted"/>

<h4>Ticket Resolution</h4>

- Issue caused by missing group membership  
- User added to correct group  
- Access to Sales shared folder successfully restored  

<hr>

<h3>Ticket 5: Map Network Drive</h3>

- <b>Ticket ID:</b> HD-005  
- <b>User:</b> Kyle Monangai  
- <b>Department:</b> HR  
- <b>Issue:</b> User requires HR shared folder mapped to local machine  
- <b>Priority:</b> Low  

<h4>Steps Taken</h4>

- Verified user has access to HR shared folder  
- Mapped network drive on client machine  
- Assigned drive letter  
- Verified drive appears in File Explorer  

<br>
<img src="https://i.imgur.com/s2pXYJw.png" height="80%" width="80%" alt="Map Network Drive"/>

<h4>Ticket Resolution</h4>

- Network drive successfully mapped  
- User able to access HR shared resources  

<h2>Skills Demonstrated</h2>

- <b>Active Directory user account management</b> 
- <b>Password resets and account unlocks</b>
- <b>User access and permissions troubleshooting</b>
- <b>Security group management</b>
- <b>File share access troubleshooting</b>
- <b>Network drive mapping</b>
- <b>Help desk ticket documentation and resolution</b>

<h2>Notes</h2>
<p>This project focuses on real-world help desk scenarios to demonstrate practical troubleshooting skills and the ability to resolve common Active Directory-related issues in an enterprise environment.</p>
