## Customized auditing with PowerShell notification channels
![](images/ui-page-auditing-powershell-channel.png)

Access Manager's auditing framework allows you to extend the product's auditing capabilities through the use of PowerShell scripts. Using a PowerShell notification channel, you can send audit events to any system you can connect to with PowerShell.

## Example script 

The following script is a very simple example that extracts some audit information from the supplied hashtable, and writes to the PowerShell information stream.

```ps
function Write-AuditLog{
    param(
    [hashtable]$tokens,
    [bool]$isSuccess
)
    Write-Information "We're in PowerShell for auditing!";

    $user = $tokens["{user.MsDsPrincipalName}"]
    $computer = $tokens["{computer.MsDsPrincipalName}"]
    $result = $tokens["{AuthzResult.ResponseCode}"]
    $accessType = $tokens["{AuthzResult.AccessType}"]

    if ($isSuccess)
    {
        Write-Information "User $user successfully requested $accessType access to $computer";
    }
    else
    {
        Write-Information "User $user was denied $accessType access to $computer with response code $result";
    }
}

```

## Parameters
### $tokens
The `$tokens` variable is a hashtable of keys and values that contain information about the access request. See the `Available variables` section below for the list of available variables you can use.

### $isSuccess
A boolean value that indicates if this audit event represents a successful access granted event or a failure.

## Logging information
You can use the Write-Information, Write-Warning, Write-Verbose cmdlets to write to the AMS log file. Note that if you use Write-Error, or if an exception is thrown and not handled, the auditing event will fail. If you tick the `Deny the user's request if the delivery of this notification fails` option, the user's request will be denied.

## Performance
If you use the `Deny the user's request if the delivery of this notification fails`, the user's access request cannot be granted until your script completes.  From the user's perspective, they will be waiting in the browser while the audit event takes place. If you have a slow script, or lots of scripts, this wait time may seem excessive.

If you do not use this option, the user is granted their access request, and the audit event is delivered asynchronously. Any failures will be logged in the AMS logs, but the user will not be denied access.

## Available variables

#### {user.SamAccountName}
The user's samAccountName

#### {user.MsDsPrincipalName}
The user's NT4-style domain name (eg `domain\user`)

#### {user.DisplayName}
The user's displayName

#### {user.UserPrincipalName}
The user's UPN

#### {user.Sid}
The user's SID

#### {user.DistinguishedName}
The user's distinguished name

#### {user.Description}
The description attribute of the user in Active Directory

#### {user.EmailAddress}
The user's email address

#### {user.Guid}
The objectGUID of the user in Active Directory

#### {user.GivenName}
The user's given name

#### {user.Surname}
The user's surname

#### {computer.SamAccountName}
The samAccountName of the computer

#### {computer.MsDsPrincipalName}
The NT4-style name of the computer (eg `domain\pc1`)

#### {computer.DistinguishedName}
The distinguishedName of the computer

#### {computer.Description}
The description attribute of the computer in Active Directory

#### {computer.DisplayName}
The display name of the computer

#### {computer.Guid}
The objectGUID of the computer in Active Directory

#### {computer.Sid}
The SID of the computer in Active Directory

#### {computer.LapsExpiryDate}
The current expiry date of the local admin password

#### {request.ComputerName}
The exact string provided by the user in the computer name field of the access request

#### {request.Reason}
The user-supplied reason for the access request

#### {AuthzResult.MatchedRuleDescription}
The friendly description of the rule that granted access to the user

#### {AuthzResult.MatchedRule}
The ID of the rule that granted access to the user

#### {AuthzResult.ResponseCode}
A response code that represents the result of the authorization decision. 
Valid values are;
- `Success`: The user was granted access to the specified computer
- `Undefined`: No authorization state is provided. The user's access was denied.
- `NoMatchingRuleForComputer` : There were no authorization rules that applied to the specific computer. The user's access was denied.
- `NoMatchingRuleForUser`: There were no rules that specifically granted access to a user. The user's access was denied.
- `ExplicitlyDenied`: Reserved for future use. The user's access was denied.
     
#### {AuthzResult.AccessType}
The type of access that was evaluated. 
Valid values are;
- `LocalAdminPassword`
- `LocalAdminPasswordHistory`
- `Jit`

#### {AuthzResult.AccessTypeDescription}
A friendly name for type of access that was evaluated. 
Valid values are;
- `Local admin password`
- `Local admin password history`
- `Just-in-time access`


#### {message}
Additional auditing information generated by the system

#### {request.IPAddress}
The IP address of the users request

#### {request.Hostname}
The hostname (if available) obtained from doing a reverse lookup of the IP address

#### {datetime}
The date and time of the access request, in the local time zone of the server

#### {datetimeutc}
The date and time of the access request, in UTC time
