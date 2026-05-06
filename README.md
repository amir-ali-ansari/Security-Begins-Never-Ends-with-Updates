# Security-Begins-Never-Ends-with-Updates
Patching
1. Remove Administrative Privileges from Guest Users
1.1 Action: Login to Doamin-Controller console using playerone credentioal. Open Active Directory Users and Computers (ADUC)
Location/Tool: Start → Server Manager → Tools → Active Directory Users and Computers
Verification: ADUC console is successfully opened.

1.2 Action: Navigate to the Guest user account
Location/Tool: ADUC → Domain: dasweb.com → Users container
Verification: Guest user account is visible in the Users list.

1.3 Action: Remove Guest from Domain Controllers group
Location/Tool: Right-click Guest → Properties → Member Of tab
Command/Setting: Select Domain Controllers group → Click Remove → Click OK
Verification: Domain Controllers group no longer appears in Guest’s group membership list.

1.4 Action: Confirm removal of administrative privileges
Location/Tool: ADUC → dasweb.com → Users → Domain Controllers group → right click → properties
Verification: Guest user is not listed as a member and no longer has administrative privileges.

2. Update Joomla Website
2.1 Action: Access Joomla administrator portal
Location/Tool: Web Browser → http://joomla.daswebs.com/administrator
Verification: Joomla admin login page is displayed.

2.2 Action: Log in to the administrator panel
Location/Tool: Joomla Admin Portal
Command/Setting: Enter playerone credentials
Verification: Admin dashboard is successfully loaded.

2.3 Action: Initiate Joomla update
Location/Tool: Joomla Dashboard
Command/Setting: Click “Update Now” when update notification appears
Verification: Update page is opened.

2.4 Action: Execute the update
Location/Tool: Joomla Update Interface
Command/Setting: Click Update (leave default settings unchanged)
Verification: Update process begins without errors.

2.5 Action: Authenticate during update (if prompted)
Location/Tool: Joomla Update Authentication Prompt
Command/Setting: Re-enter playerone credentials
Verification: Update continues successfully.

2.6 Action: Confirm update completion
Location/Tool: Joomla Interface
Verification: Message displayed: “Your site has been successfully updated.”

3. Update FTP Services on Servers
3A. Update Web Server (Linux - YUM)
3.1 Action: Log into web server
Location/Tool: Prod-Web Console
Command/Setting: Use playerone credentials
Verification: Successful login to Linux shell.

3.2 Action: Update installed packages
Location/Tool: Linux Terminal
Command: sudo yum update
Verification: System lists available updates.

3.3 Action: Confirm and install updates
Location/Tool: Linux Terminal
Command/Setting: Type y when prompted
Verification: Packages are downloaded and installed successfully without errors.

3B. Update Backup Server (Linux - APT)
3.4 Action: Log into backup server
Location/Tool: Backup Server Console
Command/Setting: Use playerone credentials
Verification: Successful login to Linux shell.

3.5 Action: Check for available updates
Location/Tool: Linux Terminal
Command: sudo apt update
Verification: System displays list of available updates.

3.6 Action: Upgrade system packages
Location/Tool: Linux Terminal
Command: sudo apt full-upgrade
Verification: Upgrade process starts.

3.7 Action: Confirm installation
Location/Tool: Linux Terminal
Command/Setting: Type y when prompted
Verification: Installation proceeds.

3.8 Action: Handle installation prompt
Location/Tool: Linux Terminal
Command/Setting: Press q when prompted during installation
Verification: Installation continues and completes successfully.

3.9 Action: Confirm updates completed
Location/Tool: Linux Terminal
Verification: No pending updates remain and process exits without errors.
