# Prerequisite
1. Install Jenkins from https://jenkins.io/download/.
2. Install Visual Studio from https://www.visualstudio.com/vs/community/.

# Configure
1. Setup Jenkins server according to wizard. 
   It would be good to install recommend plugins for Jenkins.
2. New a job and enter a item name.
   Select "Github Organization" to create job for all repository under your account.
3. Install plugin on demand.
   Email Extension Plugin, Email Extension Template Plugin - send email with attachment
   MSBuild Plugin - build vs solution
   Pipeline Utility Steps - zip files
4. Go to "Manage Jenkins" -> "Config System" and setup Github server and SMTP server on "Extended Email Notification".
5. Go to "Manage Jenkins" -> "Global Tool Configuration" and set the path for MSBuild.
6. Create credentials to access github repositories and check out codes from specific repository.

# Tips
1. Enable debug mode in "Config System" page to get detailed error information. 
2. Some SMTP servers will block attachments with specific extensions. 
   `SendFailedException message: 552-5.7.0 This message was blocked because its content presents a potential security issue. Please visit`
