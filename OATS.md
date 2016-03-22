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

# Oracle Test Manager
* Browser won't be visible when running tests from OTM. In order to see browser, you need to stop agent service using "services.msc" and then execute below command from command prompt

  **C:\OracleATS\agentmanager\bin\AgentManagerService.exe -c C:\OracleATS\agentmanager\bin\AgentManagerService.conf**
* think time will be ignored when running test from OTM. If you want think time, then you need to pass below command as command line arugment.
  
  **-delayPercentage 1**
### Running Tests on Remote Systems

* When you run a test, you can specify the workstation to run it on. Workstations are configured using the Systems Manager. To run Oracle OpenScript tests on remote systems, you must also install the Oracle Application Testing Suite Remote Agent on the remote system and configure Remote Agent Service login credentials. See the "Installing the Oracle Load Testing Remote Agent" section in the Oracle Application Testing Suite Release Notes for additional information about installing the agent and configuring the login credentials.