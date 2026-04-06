# EVENT_LOG_IN_WINDOWS
#21
........................................................................................................................................



📌 Windows Event Log Analysis – Notes
📖 Overview
Windows Event Logs record system, security, and application activities. These logs are essential for monitoring, troubleshooting, and detecting suspicious behavior.
Logs are analyzed using Event Viewer and can also be accessed via PowerShell.
📂 Types of Windows Event Logs
1. Security Log
Records authentication and access events
Used for detecting unauthorized access
Important Event IDs:
4624 → Successful login
4625 → Failed login
4720 → User account created
1102 → Audit log cleared
2. System Log
Records OS and hardware-related events
Important Event IDs:
6005 → System start
6006 → System shutdown
7036 → Service state change
3. Application Log
Records events from installed applications
4. Setup Log
Records installation and update activities
⚙️ Accessing Event Logs
Using:
Event Viewer
Steps:
Press Win + R
Type eventvwr
Navigate to:
Windows Logs → Security / System / Application
🔍 Log Analysis Process
Select the relevant log type
Apply filters (Event ID, time range)
Examine event details:
Account Name
Time
Source
Identify patterns
Correlate multiple events
💻 PowerShell Commands
Basic command:
PowerShell
Get-WinEvent -LogName Security
Filter by Event ID:
PowerShell
Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4625}
🔎 Common Attack Pattern

4625 → 4625 → 4625 → 4624
👉 Interpretation:
Multiple failed login attempts
Followed by successful login
Indicates possible brute force attack
💡 Key Points
Logs provide visibility into system activities
Event IDs help identify specific actions
Filtering is essential for efficient analysis
Correlation of events is required for detecting attacks
🚨 Use Cases
Detecting unauthorized login attempts
Monitoring system activity
Investigating security incidents
Troubleshooting system issues

..................................................................



Account Name → Who performed the action
Logon Type → How access happened
Source IP / Workstation Name → From where
Timestamp → When it happened
Process Name → What triggered it
👉 If you ignore these, you’re not analyzing—you’re just reading.

🔑 Logon Types (Important for Security Analysis)
Type 2 → Interactive (local login)
Type 3 → Network (shared resources)
Type 10 → Remote Desktop (RDP)

👉 Why this matters:
Type 10 login at odd time = possible remote attack

⚠️ Indicators of Suspicious Activity
Multiple 4625 events in short time
Login success after failures
Log cleared (1102)
Unknown account created (4720)
Login at unusual hours

👉 These are not “events”—these are signals
🔗 Event Correlation (Real Skill)
Don’t analyze logs individually. Build sequences.
Example:

4625 → 4625 → 4624 → 4720 → 7036

👉 Meaning:
Failed attempts
Successful login
Account created
Service activity
➡️ Possible full compromise

⏱️ Timeline Analysis
Steps:
Arrange events by time
Identify first suspicious activity
Track sequence of actions
Identify impact

👉 Without timeline, you miss the attack story.
💻 Advanced PowerShell Usage
Instead of basic commands, show filtering:
PowerShell
Get-WinEvent -FilterHashtable @{
 LogName='Security'
 ID=4625
 StartTime=(Get-Date).AddHours(-1)
}

👉 Counts failed logins:
PowerShell
(Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4625}).Count

👉 Extract usernames:
PowerShell
Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4625} | Select-Object -ExpandProperty Message

🧪 Limitations of Event Logs
Logs can be deleted (1102 event)
High volume → hard to analyze manually
Requires correlation tools for large environments

🔄 Integration with SIEM
Tools like:
Splunk
Graylog

👉 Purpose:
Centralized logging
Real-time alerts
Event correlation
🧩 Real-World Use Cases
Detect brute force attacks
Monitor admin activity
Identify insider threats
Track system changes
