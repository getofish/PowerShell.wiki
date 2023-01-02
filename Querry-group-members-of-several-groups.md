In this one we are assigning a variable, in this instance it is the variable $groups. A get command can be used here if you have a file with 100+ group names. might look something like ($groups= Get-content "C:\XXXXXXX.txt)

$groups = "XXXXXX", "XXXXX", "XXXXX", "XXXXXXXX"

$results = foreach ($group in $groups) {
    Get-ADGroupMember $group | select samaccountname, name, @{n='GroupName';e={$group}}, @{n='Description';e={(Get-ADGroup $group -Properties description).description}}
}

$results

$results | Export-csv C:\XXXXXXX.csv -NoTypeInformation