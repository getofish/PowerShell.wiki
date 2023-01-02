The goal for this was to be able to look up users that exist inside of different AD groups.

Get-ADUser -Filter {(department -eq "**insert department name from AD"** -or (department -eq "**insert department name from AD") **feel free to add more or statements or create an array that contains all the department names as needed** } -Properties SamAccountName, GivenName, Title, Department | Select Name,ObjectClass,SamAccountName,Title,Department,enabled | Export-csv -path C:\XXXX.csv -NoTypeInformation

Any text between a ** can be deleted and altered to fit the request. 