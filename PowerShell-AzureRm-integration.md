











As discussed in previous session to create  Azure cloud  infrastructure ,we need to address availability of below
 
*  A VM   name
*  A VM Disk HDD/SSD
*  A storage 
*  An IP Address 
*  A network card
*  A network /subnetwork
*  An authentication
*  A security group
*  A zone(central,east,west,south,north)

This can be done via webportal or Web Cli or Azure Cli or Powershell CLI.

To address the same through powershell we need to perform below steps
* Open the powershell in Admin mode
* Verify if PowerShell has PowerShellGet Module Installed.
  > Get-Module PowerShellGet -list | Select-Object Name,Version,Path


