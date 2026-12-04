### Scenario

A brute force attack on user accounts, and unusual login attempts and unauthorized access.
- We have windows event logs and Sysmon event logs.

---
### Q1

Looking for brute force there are many techniques, one of them is to look at event code `4625` for failed login attempts, group by source IP, and check how many unique usernames the IP tried to login to but failed:

```
index=goldenspray "event.code"=4625
| stats count(winlog.event_data.TargetUserName) by winlog.event_data.IpAddress
```

Running this query we see:

![](pics/GoldenSpray%20Lab,%201.png)

The `77.91.78.115` IP address failed to login to 16 different accounts, which is suspicious.
- Zooming in on that IP address and checking the usernames:

```
index=goldenspray "event.code"=4625 "winlog.event_data.IpAddress"="77.91.78.115"
| stats count by winlog.event_data.TargetUserName
```

![](pics/GoldenSpray%20Lab,%202.png)

We see that the suspicious IP is trying to login to several accounts, trying different naming conventions to try and login.

Therefore, we can say that this IP is probably that of the attacker, and maybe the attacker managed to actually successfully login after these brute force attempts.

> What is the attacker's IP address?: `77.91.78.115`.

### Q2

To identify the country of origin for this IP address, there is a range of threat intelligence tools we can use to figure this out.
- Trying out [abuseipdb]([https://abudeipdb.com](https://www.abuseipdb.com/check/77.91.78.115)) with this IP address we see that it is from *Finland*.

![](pics/GoldenSpray%20Lab,%203.png)

> What country is the attack originating from?: `Finland`.

### Q3

To find the initial access vector from the attacker's IP, I look for successful logons (event code `4624`) where the source IP is `77.91.78.115`, sorted by time ascending so I can follow the events in order.

```
index=goldenspray "event.code"=4624 winlog.event_data.IpAddress="77.91.78.115"
| sort +_time
```

Observing the results, we see 10 events and they all look similar but with different usernames.
- To make life easier, i will run another query to quickly showcase the information i care about so i can make valid conclusions.
- Each 4624 has two account sections. **Subject** is the account that _requested_ the logon, usually a Windows component. **New Logon** (the `Target*` fields) is the account that _was logged on_. Since I want to know which account the attacker got into, I focus on the `Target*` fields.

```
index=goldenspray "event.code"=4624 winlog.event_data.IpAddress="77.91.78.115"
| sort +_time
| table _time host winlog.event_data.TargetDomainName winlog.event_data.TargetUserName winlog.event_data.LogonType winlog.event_data.LogonProcessName winlog.event_data.AuthenticationPackageName winlog.event_data.WorkstationName
```

When looking at 4624 events, we see 2 events at almost the same time with logon types 3 and 10.
- **Type 3 (Network), `NtLmSsp` / `NTLM`, Process `-`:** NLA checks the credentials before creating a session. The Subject is empty (`NULL SID`) because the request came straight from the client over the network, not from a process on the server. `WorkstationName` is reported by the client, so it shows the attacker's machine name.
- **Type 10 (RemoteInteractive), `User32` / `Negotiate`, Process `svchost.exe`:** the RDP session itself, created by the Remote Desktop service (which runs inside `svchost.exe`). The Subject is now the server's own computer account (e.g. `ST-WIN02$`), because that service asked Windows to create the logon. `WorkstationName` shows the server itself, because the session is created locally.
- **A second Type 10 at the same second:** if the user is an administrator, UAC creates two linked sessions, one standard (`Elevated Token: No`) and one elevated (`Yes`). Each event's `TargetLinkedLogonId` points to the other's `TargetLogonId`, which proves they belong to the same login.

> These 2 events (3 in case of admin) are what showcase a complete login session being created.

![](pics/GoldenSpray%20Lab,%205.png)

We can see this in the picture above. 
- The `mwilliams` user at `17:00:21 - 17:00:23` gets the 3 events as discussed. The first is the NTLM event which validates the credentials, and the next 2 are for creating the session.
- The same happens for `jsmith` afterwards twice.

We also see the first login at `16:56` for the `michaelwilliams` user, but it is only the NTLM type 3 login.
- We see the domain of the account is the same as the host it is on, so this is a local account.
- No logon type 10 event followed, so no session was created.
- This is probably a valid credential hit when the attacker was running the brute force attack, but no foothold was assumed afterwards.

Digging deeper into the `mwilliams` login after, we see the attacker originates from a `kali` machine. (the workstation of the type 3 logon)
- We also see that the attacker manages to login to the `mwilliams` account onto the `ST-WIN02` workstation.
- The account has domain `SECURETECH`.
- We see that the attacker manages to get a hold of a session with that user, hence, the attacker manages to login to the `ST-WIN02` workstation as the `mwilliams` user.
- This can be assumed as the initial foothold the attacker now has.
- We can also show that the second type 10 event is that of the administrator account because of the `Elevated Token` being `Yes`, so the `mwilliams` account is a privileged one.

> What's the compromised account username used for initial access?: `SECURETECH\mwilliams`.

### Q4

First thing is to look at the files created on the host and after the login time and done by the `mwilliams` user.

```
index=goldenspray "event.code"=11 host="ST-WIN02"  "winlog.event_data.User"="SECURETECH\\mwilliams" | sort +_time
| table _time, winlog.event_data.TargetFilename, winlog.event_data.Image
```

![](pics/GoldenSpray%20Lab,%204.png)

We see `OfficeUpdater.exe` created, we see `Backup_Tools.zip` and this gets unzipped to produce `PowerView`, `PsExec`, `mimikatz`. 

But this happens later, maybe something happened before.
- To identify what happens on the infected host, I want to view all the events that happened on the machine while filtering on known event codes that can help me reconstruct a proper timeline.
- we know the host, we know the username, we also know the earliest date we want to look at, that being of the login event (`9/9/24-17:00:21`)
- Looking at the event codes of 1 (process creation), 3 (network connection), 11 (file creation), 13 (registry change, persistence), 29 (executable detected).

With these filters, we also want to see the necessary columns in table format and sort them in ascending time to view the events as they happend.
- Important note to view the `UtcTime` of the events as this is the timestamp of when the event happened. The timestamp in Splunk is that of when the event was logged.

```
index=goldenspray earliest="09/09/2024:17:00:21" host="ST-WIN02" "winlog.event_data.User"="SECURETECH\\mwilliams" event.code IN (1,3,11,13,29) NOT ("event.code"=13 AND "winlog.event_data.Details"="Binary Data") NOT "winlog.event_data.Image"="*\\OneDrive\\OneDrive.exe" 
| table winlog.event_data.UtcTime, event.code, winlog.event_data.Image, winlog.event_data.ProcessId, winlog.event_data.CommandLine, winlog.event_data.TargetFilename, winlog.event_data.ParentImage, winlog.event_data.ParentProcessId, winlog.event_data.ParentCommandLine, winlog.event_data.DestinationIp, winlog.event_data.DestinationPort
| sort + winlog.event_data.UtcTime
```
- Filtering out `OneDrive` and registry changes with `Binary Data` to remove benign and false positive activity.
- This shows us everything we want to see, but the view is not super nice. The column spacing is tough to view simply.

Giving it to Claude, it came up with the idea to place all the columns based on the event code into 1 column for easier visibility:
```
index=goldenspray earliest="09/09/2024:17:00:21" host="ST-WIN02" "winlog.event_data.User"="SECURETECH\\mwilliams" "event.code" IN (1,3,11,13,29)
    NOT ("event.code"=13 AND "winlog.event_data.Details"="Binary Data")
    NOT "winlog.event_data.Image"="*\\OneDrive\\OneDrive.exe"
| rename winlog.event_data.* as *
| eval detail=case(
    'event.code'="1",  "CMD: ".CommandLine,
    'event.code'="3",  "NET: ".DestinationIp.":".DestinationPort,
    'event.code'="11", "FILE: ".TargetFilename,
    'event.code'="13", "REG: ".TargetObject." = ".Details,
    'event.code'="29", "EXE: ".TargetFilename." ".Hashes)
| eval Image=replace(Image, "^.*\\\\", ""), ParentImage=replace(ParentImage, "^.*\\\\", "")
| table UtcTime event.code ProcessId Image ParentProcessId ParentImage detail ParentCommandLine
| sort 0 UtcTime
```

Now, we can see exactly what happens on the machine right after the malicious login and in perfect detail:

![](pics/GoldenSpray%20Lab,%206.png)

We see that explorer with PID `4264` was used to spawn a powershell instance.
- This powershell instance then connected to the attackers Kali machine at port 80, then a file as created right after that, `C:\Windows\Temp\OfficeUpdater.exe`.
- Then, the same explorer with PID `4264` was used to spawn a `cmd` instance with PID `6988`, which ran the `reg` command to change the registry and add a `run` key with the newly created file.

> From this sequence of events, we can conclude that the attacker used explorer to spawn a powershell, connect back to his machine, download a malicious file, then added a run key in the registry with that malicious executable.

> What's the name of the malicious file utilized by the attacker for persistence on `ST-WIN02`?: `OfficeUpdater.exe`.

### Q5

Continuing our analysis on the same query, we scroll down and see the following events:

![](pics/GoldenSpray%20Lab,%207.png)

Looking at this, we see the same activity, the network connection to the attackers IP, then the download of a ZIP file `C:\Users\Public\Backup_Tools.zip`, then some tools are extracted:
- `PowerView` : A PowerShell script from the PowerSploit framework, used for **Active Directory reconnaissance**. It queries the domain controller over LDAP to list users, groups, computers, admin rights, sessions and trust relationships, so the attacker can find valuable accounts and the path to them.
- `PsExec` : A legitimate Sysinternals tool for **running commands on remote machines**. It copies a service binary (`PSEXESVC`) to the target over SMB, creates a service there, and talks to it through named pipes. Attackers use it for **lateral movement** with stolen credentials.
- `mimikatz` : Used to dump credentials and steal them.

All of these tools seem to have been unzipped using explorer in the GUI and were placed in the `C:\Users\Public\Backup_Tools\` directory.

> What is the complete path used by the attacker to store their tools?: `C:\Users\Public\Backup_Tools\`.

---
### Q6

Then, we see network connections being made to an IP and we see mimikatz running. Doing some research, some extra event codes we can show are `10` for process access which is used by mimikatz, and `22` for DNS requests to figure out who the network connections are being made to.
- This will help us identify whether the above extracted tools were used.

Using the help of Claude, the query above was fixed by filtering on the `User` field as well not just the `SourceUser`, and by adding the 2 other necessary event codes:

```
index=goldenspray earliest="09/09/2024:17:00:21" host="ST-WIN02"
    ("winlog.event_data.User"="SECURETECH\\mwilliams" OR "winlog.event_data.SourceUser"="SECURETECH\\mwilliams")
    "event.code" IN (1,3,10,11,13,22,29)
    NOT ("event.code"=13 AND "winlog.event_data.Details"="Binary Data")
    (NOT "event.code"=10 OR "winlog.event_data.TargetImage"="*\\lsass.exe")
    NOT "winlog.event_data.Image"="*\\OneDrive\\OneDrive.exe"
| rename winlog.event_data.* as *
| eval Image=coalesce(Image, SourceImage), ProcessId=coalesce(ProcessId, SourceProcessId)
| eval detail=case(
    'event.code'="1",  "CMD: ".CommandLine,
    'event.code'="3",  "NET: ".DestinationIp.":".DestinationPort,
    'event.code'="10", "ACCESS: -> ".TargetImage." access=".GrantedAccess,
    'event.code'="11", "FILE: ".TargetFilename,
    'event.code'="13", "REG: ".TargetObject." = ".Details,
    'event.code'="22", "DNS: ".QueryName." -> ".coalesce(QueryResults,"-"),
    'event.code'="29", "EXE: ".TargetFilename." ".Hashes)
| eval Image=replace(Image, "^.*\\\\", ""), ParentImage=replace(ParentImage, "^.*\\\\", "")
| table UtcTime event.code ProcessId Image ParentProcessId ParentImage detail ParentCommandLine
| sort 0 UtcTime
```

Running this, we see:

![](pics/GoldenSpray%20Lab,%208.png)

We see that explorer was used to launch another powershell instance, this time with PID `6248`.
- It sets the `ExecutionPolicy` to `Unrestricted` and makes a DNS and connection to `192.168.24.16:389` in the first red box. We can also see that this IP address is that of the `ST-DC01` host, the domain controller.
- It then makes repeated LDAP queries to the same DC in the second red box. This is indicative by the destination port of `389` for LDAP as well as the details of the DNS query.

> This behavior is indicative of PowerView being used to perform reconnaissance. 

Then in the third box, we see `mimikatz` with PID of `3708` being spawned by the same `6248` powershell, and then we see it access the `lsass.exe` process with the `0x1010` access rights.
- This is indicative of mimikatz being used with the necessary access rights to be able to dump credentials.
- We see another mimikatz instance being spawned with PID `528`, but this time, it made network connections to the Domain Controller at ports `135` and `49667`.

The first mimikatz run took place at `2024-09-09 17:27:34.061` and the second at `2024-09-09 17:39:11.231`.
- These timestamps are important to keep in mind as now we want to check what the attacker managed to do after these timestamps.
- We also notice how PowerView and Mimikatz were connecting repeatedly to the Domain Controller, so we can only assume that the attacker managed to dump credentials and that the attacker maybe has some sort of access to the Domain Controller, or is talking with the Domain Controller.

> What's the process ID of the tool responsible for dumping credentials on `ST-WIN02`?: `3708`.

---
### Q7

What to do now is check the logins made on the network after the first mimikatz timestamp.
- we ran a query earlier in [Q3](#Q3) to identify the user that the attacker managed to login with.
- Checking the results there, we see another login being made at `17:34`, a few seconds after the first mimikatz timestamp.
- We see the attacker actually logs in from the `kali` workstation and onto the DC host:

![](pics/GoldenSpray%20Lab,%205.png)

The query we used above was:

```
index=goldenspray "event.code"=4624 winlog.event_data.IpAddress="77.91.78.115"
| sort +_time
| table _time host winlog.event_data.TargetDomainName winlog.event_data.TargetUserName winlog.event_data.LogonType winlog.event_data.LogonProcessName winlog.event_data.AuthenticationPackageName winlog.event_data.WorkstationName
```
- This query is not the best, as we are specifying the IP Address of the attacker machine.
- If the attacker had logged in using the `ST-WIN02`, this event wouldn't have showed up.
- The correct query therefore is:

```
index=goldenspray "event.code" IN (4624) earliest="09/09/2024:17:27:34" NOT winlog.event_data.TargetUserName IN ("*$")
| sort + _time
| table _time host winlog.event_data.TargetDomainName winlog.event_data.TargetUserName winlog.event_data.LogonType winlog.event_data.LogonProcessName winlog.event_data.AuthenticationPackageName winlog.event_data.WorkstationName
```
- Removing accounts that end in `$` as these are machine accounts.

![](pics/GoldenSpray%20Lab,%2010.png)

We see that the `jsmith` account has been logged into and on the Domain Controller, `ST-DC01`, and we see the 3 events that indicative of a login using RDP and that the `jsmith` account is an admin account.

> What's the second account username the attacker compromised and used for lateral movement?: `securetech\jsmith`.

---
### Q8

Next thing to do is to investigate the Domain Controller machine right after the login timestamp of the `jsmith` user to it.
- Using the same logic of the above queries and filtering for benign processes, we see the same behavioral pattern taking place on the domain controller.

```
index=goldenspray earliest="09/09/2024:17:34:00" host="ST-DC01"
    winlog.channel="Microsoft-Windows-Sysmon/Operational"
    "event.code" IN (1, 3, 10, 11, 13, 22, 29)
    NOT ("event.code"=13 AND "winlog.event_data.Details"="Binary Data")
    (NOT "event.code"=10 OR "winlog.event_data.TargetImage"="*\\lsass.exe")
    NOT "winlog.event_data.Image"="*\\OneDrive\\OneDrive.exe"
| rename winlog.event_data.* AS *
| eval Image     = coalesce(Image, SourceImage),
       ProcessId = coalesce(ProcessId, SourceProcessId)
| search ProcessId!=1428 ProcessId!=656 ProcessId!=1288
| eval detail = case(
    'event.code'="1",  "CMD: "        . CommandLine,
    'event.code'="3",  "NET: "        . DestinationIp . ":" . DestinationPort,
    'event.code'="10", "ACCESS: -> "  . TargetImage . " access=" . GrantedAccess,
    'event.code'="11", "FILE: "       . TargetFilename,
    'event.code'="13", "REG: "        . TargetObject . " = " . Details,
    'event.code'="22", "DNS: "        . QueryName . " -> " . coalesce(QueryResults, "-"),
    'event.code'="29", "EXE: "        . TargetFilename . " " . Hashes
  )
| eval Image       = replace(Image,       "^.*\\\\", ""),
       ParentImage = replace(ParentImage, "^.*\\\\", "")
| search Image!="DrvInst.exe" Image!="spoolsv.exe" ProcessId!=4824 ProcessId!=660
| table UtcTime event.code ProcessId Image ParentProcessId ParentImage detail ParentCommandLine
| sort 0 UtcTime
```

![](pics/GoldenSpray%20Lab,%2011.png)

We see a network connection to the attacker's kali machine, then a new executable file called `FileCleaner.exe` found at `C:\Windows\Temp\FileCleaner.exe` gets created.
- This is all done through the `powershell.exe` process with PID `6964`.
- This process is spawned by the `explorer.exe` process with PID `5372`.

There are a lot of events on the domain controller.
- We can filter on process whose parent process ID is `5372` as this is probably the explorer process under the attacker's control after they logged in.
- This will show us all other activity done by the attacker.

![](pics/GoldenSpray%20Lab,%2012.png)

We see that 2 other processes were spawned:
- `5492` -> `cmd.exe`
- `7144` -> `powershell.exe`

We need to view all event codes that have these PIDs as process IDs and parent process IDs to check if they spawned anything.
- We do this for the `5492, 7144, 6964` processes using this query:

```
index=goldenspray earliest="09/09/2024:17:34:00" host="ST-DC01"
    winlog.channel="Microsoft-Windows-Sysmon/Operational"
    "event.code" IN (1, 3, 10, 11, 13, 22, 29)
    NOT ("event.code"=13 AND "winlog.event_data.Details"="Binary Data")
    (NOT "event.code"=10 OR "winlog.event_data.TargetImage"="*\\lsass.exe")
    NOT "winlog.event_data.Image"="*\\OneDrive\\OneDrive.exe"
| rename winlog.event_data.* AS *
| eval Image     = coalesce(Image, SourceImage),
       ProcessId = coalesce(ProcessId, SourceProcessId)
| search ProcessId IN (5492, 7144, 6964) OR ParentProcessId IN (5492, 7144, 6964)
| search ProcessId!=1428 ProcessId!=656 ProcessId!=1288
| eval detail = case(
    'event.code'="1",  "CMD: "        . CommandLine,
    'event.code'="3",  "NET: "        . DestinationIp . ":" . DestinationPort,
    'event.code'="10", "ACCESS: -> "  . TargetImage . " access=" . GrantedAccess,
    'event.code'="11", "FILE: "       . TargetFilename,
    'event.code'="13", "REG: "        . TargetObject . " = " . Details,
    'event.code'="22", "DNS: "        . QueryName . " -> " . coalesce(QueryResults, "-"),
    'event.code'="29", "EXE: "        . TargetFilename . " " . Hashes
  )
| eval Image       = replace(Image,       "^.*\\\\", ""),
       ParentImage = replace(ParentImage, "^.*\\\\", "")
| search Image!="DrvInst.exe" Image!="spoolsv.exe" ProcessId!=4824 ProcessId!=660
| table UtcTime event.code ProcessId Image ParentProcessId ParentImage detail ParentCommandLine
| sort 0 UtcTime
```

![](pics/GoldenSpray%20Lab,%2013.png)

We see in the first box that a scheduled task is created with the name `FilesCheck`.

From here we can see the same activity at `17:42` where the `BackupRunner.exe` executable file is created then is run with PID `2900`, which should be investigated.
- We also a `klist` command being run at `17:48`. This is used to list the Kerberos tickets on the machine in the current logon session.

> Can you provide the scheduled task created by the attacker for persistence on the domain controller?: `FilesCheck`.

---
### Q9

Looking at `BackupRunner.exe` using its PID and checking its activity:

```
index=goldenspray host="ST-DC01" winlog.channel="Microsoft-Windows-Sysmon/Operational"
    ("winlog.event_data.ProcessId"=2900 OR "winlog.event_data.ParentProcessId"=2900
     OR "winlog.event_data.SourceProcessId"=2900)
| rename winlog.event_data.* AS *
| sort 0 UtcTime
| stats count by event.code
```

![](pics/GoldenSpray%20Lab,%2014.png)

We see an interesting collection of events, investigating these:

```
index=goldenspray host="ST-DC01" winlog.channel="Microsoft-Windows-Sysmon/Operational"
    ("winlog.event_data.ProcessId"=2900 OR "winlog.event_data.ParentProcessId"=2900
     OR "winlog.event_data.SourceProcessId"=2900)
| rename winlog.event_data.* AS *
| sort 0 UtcTime
| table UtcTime, event.code, ProcessId, ParentProcessId, ImageLoaded, DestinationIp, DestinationPort, OriginalFileName, QueryName, QueryResults, SourcePort
```

![](pics/GoldenSpray%20Lab,%20new.png)

From here, we can see that this file is actually another executable pretending to be something else but is actually `mimikatz`.
- We then see that it is run, and connects locally to the Domain Controller, `ST-DC01`, probably after running a certain command.
- This is the same behavior we saw of `mimikatz` being used on the `ST-WIN02` host, connecting to the DC using the same ports of `49667` and `135` as destination.

Now, we know mimikatz was executed on the domain controller and targeting ports `49667` and `135`.
- We also know that `klist` was run a few seconds after from our earlier queries. Check out [Q8](#Q8).

I think what i want to do now is investigate the windows event logs during that time of `backuprunner.exe` or `mimikatz`, and the `klist`, to see what the attacker did or tried to do.
- Looking at the event codes present in the other logging channels, the `security` channel looks like a nice next hop.
- We also filter on the domain controller host `ST-DC01` and the `jsmith` user. 

```
index=goldenspray host="ST-DC01" "jsmith" "winlog.channel"="Security" 
| stats  count BY winlog.channel event.code
```

![](pics/GoldenSpray%20Lab,%20codes.png)

The event codes are:
- `4624`: account was logged on to
- `4648`: login using explicit credentials
- `4768`: A TGT Kerberos ticket was requested
- `4769`: A TGS Kerberos ticket was requested

Giving this information to Claude and asking for a query that showcases the relevant details from these event codes so we can analyze:

```
index=goldenspray host="ST-DC01" "jsmith" winlog.channel="Security"
    "event.code" IN (4624, 4648, 4768, 4769)
| rename winlog.event_data.* AS *
| table _time event.code SubjectUserName TargetUserName LogonType AuthenticationPackageName IpAddress WorkstationName TargetServerName ProcessName ServiceName TicketEncryptionType
| sort 0 _time
```

Going through the results, we see nothing special or new from what we know, but we do see that the ticket encryption type is `0x17`, which is `RC4-HMAC`.
- This can be found in the ticket encryption type field of the `4768` or `4769` events.

> What type of encryption is used for Kerberos tickets in the environment?: `RC4-HMAC`.

---
### Q10

We know from before that the `jsmith` user managed to authenticate to the `WIN-FS01` host from the kali host. (Check [Q3](#Q3)).
- Therefore, the attacker did not jump laterally from the domain controller to the `WIN-FS01` host as what i was trying to reach, the credentials worked for the `jsmith` account and that allowed the attacker to jump there.
- The impact and what the attacker did on the DC I still don't know.

> the login happened at `17:50:00`.

We can now investigate the `WIN-FS01` host using the same style query that shows the `sysmon` events.

```
index=goldenspray earliest="09/09/2024:17:50:13" host="ST-FS01"
    winlog.channel="Microsoft-Windows-Sysmon/Operational"
    "event.code" IN (1, 3, 10, 11, 13, 22, 29)
    NOT ("event.code"=13 AND "winlog.event_data.Details"="Binary Data")
    (NOT "event.code"=10 OR "winlog.event_data.TargetImage"="*\\lsass.exe")
    NOT "winlog.event_data.Image"="*\\OneDrive\\OneDrive.exe"
| rename winlog.event_data.* AS *
| eval Image     = coalesce(Image, SourceImage),
       ProcessId = coalesce(ProcessId, SourceProcessId)
| search NOT ProcessId IN (1348, 616, 336, 2236, 3400, 4988)
| eval detail = case(
    'event.code'="1",  "CMD: "        . CommandLine,
    'event.code'="3",  "NET: "        . DestinationIp . ":" . DestinationPort,
    'event.code'="10", "ACCESS: -> "  . TargetImage . " access=" . GrantedAccess,
    'event.code'="11", "FILE: "       . TargetFilename,
    'event.code'="13", "REG: "        . TargetObject . " = " . Details,
    'event.code'="22", "DNS: "        . QueryName . " -> " . coalesce(QueryResults, "-"),
    'event.code'="29", "EXE: "        . TargetFilename . " " . Hashes
  )
| eval Image       = replace(Image,       "^.*\\\\", ""),
       ParentImage = replace(ParentImage, "^.*\\\\", "")
| table UtcTime event.code ProcessId Image ParentProcessId ParentImage detail ParentCommandLine
| sort 0 UtcTime
```
- After removing some noise and skimming through the results, we see:

![](pics/GoldenSpray%20Lab,%20final.png)

We see the same flow of an explorer opening a powershell instance and then doing some stuff.
- Filtering on that `4460` PID:

```
index=goldenspray host="ST-FS01" winlog.channel="Microsoft-Windows-Sysmon/Operational"
    ("winlog.event_data.ProcessId"=4460 OR "winlog.event_data.ParentProcessId"=4460
     OR "winlog.event_data.SourceProcessId"=4460)
| rename winlog.event_data.* AS *
| sort 0 UtcTime
| table UtcTime, event.code, ImageLoaded, TargetFilename, DestinationIp, DestinationPort, OriginalFileName, QueryName, QueryResults, SourcePort
```

![](pics/GoldenSpray%20Lab,%20zip.png)

Here we see that a zip file was created, possibly for exfiltration.
- Checking this host for events after that time frame to see if any exfiltration attempts took place.
- looking at event code 3 in particular.
- Nothing to be seen.

> Can you provide the full path of the output file in preparation for data exfiltration?: `C:\Users\Public\Documents\Archive_8673812.zip`.

---
