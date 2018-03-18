# Create  Windows2016 VM in Azure using  Powershell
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
* Verify if PowerShell has PowerShellGet Module Installed. ( in windows 10)

  > Get-Module PowerShellGet -list | Select-Object Name,Version,Path
<PRE>Name          Version Path
 ----          ------- ----
 PowerShellGet 1.0.0.1 C:\Program Files\WindowsPowerShell\Modules\PowerShellGet\1.0.0.1\PowerShellGet.psd1</PRE>

If not Download 64bit  and install from 
> https://www.microsoft.com/en-us/download/details.aspx?id=51451
execute again
 > Get-Module PowerShellGet -list | Select-Object Name,Version,Path
<PRE>Name          Version Path
 ----          ------- ----
 PowerShellGet 1.0.0.1 C:\Program Files\WindowsPowerShell\Modules\PowerShellGet\1.0.0.1\PowerShellGet.psd1</PRE>

* checking the version of azure power shell:
> Get-Module AzureRM -list | Select-Object Name,Version,Path
 
it should show

Name    Version Path
----    ------- ----
AzureRM 5.5.0   C:\Program Files\WindowsPowerShell\Modules\AzureRM\5.5.0\AzureRM.psd1
 
if not execute

<pre>* Install-Module Azurerm

if we Notice that we're downloading from an untrusted repository. Here's how to use Set-PSRepository to make the PSGallery trusted:

* Set-PSRepository -Name PSGallery -InstallationPolicy Trusted

* Import-Module Azurerm</pre>

# Now login to Azure account: in powershell

> Login-AzureRmAccount
![mahua_login](https://github.com/mahuadasgupta/azuretrainingdocs/blob/master/images/azurelogin-mahua.png)
# Create an Azure ResourceGroup 
>  New-AzureRmResourceGroup -Name 'AzuretrainingPowershellGroup' -Location 'south central US'
# Verify  AzureRSgroup

![AzureResourceGroup](https://github.com/mahuadasgupta/azuretrainingdocs/blob/master/images/Azure_tr_RG_basic.png)

# Variables for common values
<pre>$resourceGroup = "AzuretrainingPowershellGroup"
$location = "South Central US"
$vmName = "Azuretraining"</pre>

# Create a subnet configuration
$subnetConfig = New-AzureRmVirtualNetworkSubnetConfig -Name AzuretrainingPowershellGroupSubnet -AddressPrefix 192.168.2.0/24

# Create a virtual network
$vnet = New-AzureRmVirtualNetwork -ResourceGroupName $resourceGroup -Location $location `
  -Name AzureTrainingCustomvNET -AddressPrefix 192.168.0.0/16 -Subnet $subnetConfig

# Create a public IP address and specify a DNS name
 $publicIp = New-AzureRmPublicIpAddress -ResourceGroupName $resourceGroup -Location $location `
  -Name "AzureTraining$(Get-Random)" -AllocationMethod Dynamic -IdleTimeoutInMinutes 4
$publicIp | Select-Object Name,IpAddress

# Create an inbound network security group rule for port 3389
<pre>$nsgRuleRDP = New-AzureRmNetworkSecurityRuleConfig -Name AzureTrainingSecurityGroupRuleRDP  -Protocol Tcp `
  -Direction Inbound -Priority 1000 -SourceAddressPrefix * -SourcePortRange * -DestinationAddressPrefix * `
  -DestinationPortRange 3389 -Access Allow</pre>

# Create a network security group
$nsg = New-AzureRmNetworkSecurityGroup -ResourceGroupName $resourceGroup -Location $location `
  -Name AzureTrainingSecurityGroup -SecurityRules $nsgRuleRDP

# Create a virtual network card and associate with public IP address and NSG
$nic = New-AzureRmNetworkInterface -Name AzureTrainingNic1 -ResourceGroupName $resourceGroup -Location $location `
  -SubnetId $vnet.Subnets[0].Id -PublicIpAddressId $publicIp.Id -NetworkSecurityGroupId $nsg.Id

# Create user object
$cred = Get-Credential -Message "Enter a username and password for the virtual machine."
![authentication](https://github.com/mahuadasgupta/azuretrainingdocs/blob/master/images/Create_Authentication.png)

# Create a virtual machine configuration
$vmConfig = New-AzureRmVMConfig -VMName $vmName -VMSize Standard_A1 |
  Set-AzureRmVMOperatingSystem -Windows -ComputerName $vmName -Credential $cred |
  Set-AzureRmVMSourceImage -PublisherName MicrosoftWindowsServer -Offer WindowsServer -Skus 2016-Datacenter -Version latest |
  Add-AzureRmVMNetworkInterface -Id $nic.Id
![allowed disk](https://github.com/mahuadasgupta/azuretrainingdocs/blob/master/images/azure_tr_disk_sizes_central.png)
# Create a virtual machine
New-AzureRmVM -ResourceGroupName $resourceGroup -Location $location -VM $vmConfig

Once this is done go  to azure portal and  verify VM creation





