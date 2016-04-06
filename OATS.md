# OATS Prerequisites
* Turn off pop-up blocker in all browsers
* Turn off auto updates in all browsers
* Firefox: Tools->Options->Advanced Tab-> Updates Tab->Select "Never check for updates" radio button
* Always run OpenScript in administrator mode
* Always install and use only ESR version of Firefox to run OpenScript tests. Use below link to download Firefox ESR
[Firefox Older Releases](https://ftp.mozilla.org/pub/firefox/releases/)
* Tested below browsers with OATS Version: 12.5.0.2 Build 537, they are working fine  
  **Firefox Setup 24.8.1esr.exe**  
  **IE8**
* Before recording any script in Forms Functional Test Module, you must run the Forms/EBS application at least once before attempting to record a script with OpenScript on that machine. This ensures that required JRE/Jinitiator has been installed and also verifies that forms applications can run successfully on that machine inside of Internet Explorer.
Browser Settings - click here to see MOS note 389422.1

* Accessing Oracle Forms requires Sun JRE. MOS note 389422.1 lists the minimum supported version. There is no maximum. If you do not already have Sun Java installed, you will be prompted to install when accessing Forms mode the first time. In order to allow Sun Java to be installed automatically, you should add *.infosemantics.net to the list of trusted sites for your web browser. For Internet Explorer, click Tools–>Internet Options–>Security–>Trusted Sites. Then, click on the "Sites..." button. Enter *.infosemantics.net in the "Add this Web site the the zone" field and click Add. Make sure that "Require server verification (https:) for all sites in this zone" is unchecked. Check that *.infosemantics.net is in the allow list for your popup blocking settings. The Oracle Forms mode interface needs to open several additional browser windows and if it is blocked, Oracle Forms will fail to load.
 
* Turn off automatic java updates
  Find and launch the Java Control Panel.
  Click the Update tab to access the settings.
  To enable Java Update to automatically check for updates, select the Check for Updates Automatically check box. 
  To disable Java Update, deselect the Check for Updates Automatically check box.

* Forms opening directly for a user in R12. To avoid this, set "Applications Start Page" profile option to empty.

# Oracle Test Manager
* Browser won't be visible when running tests from OTM. In order to see browser, you need to stop agent service using "services.msc" and then execute below command from command prompt

  **C:\OracleATS\agentmanager\bin\AgentManagerService.exe -c C:\OracleATS\agentmanager\bin\AgentManagerService.conf**
* think time will be ignored when running test from OTM. If you want think time, then you need to pass below command as command line arugment.
  
  **-delayPercentage 1**
### Running Tests on Remote Systems

* When you run a test, you can specify the workstation to run it on. Workstations are configured using the Systems Manager. To run Oracle OpenScript tests on remote systems, you must also install the Oracle Application Testing Suite Remote Agent on the remote system and configure Remote Agent Service login credentials. See the "Installing the Oracle Load Testing Remote Agent" section in the Oracle Application Testing Suite Release Notes for additional information about installing the agent and configuring the login credentials.