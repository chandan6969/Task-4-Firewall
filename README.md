# Task 4: Setup and Use a Firewall on Windows

## Objective
Configure and test basic firewall rules to allow or block network traffic.

## Tool Used
Windows Defender Firewall with Advanced Security.

## Steps Performed
1. Opened Windows Firewall using `wf.msc`.
2. Inspected existing inbound rules.
3. Created an inbound TCP rule for port 8080.
4. Configured the rule to block connections.
5. Applied the rule to Domain, Private and Public profiles.
6. Tested connectivity using PowerShell.
7. Verified the firewall rule status.
8. Disabled the temporary test rule to restore the original configuration.

## Test Command
```powershell
Test-NetConnection localhost -Port 8080
```

## Verification Command
```powershell
Get-NetFirewallRule -DisplayName "Block TCP Port 8080" | Select-Object DisplayName, Enabled, Action
```

## Result
The TCP connection test failed. The firewall rule was subsequently disabled, and its status was verified as False.

Note: The failed connection alone does not establish that the firewall caused the failure.

## Conclusion
Learned basic Windows Firewall configuration, inbound traffic filtering, TCP ports and firewall rule management.

## Screenshots
- firewall_rule.png
- firewall_test.png
- firewall_verification.png