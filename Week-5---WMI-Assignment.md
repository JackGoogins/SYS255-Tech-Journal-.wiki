### Terms and New Cmds
Code: Get-WMiObject -list | where { $_.Name -ilike "Win32_NetworkAdapterSetting[IPv4 Address, Default Gateway, DNS Server]*"} | sort-object
<pre>
1.) Get-ExecutionPolicy : way to run Powershell scripts without doing so dynamically
    ** May be restricted, use Set-ExecutionPolicy
 
2.) Update-Help : update and add documentation to Powershell ISE 
    ** Must be an admin to run this command because it is going to install things requiring administrative access. 
    ** Ignore error messages

3.) -Examples : shows how to run cmdlet and gives examples people use to run the cmdlet.
    ** ex.) Get-Help Get-Process -Examples

4.) -detailed : What options and switches are for when using Get-Help

5.) -Full: Full documentation (get-Help) for a cmdlet. 

6.) Set-ExecutionPolicy unrestricted 
    ** check yes to all when warning pops up. 

7.) Get-WMI; Left hand side is classes, as Admin use caution because you are able to modify your system at a low level (like changing registry)

8.) Get WMiobject -Class: Telling powershell we are looking for a specific class 
    ** -Class Win32_service (Different from get-Service because you can get the path)
           Ex.) Win32_service | get-member = path name and process ID avaiable and shown
           Ex.) select : grab the path name, name of service, and process (PathName is essential when looking for compromise)

9.) get-wmioject -list | where { $_.Name -ilike "Win32_*"} : list of name "Win32", asterisks for filtering ones you are looking for (in this case Win32)
    **  get-wmioject -list | where { $_.Name -ilike "Win32_*"} | sort-object : For alphabetical order 
           Ex.) "Win32_[n_o]*" = sorts classes n through o 

10.) Get-WMiObject -Class Win32_Account : lists all accounts for local and domain system and prints on screen. Shows more users than if you used the cmd 
     prompt. 
      Ex.) | get-member = you can find SID, full user install date, password required and expires date, etc.   (Run as Admin)
         ** InstallDate; important to see if user is legit or see if account has been compromised
         ** SID: shows user string to see if user created an account or elevated an account to Admin
         ** PasswordRequired: shows if usercreates backdoor, you can see if user marked it as no password required to login later on. 
         ** PasswordExpires: Ensures all users have proper settings in place if policy states accounts expire at certain time. 
</pre>
