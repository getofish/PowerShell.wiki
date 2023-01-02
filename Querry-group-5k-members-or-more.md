PS can throw a fit if you are looking at groups of over 5000 members. In order to get around this you need to be able to export that as a custom group inside of the script. This will let PS ignore its 5k limit and instead it will write directly 

$members = (Get-ADGroup "XXXXXX" -Properties member).member
$members | Foreach-Object {Get-ADUser $_} | Select name, samaccountname | Export-csv -path C:\XXXXXX.csv