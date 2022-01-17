# STEPS TO MAKE YOUR POWERSHELL WORK IN YOUR COMPUTER 

### STEP 1:
Go to Start --> Click on Search and Type PowerShell

![powershell first step](https://github.com/desaiyang/DevOps/blob/main/powershell-01.png)

### STEP 2:
Right Click on PowerShell Icon and Pin to Start and TaskBar.

![powershell second step](https://github.com/desaiyang/DevOps/blob/main/powershell-1.png)

### STEP 3:
Right Click on PowerShell Icon in TaskBar and Run as Administrator

![powershell third step](https://github.com/desaiyang/DevOps/blob/main/PowerShell/powershell-2.png)

Create a file called myfirst-powershell.ps1 as below ..

`################################################################################`
`#`
`#################################################################################`
`#It sets running the script as administrator`
`Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Force`

`# Creates a log file called d1.log.`
`Start-Transcript -Path "C:\DevOps\Logs\d1.log" -Append`

`#Runs the command hostname in the powershell prompt and assigns it to a variable called $Hostname`
`$Hostname = hostname`

`#Checks if you are logged in to DYNCWIN81?`
`#For you --- open a command prompt or powershell prompt and type hostname --- thats how you get the`
`#hostname to put in below if condition, if you give a different name the script will error out.`
`if ($Hostname -eq 'DYNCWIN81')`
`{`
	`echo ""`
	`echo "***************************************************************************"`
	
	`echo "" `
	`echo "You are logged in to $hostname."`
	`echo ""`
	`echo "***************************************************************************"`
`}`
`Stop-Transcript`