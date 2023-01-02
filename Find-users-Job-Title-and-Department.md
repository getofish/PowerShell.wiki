Got asked to create a lookup for users job title. This could be modified to find all users who share common job title. 

$users = ForEach ($user in $(Get-Content C:\XXXXXXX.txt)) {

    Get-AdUser $user -Properties Department,title
        
}
    
 $users |
 Select-Object SamAccountName,Department,title |
 Export-CSV -Path C:XXXXXX.csv -NoTypeInformation