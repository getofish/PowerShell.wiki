I created this script to assist in an Operating systems overhaul project, we were worried about old OS's still being in network. The first line for the Get Content was given to me by our server team. This script utilized that file. The same concept can be used. a txt file filled with asset names, the get content just tells the script what names to look up. The company was a windows shop and was set to look for windows OS. If the device was up but an OS could not be found the assumption was Linux. 

Get-Content "C:\XXXX.txt"  | ForEach-Object{
$os_name=$null
$os_version=$null
$errorMsg=''
Try
{
$os_name = (Get-WmiObject Win32_OperatingSystem -ComputerName $_ ).Caption
}
catch
{
$errorMsg=$_.Exception.Message
}
if(!$os_name){
$os_name = "The machine is unavailable $errorMsg"
$os_version = "The machine is unavailable"
}
else{
$os_version = (Get-WmiObject Win32_OperatingSystem -ComputerName $_ ).Version 
}
New-Object -TypeName PSObject -Property @{
ComputerName = $_
OSName = $os_name
OSVersion = $os_version 
}} | Select ComputerName,OSName,OSVersion |
Export-Csv "C\XXXXX.csv" -NoTypeInformation -Encoding UTF8