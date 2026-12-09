# PowerShell

## Fundamentals, Scripting, Automation, and Cybersecurity

PowerShell is an object oriented command shell, scripting language, and automation framework developed by Microsoft. Unlike traditional shells that primarily exchange text, PowerShell commands generally return .NET objects. These objects contain properties and methods that can be accessed, filtered, transformed, and passed between commands.

PowerShell is particularly useful for Windows administration, network troubleshooting, security auditing, incident response, digital forensics, and repetitive administrative tasks.

> **Lab requirements:** Use a Windows virtual machine or a system you are authorized to administer. Most examples work in Windows PowerShell 5.1 and PowerShell 7. Windows specific modules and commands may not be available on Linux or macOS. Administrator privileges are only needed for operations that require them. Internet access is needed for the API exercises.

## Table of Contents

1. [PowerShell environments](#1-powershell-environments)
2. [Cmdlets and command discovery](#2-cmdlets-and-command-discovery)
3. [Output and variables](#3-output-and-variables)
4. [Data types and collections](#4-data-types-and-collections)
5. [Operators](#5-operators)
6. [File and directory management](#6-file-and-directory-management)
7. [Conditional statements](#7-conditional-statements)
8. [Objects and pipelines](#8-objects-and-pipelines)
9. [Website requests and APIs](#9-website-requests-and-apis)
10. [Process management](#10-process-management)
11. [Reading and writing files](#11-reading-and-writing-files)
12. [Loops](#12-loops)
13. [Functions and parameters](#13-functions-and-parameters)
14. [Error handling](#14-error-handling)
15. [Scripts and execution policies](#15-scripts-and-execution-policies)
16. [Windows system administration](#16-windows-system-administration)
17. [Networking](#17-networking)
18. [Cybersecurity and digital forensics](#18-cybersecurity-and-digital-forensics)
19. [Capstone project](#19-capstone-project)
20. [Challenge solutions](#20-challenge-solutions)
21. [Command reference](#21-command-reference)
22. [References](#22-references)

## 1. PowerShell Environments

### Windows PowerShell 5.1

Windows PowerShell is built on the .NET Framework and is included with modern Windows installations. The `v1.0` directory name is historical and does not indicate the installed PowerShell version.

**Executable location (typical 64 bit Windows installation):**

```text
C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe
```

> <img src="https://i0.wp.com/windowsloop.com/wp-content/uploads/2021/12/open-windows-terminal-as-admin-201221.jpg?resize=1024%2C573&ssl=1" alt="Opening Windows Terminal as administrator" width="800" />

### Windows PowerShell ISE

The Integrated Scripting Environment (ISE) provides a script editor, syntax highlighting, debugging, and an interactive console. It is intended for Windows PowerShell 5.1 and does not host PowerShell 7.

```text
C:\Windows\System32\WindowsPowerShell\v1.0\powershell_ise.exe
```

> <img src="https://user.oc-static.com/upload/2022/04/26/16509977637453_image107.png" alt="Windows PowerShell Integrated Scripting Environment" width="800" />

### PowerShell 7

PowerShell 7 uses modern .NET and supports Windows, Linux, and macOS. It can be installed alongside Windows PowerShell 5.1. A typical Windows MSI installation uses:

```text
C:\Program Files\PowerShell\7\pwsh.exe
```

| Feature | Windows PowerShell 5.1 | PowerShell 7 |
| --- | --- | --- |
| Executable | `powershell.exe` | `pwsh.exe` |
| Platform | Windows | Windows, Linux, macOS |
| Runtime | .NET Framework | Modern .NET |
| Editor | ISE or VS Code | VS Code with PowerShell extension |
| Compatibility | Legacy Windows modules | Modern modules and compatibility features |

Windows Terminal is a terminal application that can host either shell. It is not itself a scripting language.

### Identify your environment

```powershell
$PSVersionTable
$PSVersionTable.PSVersion
$PSVersionTable.PSEdition
$PSHOME
$Host.Name
```

`$PSVersionTable` provides runtime information. `$PSHOME` identifies the installation directory, and `$Host.Name` identifies the host application.

## 2. Cmdlets and Command Discovery

PowerShell cmdlets generally follow a `Verb-Noun` naming convention. The verb describes the operation and the noun identifies the resource.

```powershell
Get-Process
Get-Service
Get-ChildItem
Get-Date
```

### Discover commands and documentation

```powershell
Get-Command -Verb Get
Get-Command -Noun Process
Get-Command *EventLog*
Get-Help Get-Process
Get-Help Get-Process -Examples
Get-Help Get-Process -Full
Get-Help Get-Process -Online
Get-Alias
Get-Module -ListAvailable
```

`Get-Command` discovers available commands. `Get-Help` explains syntax, parameters, and examples. Local help may be incomplete until updated with `Update-Help`, which can require network access and appropriate permissions.

### Parameters

```powershell
Get-Process -Name explorer
Get-ChildItem -Path $HOME -Force
```

Named parameters make scripts easier to understand. Switch parameters such as `-Force` do not normally require an explicit argument. Their behavior depends on the cmdlet; `-Force` does not bypass access control.

### Comments

```powershell
# This is a single line comment.

<#
This is a multiline comment.
It can document a script or function.
#>
```

**Challenge 1:** Find commands associated with Windows services and display the examples for `Get-Service`.

## 3. Output and Variables

### Clear the console

```powershell
Clear-Host
```

This clears the visible console, not the command history or event logs.

### Write to the console

```powershell
Write-Host "Hello World"
Write-Host "Success" -ForegroundColor Green
Write-Output "Hello World"
Write-Warning "Check the configuration."
Write-Verbose "Diagnostic details" -Verbose
```

| Command | Purpose |
| --- | --- |
| `Write-Host` | Display messages to the host, useful for interactive feedback |
| `Write-Output` | Send objects to the success output stream |
| `Write-Warning` | Report warnings |
| `Write-Error` | Report an error |
| `Write-Verbose` | Provide optional diagnostic messages |
| `Out-Null` | Discard success output |

`Write-Host` should not be used in place of returning structured data from reusable functions.

### Declare and reference variables

```powershell
Clear-Host

Write-Host "Hello $env:USERNAME `n"

$username = $env:USERNAME
Write-Host "`$username = $username `n"

$myvar = "This Is Easy"
Write-Host "$username $myvar`n"

Write-Host "$($env:USERNAME)"
Write-Host "$(whoami)"
```

Variables begin with `$`. Assignment uses `=`. The backtick is PowerShell's escape character. `` `n `` inserts a newline, and `` `$ `` produces a literal dollar sign inside an expandable string. `$()` evaluates an expression before inserting its result into a string.

### Single quotes and double quotes

```powershell
$username = $env:USERNAME
Write-Host "Hello $username"
Write-Host 'Hello $username'
Write-Host "Current time: $(Get-Date)"
```

Double quoted strings expand variables and expressions. Single quoted strings normally preserve their literal content.

### Environment and automatic variables

```powershell
$env:USERNAME
$env:COMPUTERNAME
$env:USERPROFILE
$env:WINDIR
$env:TEMP
$env:PATH
$HOME
$PWD
$PID
$PSVersionTable
$true
$false
$null
```

`$env:` accesses process environment variables. `$PID` identifies the current PowerShell process. `$PWD` represents the current PowerShell location. `$null` represents the absence of a value.

### Resolve the desktop directory

```powershell
$desktop = [Environment]::GetFolderPath('Desktop')
Write-Host $desktop
```

Resolving the desktop through .NET is preferable to assuming that every desktop is located directly under `C:\Users\<username>\Desktop`, particularly where folder redirection or OneDrive is used.

**Challenge 2:** Print the current user's desktop path. Example: `C:\Users\Administrator\Desktop`.

## 4. Data Types and Collections

PowerShell supports dynamic typing and explicit type constraints.

```powershell
[string]$name = 'Administrator'
[int]$port = 443
[double]$size = 10.5
[bool]$enabled = $true
[datetime]$timestamp = Get-Date

$port.GetType().FullName
```

### Arrays

```powershell
$ports = @(22, 80, 443, 3389)
$ports[0]
$ports[-1]
$ports.Count
$ports += 8080
```

Array indexes begin at zero. An index of `-1` selects the final element.

### Hash tables

```powershell
$hostInfo = @{
    ComputerName = $env:COMPUTERNAME
    Username = $env:USERNAME
    OperatingSystem = 'Windows'
}

$hostInfo['Username']
$hostInfo.Keys
$hostInfo.Values
```

Hash tables store key and value pairs. They are also useful for splatting parameters into a cmdlet.

```powershell
$params = @{
    Name = 'explorer'
    ErrorAction = 'SilentlyContinue'
}
Get-Process @params
```

### Custom objects

```powershell
$record = [PSCustomObject]@{
    ComputerName = $env:COMPUTERNAME
    Username = $env:USERNAME
    CollectedUtc = [DateTime]::UtcNow.ToString('o')
}
$record
$record.Username
```

Custom objects provide structured records for CSV and JSON reports.

## 5. Operators

| Operator | Meaning |
| --- | --- |
| `=` | Assignment |
| `+=` | Add and assign |
| `-eq`, `-ne` | Equal, not equal |
| `-gt`, `-ge` | Greater than, greater than or equal |
| `-lt`, `-le` | Less than, less than or equal |
| `-and`, `-or`, `-not` | Logical operators |
| `-like` | Wildcard pattern comparison |
| `-match` | Regular expression comparison |
| `-contains` | Collection contains a value |
| `-in` | Value belongs to a collection |
| `+`, `-`, `*`, `/`, `%` | Arithmetic operators |
| `..` | Range operator |

```powershell
10 -gt 5
'Windows' -eq 'windows'
'Windows' -ceq 'windows'
'archive.zip' -like '*.zip'
'Event ID 4624' -match '\d{4}'
@(22, 80, 443) -contains 443
(10 -gt 5) -and (20 -lt 30)
```

String comparisons are generally case insensitive unless a case sensitive variant such as `-ceq` is selected. Wildcards and regular expressions use different pattern syntax.

## 6. File and Directory Management

Use a dedicated lab directory. The original exercises use `C:\Temp`; if access is restricted, use `Join-Path $env:TEMP 'PowerShell101'` instead. Do not overwrite or remove preexisting files that belong to another application or user.

### Test paths

```powershell
Test-Path -LiteralPath 'C:\Temp' -PathType Container
Test-Path -LiteralPath 'C:\Temp\example.txt' -PathType Leaf
```

`Container` tests for a directory, `Leaf` tests for a file in the filesystem provider, and `Any` tests either. `-LiteralPath` treats wildcard characters as literal characters.

### Create directories and files

```powershell
New-Item -Path 'C:\Temp' -ItemType Directory -Force
New-Item -Path 'C:\Temp' -ItemType Directory -Force | Out-Null
New-Item -Path 'C:\Temp\example.txt' -ItemType File
```

`-Force` permits an existing directory to be reused. With files, it can overwrite an existing file, so avoid using it unless that behavior is intentional.

### Build paths safely

```powershell
$directory = 'C:\Temp'
$filePath = Join-Path -Path $directory -ChildPath 'example.txt'
$filePath
```

### Navigate and inspect files

```powershell
Get-Location
Set-Location -Path 'C:\Temp'
Get-ChildItem -Path 'C:\Temp'
Get-ChildItem -Path 'C:\Temp' -File -Force
Get-ChildItem -Path 'C:\Temp' -Filter '*.txt' -File -Recurse
Get-Item -LiteralPath 'C:\Temp\example.txt'
```

### Copy, move, rename, and remove

Run these against the example file created above.

```powershell
Copy-Item -LiteralPath 'C:\Temp\example.txt' -Destination 'C:\Temp\copy.txt'
Move-Item -LiteralPath 'C:\Temp\copy.txt' -Destination 'C:\Temp\moved.txt'
Rename-Item -LiteralPath 'C:\Temp\moved.txt' -NewName 'renamed.txt'
Remove-Item -LiteralPath 'C:\Temp\renamed.txt' -WhatIf
```

`-WhatIf` previews the intended operation without performing it. Remove `-WhatIf` only when the target and operation have been verified. `Remove-Item` generally does not use the Recycle Bin. Recursive removal may delete an entire directory tree.

**Challenge 3:** Create `C:\Temp` if it does not exist. Create an empty file named after the current username, such as `C:\Temp\Administrator.txt`. Preserve any existing file.

## 7. Conditional Statements

Conditional statements evaluate expressions and determine which statements to execute.

### if, elseif, and else

```powershell
$statusCode = 200

if ($statusCode -eq 200) {
    Write-Host 'Request successful'
}
elseif ($statusCode -eq 404) {
    Write-Warning 'Resource not found'
}
else {
    Write-Warning "Unexpected status: $statusCode"
}
```

### Create and remove a temporary file

```powershell
Clear-Host
$directory = 'C:\Temp'
$filePath = Join-Path $directory ("PowerShell101_{0}.txt" -f [guid]::NewGuid())

if (Test-Path -LiteralPath $directory -PathType Container) {
    Write-Host "[Directory] $directory Exists"
}
else {
    New-Item -Path $directory -ItemType Directory -ErrorAction Stop | Out-Null
    Write-Host "[Directory] $directory Created"
}

New-Item -Path $filePath -ItemType File -ErrorAction Stop | Out-Null
Write-Host "[Created] $filePath"

if (Test-Path -LiteralPath $filePath -PathType Leaf) {
    Remove-Item -LiteralPath $filePath -ErrorAction Stop
    Write-Host "[Removed] $filePath"
}
```

This retains the logic of the original `bad.txt` exercise while using a unique temporary filename to avoid deleting an existing file.

### switch

```powershell
$severity = 'High'

switch ($severity) {
    'Critical' { Write-Host 'Immediate investigation' }
    'High'     { Write-Host 'Priority investigation' }
    'Medium'   { Write-Host 'Review required' }
    'Low'      { Write-Host 'Routine monitoring' }
    default    { Write-Warning 'Unknown severity' }
}
```

**Challenge 4:** Write a script that identifies whether a directory exists, a file exists at the same path, or the path does not exist.

## 8. Objects and Pipelines

The pipeline operator `|` passes output from one command into the next. PowerShell generally passes objects rather than formatted text between cmdlets.

```powershell
Get-Process | Get-Member
Get-Process | Select-Object -First 5
Get-Process | Select-Object Name, Id, CPU
Get-Process | Where-Object { $_.CPU -gt 10 }
Get-Process | Sort-Object CPU -Descending | Select-Object -First 5
```

| Cmdlet | Function |
| --- | --- |
| `Get-Member` | Discover properties and methods |
| `Select-Object` | Select properties or objects |
| `Where-Object` | Filter objects using a condition |
| `Sort-Object` | Sort objects by properties |
| `ForEach-Object` | Perform an operation on each pipeline object |
| `Group-Object` | Group objects by a property |
| `Measure-Object` | Count or calculate statistics |

`$_`, also accessible as `$PSItem`, represents the current pipeline object inside a script block.

```powershell
Get-Service | Group-Object Status
Get-ChildItem -Path $HOME -File | Measure-Object -Property Length -Sum
Get-Process | ForEach-Object { $_.Name }
```

### Properties and methods

```powershell
$process = Get-Process -Id $PID
$process.ProcessName
$process.Id
$process | Get-Member
```

A property describes an object. A method performs an operation. For instance, `'hello'.ToUpper()` returns `HELLO`.

### Formatting versus exporting

```powershell
Get-Process | Select-Object Name, Id, CPU | Format-Table -AutoSize
Get-Process | Select-Object Name, Id, CPU | Export-Csv -Path 'C:\Temp\processes.csv' -NoTypeInformation
```

Formatting commands should generally be placed at the end of a display pipeline. Do not pass formatted table records to `Export-Csv` when you intend to export the original properties. Exporting to an existing path can replace its contents; choose a new filename when preserving prior reports.

**Challenge 5:** Display the five processes with the highest working set memory usage, showing the process name, PID, and memory consumption in MiB.

## 9. Website Requests and APIs

### Invoke-WebRequest

`Invoke-WebRequest` sends HTTP or HTTPS requests and returns a response object containing information such as the HTTP status, headers, and body. The public ipify endpoint used in these examples returns the public IP address observed by the service, which may represent a NAT gateway, VPN, or proxy rather than the local interface address.

```powershell
Invoke-WebRequest -Uri 'https://api.ipify.org' -UseBasicParsing
```

`-UseBasicParsing` avoids legacy HTML parsing in Windows PowerShell 5.1. In PowerShell 7, basic parsing is already the default and this switch has no effect.

### Select properties and access content

```powershell
$request = Invoke-WebRequest -Uri 'https://api.ipify.org' -UseBasicParsing
$request | Get-Member
$request | Select-Object *
$request | Select-Object StatusCode, Content, Headers
$request.Content

(Invoke-WebRequest -Uri 'https://api.ipify.org' -UseBasicParsing).Content
```

### Interpret the response

```powershell
$request = Invoke-WebRequest -Uri 'https://api.ipify.org' -UseBasicParsing
$ip = $request.Content.Trim()

Clear-Host
Write-Host "StatusCode = $($request.StatusCode)"
Write-Host "IP = $ip"
```

| HTTP status | Meaning |
| --- | --- |
| 200 | OK |
| 301 / 302 | Redirect |
| 400 | Bad request |
| 401 | Authentication required or invalid |
| 403 | Forbidden |
| 404 | Not found |
| 429 | Too many requests |
| 500 | Internal server error |
| 503 | Service unavailable |

Web cmdlets generally follow redirects and throw errors for HTTP failure responses by default. Use `try` and `catch` for reliable failure handling. PowerShell 7 additionally provides `-SkipHttpErrorCheck` for examining failure responses directly.

**Challenge 6:** Print the public IP address only when the request returns HTTP status 200. Handle connection or HTTP errors.

### Download a file

```powershell
$desktop = [Environment]::GetFolderPath('Desktop')
$filePath = Join-Path $desktop 'ip.txt'

Invoke-WebRequest -Uri 'https://api.ipify.org' -UseBasicParsing -OutFile $filePath
```

`-OutFile` writes the response body to disk. These examples may overwrite an existing `ip.txt`; use a dedicated lab directory or a unique filename if you need to preserve existing data.

### Save content using Out-File

```powershell
$request = Invoke-WebRequest -Uri 'https://api.ipify.org' -UseBasicParsing
$request.Content | Out-File -FilePath $filePath -Encoding utf8
$request.Content > $filePath
```

`>` redirects success output to a file and normally replaces existing content. `>>` appends. Default encoding differs between Windows PowerShell 5.1 and PowerShell 7. Use an explicit encoding when exchanging text with other tools; `utf8` includes a BOM in Windows PowerShell 5.1 but generally does not in PowerShell 7.

### Invoke-RestMethod and JSON

```powershell
$response = Invoke-RestMethod -Uri 'https://api.ipify.org?format=json'
$response.ip
$response | ConvertTo-Json
```

`Invoke-RestMethod` is convenient for REST APIs because it can deserialize JSON into PowerShell objects automatically.

```powershell
$json = '{"hostname":"LAB-PC","status":"online"}'
$object = $json | ConvertFrom-Json
$object.hostname
$object | ConvertTo-Json
```

**Challenge 7:** Request the public IP address, validate it, and create a text file on the desktop named after the address. Example: `203.0.113.10.txt`. Replace colons if the returned address is IPv6 because Windows filenames cannot contain colons.

## 10. Process Management

### Identify running processes

```powershell
Get-Process
Get-Process -Name explorer
Get-Process -Id $PID
Get-Process | Select-Object Name, Id, CPU, WorkingSet64
```

CPU is cumulative processor time in seconds, not current CPU utilization percentage. `WorkingSet64` is the current working set in bytes.

### Start a process

```powershell
Start-Process -FilePath 'notepad.exe'
Start-Process -FilePath 'notepad.exe' -Wait
```

`-Wait` prevents the script from continuing until the process (and, where supported, its descendants) exits. `-PassThru` returns a process object.

```powershell
$process = Start-Process -FilePath 'notepad.exe' -PassThru
$process.Id
```

### Pass arguments and wait

```powershell
$desktop = [Environment]::GetFolderPath('Desktop')
$filePath = Join-Path $desktop 'ip.txt'

Invoke-WebRequest -Uri 'https://api.ipify.org' -UseBasicParsing -OutFile $filePath
Start-Process -FilePath 'notepad.exe' -ArgumentList ('"{0}"' -f $filePath) -Wait
```

Quoting the path is important when it contains spaces. Modern packaged Notepad may delegate file opening to another process or existing window, so waiting on the launcher does not always mean the document is closed. Verify closure or request user confirmation before deleting the file.

### Stop a process

```powershell
Get-Process -Name notepad -ErrorAction SilentlyContinue
# Preview stopping only the specific process you started:
Stop-Process -Id $process.Id -WhatIf
```

Do not stop unfamiliar or critical system processes. Stopping an application may cause unsaved data loss.

**Challenge 8:** Download a public IP address into a unique temporary file, open it in Notepad, and remove only that file after confirming the document is closed.

## 11. Reading and Writing Files

### Read a text file

```powershell
$filePath = 'C:\Temp\example.txt'
Set-Content -LiteralPath $filePath -Value @('First line', 'Second line')
Get-Content -LiteralPath $filePath
Get-Content -LiteralPath $filePath -TotalCount 1
Get-Content -LiteralPath $filePath -Tail 1
Get-Content -LiteralPath $filePath -Raw
```

By default, `Get-Content` returns text one line at a time. `-Raw` returns the entire file as a single string. `-Tail` reads the last specified number of lines, and `-Wait` can monitor appended lines until interrupted.

### Write and append text

```powershell
Set-Content -LiteralPath $filePath -Value 'PowerShell 101' -Encoding utf8
Add-Content -LiteralPath $filePath -Value 'Additional information' -Encoding utf8
Get-Content -LiteralPath $filePath
```

`Set-Content` replaces existing content. `Add-Content` appends. `Out-File` writes the formatted representation of objects as text.

### Search file content

```powershell
Select-String -LiteralPath $filePath -Pattern 'PowerShell'
Select-String -Path 'C:\Temp\*.txt' -Pattern 'error|warning'
```

`Select-String` returns matching text and contextual properties such as line numbers and file paths. Patterns use regular expressions unless `-SimpleMatch` is specified.

### CSV and JSON

```powershell
Get-Service | Select-Object Name, DisplayName, Status |
    Export-Csv -Path 'C:\Temp\services.csv' -NoTypeInformation

Import-Csv -Path 'C:\Temp\services.csv'

Get-Process | Select-Object Name, Id |
    ConvertTo-Json -Depth 3 |
    Set-Content -LiteralPath 'C:\Temp\processes.json' -Encoding utf8

Get-Content -LiteralPath 'C:\Temp\processes.json' -Raw | ConvertFrom-Json
```

**Challenge 9:** Download the public IP address to a lab file, store the file contents in a variable using `Get-Content`, and display the variable.

## 12. Loops

### foreach

Use `foreach` to iterate through a collection that is already available.

```powershell
foreach ($number in (1..10)) {
    Write-Host $number
}

$services = Get-Service
foreach ($service in $services) {
    if ($service.Status -eq 'Running') {
        Write-Host $service.Name
    }
}
```

A descriptive loop variable is preferable to using `$_` in a `foreach` statement because `$_` has a special role in pipelines and error handlers.

### ForEach-Object

```powershell
1..10 | ForEach-Object {
    Write-Host $_
}
```

`ForEach-Object` processes pipeline input as it arrives.

### for

```powershell
for ($i = 0; $i -lt 5; $i++) {
    Write-Host "Iteration $i"
}
```

### while

```powershell
$count = 1
while ($count -le 5) {
    Write-Host $count
    $count++
}
```

### do while and do until

```powershell
$count = 1
do {
    Write-Host $count
    $count++
} while ($count -le 5)

$count = 1
do {
    Write-Host $count
    $count++
} until ($count -gt 5)
```

Both `do` loops execute the body at least once. `while` repeats when its condition is true; `until` repeats until its condition becomes true.

### break and continue

```powershell
foreach ($number in 1..10) {
    if ($number -eq 3) { continue }
    if ($number -eq 8) { break }
    Write-Host $number
}
```

`continue` skips an iteration. `break` exits the loop.

**Challenge 10:** Iterate through a lab directory and display the name and size of every text file without modifying the files.

## 13. Functions and Parameters

Functions make code reusable and help separate data collection, processing, and presentation.

```powershell
function Get-Greeting {
    param([string]$Name = $env:USERNAME)
    "Hello, $Name"
}

Get-Greeting -Name 'Administrator'
```

### Advanced function with validation

```powershell
function Get-LabFileInfo {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory)]
        [ValidateNotNullOrEmpty()]
        [string]$Path
    )

    $file = Get-Item -LiteralPath $Path -ErrorAction Stop
    if ($file.PSIsContainer) {
        throw 'Provide a file, not a directory.'
    }

    [PSCustomObject]@{
        Name = $file.Name
        FullName = $file.FullName
        Bytes = $file.Length
        LastWriteUtc = $file.LastWriteTimeUtc.ToString('o')
    }
}

Get-LabFileInfo -Path 'C:\Temp\example.txt'
```

`[CmdletBinding()]` provides advanced function features, including common parameters. `[Parameter(Mandatory)]` requires a value. Returning objects rather than printed messages lets callers use pipelines and export results.

**Challenge 11:** Create a function that accepts a file path and returns the filename, size, and SHA256 hash as a custom object.

## 14. Error Handling

PowerShell distinguishes terminating errors from nonterminating errors. A `catch` block handles terminating errors. Use `-ErrorAction Stop` on commands where a nonterminating failure must enter the handler.

```powershell
try {
    $content = Get-Content -LiteralPath 'C:\Temp\example.txt' -ErrorAction Stop
    $content
}
catch {
    Write-Warning "Unable to read file: $($_.Exception.Message)"
}
finally {
    Write-Host 'Read attempt completed.'
}
```

### Log errors

```powershell
$logPath = Join-Path $env:TEMP 'PowerShell101.log'
try {
    Get-Item -LiteralPath 'C:\Temp\example.txt' -ErrorAction Stop
}
catch {
    $entry = '{0} ERROR {1}' -f [DateTime]::UtcNow.ToString('o'), $_.Exception.Message
    Add-Content -LiteralPath $logPath -Value $entry
    Write-Warning $entry
}
```

### Common error actions

| Value | Behavior |
| --- | --- |
| `Continue` | Display nonterminating errors and continue |
| `Stop` | Escalate nonterminating errors to terminating errors |
| `SilentlyContinue` | Suppress display of nonterminating errors |
| `Inquire` | Prompt about handling a nonterminating error |

`$Error` holds recent error records. `$?` indicates success of the last operation; `$LASTEXITCODE` contains the exit code of the last native program or relevant script invocation.

**Challenge 12:** Attempt to read a nonexistent lab file and log the failure with a UTC timestamp.

## 15. Scripts and Execution Policies

PowerShell scripts use the `.ps1` extension. Save the following content as `Hello.ps1` in a lab directory:

```powershell
param([string]$Name = $env:USERNAME)
Write-Output "Hello, $Name"
```

Run the script from the directory containing it:

```powershell
.\Hello.ps1 -Name 'Administrator'
```

Or specify its path using the call operator:

```powershell
& 'C:\Temp\Hello.ps1' -Name 'Administrator'
```

### Inspect execution policy

```powershell
Get-ExecutionPolicy
Get-ExecutionPolicy -List
```

Execution policy governs conditions under which scripts can run on Windows. It is not a security boundary and does not replace application control or least privilege. Do not change organization managed policies to run an unreviewed script. Inspect the source and follow the approved signing and execution requirements.

### Script diagnostics

```powershell
Get-AuthenticodeSignature -FilePath 'C:\Temp\Hello.ps1'
Get-FileHash -LiteralPath 'C:\Temp\Hello.ps1' -Algorithm SHA256
```

VS Code with the PowerShell extension supports syntax highlighting, breakpoints, debugging, and script analysis. Review scripts before running them with elevated privileges.

## 16. Windows System Administration

The following commands collect information without intentionally modifying system configuration. Availability and visibility depend on Windows edition, architecture, module support, and privileges.

### System information

```powershell
Get-ComputerInfo | Select-Object CsName, WindowsProductName, WindowsVersion, OsArchitecture
Get-CimInstance -ClassName Win32_OperatingSystem |
    Select-Object Caption, Version, BuildNumber, LastBootUpTime
Get-CimInstance -ClassName Win32_ComputerSystem |
    Select-Object Name, Domain, Manufacturer, Model, TotalPhysicalMemory
```

Prefer `Get-CimInstance` for modern scripts over legacy `Get-WmiObject`, which is not included in PowerShell 7.

### User identity and local accounts

```powershell
whoami
whoami /user
whoami /groups
Get-LocalUser | Select-Object Name, Enabled, SID, LastLogon
Get-LocalGroup
Get-LocalGroupMember -SID 'S-1-5-32-544'
```

The built in Administrators group has the well known SID `S-1-5-32-544`. A local built in Administrator account uses the machine account SID followed by RID 500. The full account SID therefore differs between distinct machine SID namespaces. LocalAccounts cmdlets may be unavailable in 32 bit PowerShell on 64 bit Windows or in some system configurations.

### Services

```powershell
Get-Service | Select-Object Name, DisplayName, Status
Get-Service | Where-Object { $_.Status -eq 'Running' }
Get-CimInstance -ClassName Win32_Service |
    Select-Object Name, State, StartMode, StartName, PathName
```

### Scheduled tasks

```powershell
Get-ScheduledTask | Select-Object TaskName, TaskPath, State
```

### Storage and registry

```powershell
Get-PSDrive -PSProvider FileSystem
Get-Volume
Get-ItemProperty -LiteralPath 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion' |
    Select-Object ProductName, CurrentBuild, DisplayVersion
```

PowerShell exposes registry locations through the `HKLM:` and `HKCU:` providers. Registry queries can reveal configuration information; avoid making changes during evidence collection.

## 17. Networking

### Interface configuration

```powershell
Get-NetIPConfiguration
Get-NetIPAddress -AddressFamily IPv4
Get-NetAdapter | Select-Object Name, Status, MacAddress, LinkSpeed
```

### DNS and connectivity

```powershell
Resolve-DnsName -Name 'example.com'
Test-Connection -ComputerName 'example.com' -Count 2
Test-NetConnection -ComputerName 'example.com' -Port 443
```

`Test-Connection` uses ICMP echo in these examples; a failed ping does not prove a host is offline. `Test-NetConnection` can test TCP connectivity to a particular port.

### Local connections and listening sockets

```powershell
Get-NetTCPConnection -State Established |
    Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort, OwningProcess

Get-NetTCPConnection -State Listen |
    Select-Object LocalAddress, LocalPort, OwningProcess

Get-NetUDPEndpoint | Select-Object LocalAddress, LocalPort, OwningProcess
```

Correlate `OwningProcess` with `Get-Process -Id <PID>` to investigate the process associated with a connection. Socket data represents a point in time and can change before correlation is complete.

**Challenge 13:** Display local listening TCP ports and their associated process IDs. Identify the process for one selected PID.

## 18. Cybersecurity and Digital Forensics

PowerShell can support authorized endpoint triage, security audits, and collection of artifacts. Live collection is not equivalent to a forensic image, and running commands can alter the state of a system. Record collection time, scope, tools, privileges, errors, and evidence handling procedures. Never modify original evidence unnecessarily.

### File integrity and metadata

```powershell
$filePath = 'C:\Temp\example.txt'
Get-FileHash -LiteralPath $filePath -Algorithm SHA256
Get-FileHash -LiteralPath $filePath -Algorithm MD5

Get-Item -LiteralPath $filePath |
    Select-Object Name, FullName, Length, CreationTimeUtc, LastWriteTimeUtc, LastAccessTimeUtc
```

SHA256 is preferable for modern integrity verification. MD5 is useful for comparison with legacy forensic datasets but is not collision resistant. A matching hash supports byte level consistency; it does not establish that a file is benign or prove its origin. Filesystem timestamps can be affected by system behavior or manipulation.

### Authenticode signatures

```powershell
Get-AuthenticodeSignature -FilePath "$env:WINDIR\System32\notepad.exe" |
    Select-Object Status, StatusMessage, SignerCertificate
```

A valid signature does not guarantee that a file is safe. Interpret signature status alongside other evidence.

### Windows event logs

```powershell
Get-WinEvent -ListLog * -ErrorAction SilentlyContinue
Get-WinEvent -LogName System -MaxEvents 10

Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4624, 4625
    StartTime = (Get-Date).AddDays(-1)
} -MaxEvents 100 |
    Select-Object TimeCreated, Id, ProviderName, Message
```

Reading the Security log commonly requires elevated privileges or specifically delegated access. Event generation depends on audit policy, configuration, and retention. A missing event is not proof that an activity did not occur.

| Event ID | Meaning | Typical log/provider |
| --- | --- | --- |
| 4624 | Successful logon | Security |
| 4625 | Failed logon | Security |
| 4688 | New process created | Security, process creation auditing |
| 4720 | User account created | Security |
| 1102 | Security audit log cleared | Security |
| 4104 | PowerShell script block logging | PowerShell Operational, when enabled or generated |
| 7045 | Service installed | System, Service Control Manager |

### Query PowerShell script block events

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-PowerShell/Operational'
    Id = 4104
} -MaxEvents 20 |
    Select-Object TimeCreated, Id, Message
```

This is the Windows PowerShell operational channel. PowerShell 7 on Windows can use `PowerShellCore/Operational` when its event provider is registered. The amount of data available depends on logging configuration and retention.

### Inspect Defender status

```powershell
Get-MpComputerStatus |
    Select-Object AntivirusEnabled, RealTimeProtectionEnabled, AntivirusSignatureLastUpdated
```

This requires the Microsoft Defender Antivirus PowerShell module and a compatible Windows environment. Status fields may not be available on every endpoint.

### Export an event timeline in UTC

```powershell
Get-WinEvent -LogName System -MaxEvents 100 |
    Select-Object @{Name='TimeUtc'; Expression={$_.TimeCreated.ToUniversalTime().ToString('o')}},
        Id, ProviderName, RecordId, Message |
    Export-Csv -Path 'C:\Temp\system-events.csv' -NoTypeInformation -Encoding utf8
```

An exported CSV is a derived analysis artifact. For evidence preservation, retain original event logs and relevant metadata according to the acquisition procedure. Avoid publishing collected account names, IP addresses, or sensitive event messages to public repositories.

**Challenge 14:** Collect up to 50 recent System events, convert their timestamps to UTC, export them to CSV, and calculate the SHA256 hash of the exported file.

## 19. Capstone Project

### Windows Endpoint Triage Report

The objective is to collect a basic inventory of an authorized Windows lab endpoint, preserve collection errors, export structured results, and generate a SHA256 manifest. This project combines variables, functions, loops, objects, conditional statements, file management, and error handling.

The script intentionally does not alter security settings, stop services, clear logs, or collect credentials. It writes new files to a uniquely named local directory. The report may still contain sensitive account and network information and should be treated accordingly.

Save as `Collect-Triage.ps1` and run using an approved PowerShell configuration.

```powershell
[CmdletBinding()]
param(
    [string]$OutputRoot = (Join-Path $env:TEMP 'PowerShell101')
)

$collectionId = '{0}_{1}' -f [DateTime]::UtcNow.ToString('yyyyMMdd_HHmmss'), [guid]::NewGuid().ToString('N')
$reportPath = Join-Path $OutputRoot $collectionId
New-Item -Path $reportPath -ItemType Directory -Force -ErrorAction Stop | Out-Null
$errorLog = Join-Path $reportPath 'collection-errors.log'

function Save-TriageData {
    param(
        [Parameter(Mandatory)]
        [string]$Name,
        [Parameter(Mandatory)]
        [scriptblock]$Collector
    )

    try {
        $data = @(& $Collector)
        $destination = Join-Path $reportPath "$Name.csv"

        if ($data.Count -gt 0) {
            $data | Export-Csv -LiteralPath $destination -NoTypeInformation -Encoding utf8 -ErrorAction Stop
            Write-Host "[Collected] $Name ($($data.Count) records)"
        }
        else {
            Write-Host "[No records] $Name"
        }
    }
    catch {
        $message = '{0} {1}: {2}' -f [DateTime]::UtcNow.ToString('o'), $Name, $_.Exception.Message
        Add-Content -LiteralPath $errorLog -Value $message -Encoding utf8 -ErrorAction Stop
        Write-Warning $message
    }
}

Save-TriageData -Name 'system' -Collector {
    Get-CimInstance -ClassName Win32_OperatingSystem -ErrorAction Stop |
        Select-Object CSName, Caption, Version, BuildNumber, LastBootUpTime
}

Save-TriageData -Name 'processes' -Collector {
    Get-Process -ErrorAction Stop |
        Select-Object Name, Id, CPU, WorkingSet64
}

Save-TriageData -Name 'services' -Collector {
    Get-CimInstance -ClassName Win32_Service -ErrorAction Stop |
        Select-Object Name, State, StartMode, StartName, PathName
}

Save-TriageData -Name 'local-users' -Collector {
    Get-LocalUser -ErrorAction Stop |
        Select-Object Name, Enabled, SID, LastLogon
}

Save-TriageData -Name 'tcp-connections' -Collector {
    Get-NetTCPConnection -ErrorAction Stop |
        Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort, State, OwningProcess
}

Save-TriageData -Name 'system-events' -Collector {
    Get-WinEvent -LogName System -MaxEvents 100 -ErrorAction Stop |
        Select-Object @{Name='TimeUtc'; Expression={$_.TimeCreated.ToUniversalTime().ToString('o')}},
            Id, ProviderName, RecordId, Message
}

[PSCustomObject]@{
    ComputerName = $env:COMPUTERNAME
    CollectedBy = [System.Security.Principal.WindowsIdentity]::GetCurrent().Name
    PowerShellVersion = $PSVersionTable.PSVersion.ToString()
    CompletedUtc = [DateTime]::UtcNow.ToString('o')
    CollectionId = $collectionId
} | ConvertTo-Json | Set-Content -LiteralPath (Join-Path $reportPath 'metadata.json') -Encoding utf8 -ErrorAction Stop

# Snapshot the file list before creating the manifest so the manifest does not hash itself.
$files = @(Get-ChildItem -LiteralPath $reportPath -File -ErrorAction Stop)
$manifest = foreach ($file in $files) {
    $hash = Get-FileHash -LiteralPath $file.FullName -Algorithm SHA256 -ErrorAction Stop
    [PSCustomObject]@{
        FileName = $file.Name
        Bytes = $file.Length
        Algorithm = $hash.Algorithm
        Hash = $hash.Hash
    }
}

$manifest | Export-Csv -LiteralPath (Join-Path $reportPath 'sha256-manifest.csv') -NoTypeInformation -Encoding utf8 -ErrorAction Stop
Write-Host "Reports saved to: $reportPath"
```

### Expected report contents

| File | Description |
| --- | --- |
| `system.csv` | Operating system information |
| `processes.csv` | Running process inventory |
| `services.csv` | Windows service inventory |
| `local-users.csv` | Local user account inventory, when available |
| `tcp-connections.csv` | TCP socket information, when available |
| `system-events.csv` | Recent System event records |
| `metadata.json` | Collection context |
| `collection-errors.log` | Collection failures, if any |
| `sha256-manifest.csv` | Integrity hashes of collected files |

Files for failed or empty collectors may be absent. Successful output does not establish complete system visibility. For formal evidence acquisition, retain original evidence, record chain of custody, and preserve the manifest separately in a trusted evidence repository.

### Verify the exported files

Set `$reportPath` to the report directory printed by the script if running this verification in a separate session.

```powershell
$manifest = Import-Csv -LiteralPath (Join-Path $reportPath 'sha256-manifest.csv')
foreach ($entry in $manifest) {
    $path = Join-Path $reportPath $entry.FileName
    try {
        $actual = Get-FileHash -LiteralPath $path -Algorithm SHA256 -ErrorAction Stop
        [PSCustomObject]@{
            FileName = $entry.FileName
            Match = ($actual.Hash -eq $entry.Hash)
        }
    }
    catch {
        Write-Warning "Cannot verify $($entry.FileName): $($_.Exception.Message)"
    }
}
```

A manifest can itself be modified. Verification only establishes consistency with the reference hashes supplied to the verification process.

## 20. Challenge Solutions

<details>
<summary>Challenge 1: Discover service commands</summary>

```powershell
Get-Command -Noun Service
Get-Help Get-Service -Examples
```

</details>

<details>
<summary>Challenge 2: Print the desktop path</summary>

```powershell
$desktop = [Environment]::GetFolderPath('Desktop')
Write-Host $desktop
```

</details>

<details>
<summary>Challenge 3: Create a directory and username file</summary>

```powershell
$directory = 'C:\Temp'
New-Item -Path $directory -ItemType Directory -Force -ErrorAction Stop | Out-Null
$filePath = Join-Path $directory "$env:USERNAME.txt"

if (Test-Path -LiteralPath $filePath) {
    Write-Warning "Path already exists: $filePath"
}
else {
    New-Item -Path $filePath -ItemType File -ErrorAction Stop | Out-Null
    Write-Host "Created: $filePath"
}
```

</details>

<details>
<summary>Challenge 4: Identify a path type</summary>

```powershell
$path = 'C:\Temp'
if (Test-Path -LiteralPath $path -PathType Container) {
    Write-Host 'Directory exists.'
}
elseif (Test-Path -LiteralPath $path -PathType Leaf) {
    Write-Host 'A file exists at this path.'
}
else {
    Write-Host 'Path not found.'
}
```

</details>

<details>
<summary>Challenge 5: Identify the five processes using the most working set memory</summary>

```powershell
Get-Process |
    Sort-Object WorkingSet64 -Descending |
    Select-Object -First 5 -Property Name, Id,
        @{Name='MemoryMiB'; Expression={[math]::Round($_.WorkingSet64 / 1MB, 2)}}
```

</details>

<details>
<summary>Challenge 6: Check HTTP status 200</summary>

```powershell
try {
    $request = Invoke-WebRequest -Uri 'https://api.ipify.org' -UseBasicParsing -TimeoutSec 20 -ErrorAction Stop
    if ($request.StatusCode -eq 200) {
        Write-Host $request.Content.Trim()
    }
}
catch {
    Write-Warning "Request failed: $($_.Exception.Message)"
}
```

</details>

<details>
<summary>Challenge 7: Create a file named after the public IP address</summary>

```powershell
try {
    $request = Invoke-WebRequest -Uri 'https://api.ipify.org' -UseBasicParsing -TimeoutSec 20 -ErrorAction Stop
    $ip = [System.Net.IPAddress]::Parse($request.Content.Trim()).ToString()
    $safeName = $ip.Replace(':', '_')
    $desktop = [Environment]::GetFolderPath('Desktop')
    $filePath = Join-Path $desktop "$safeName.txt"

    if (Test-Path -LiteralPath $filePath) {
        throw "File already exists: $filePath"
    }
    $ip | Out-File -LiteralPath $filePath -Encoding utf8 -NoClobber -ErrorAction Stop
    Write-Host "Created: $filePath"
}
catch {
    Write-Warning $_.Exception.Message
}
```

</details>

<details>
<summary>Challenge 8: Download, open, and remove a temporary file</summary>

```powershell
$filePath = Join-Path $env:TEMP ('PowerShell101_{0}.txt' -f [guid]::NewGuid())
try {
    Invoke-WebRequest -Uri 'https://api.ipify.org' -UseBasicParsing -OutFile $filePath -TimeoutSec 20 -ErrorAction Stop
    Start-Process -FilePath 'notepad.exe' -ArgumentList ('"{0}"' -f $filePath) -Wait -ErrorAction Stop
    $confirmation = Read-Host 'After closing the document, type YES to remove the temporary file'
    if ($confirmation -ceq 'YES') {
        Remove-Item -LiteralPath $filePath -ErrorAction Stop
        Write-Host 'Temporary file removed.'
    }
    else {
        Write-Host "File retained: $filePath"
    }
}
catch {
    Write-Warning $_.Exception.Message
    if (Test-Path -LiteralPath $filePath) {
        Write-Host "File retained for review: $filePath"
    }
}
```

</details>

<details>
<summary>Challenge 9: Read a file into a variable</summary>

```powershell
$filePath = Join-Path $env:TEMP ('PowerShell101_{0}.txt' -f [guid]::NewGuid())
Invoke-WebRequest -Uri 'https://api.ipify.org' -UseBasicParsing -OutFile $filePath -ErrorAction Stop
$ip = (Get-Content -LiteralPath $filePath -Raw -ErrorAction Stop).Trim()
Write-Host "Public IP: $ip"
```

</details>

<details>
<summary>Challenge 10: Iterate through text files</summary>

```powershell
foreach ($file in (Get-ChildItem -Path 'C:\Temp' -Filter '*.txt' -File)) {
    [PSCustomObject]@{
        FileName = $file.Name
        Bytes = $file.Length
    }
}
```

</details>

<details>
<summary>Challenge 11: Create a file hashing function</summary>

```powershell
function Get-LabFileHash {
    param([Parameter(Mandatory)][string]$Path)
    $file = Get-Item -LiteralPath $Path -ErrorAction Stop
    if ($file.PSIsContainer) { throw 'Expected a file.' }
    $hash = Get-FileHash -LiteralPath $file.FullName -Algorithm SHA256 -ErrorAction Stop
    [PSCustomObject]@{
        Name = $file.Name
        Bytes = $file.Length
        SHA256 = $hash.Hash
    }
}
Get-LabFileHash -Path 'C:\Temp\example.txt'
```

</details>

<details>
<summary>Challenge 12: Log a read failure in UTC</summary>

```powershell
$missing = Join-Path $env:TEMP ('missing_{0}.txt' -f [guid]::NewGuid())
$logPath = Join-Path $env:TEMP 'PowerShell101.log'
try {
    Get-Content -LiteralPath $missing -ErrorAction Stop
}
catch {
    $entry = '{0} {1}' -f [DateTime]::UtcNow.ToString('o'), $_.Exception.Message
    Add-Content -LiteralPath $logPath -Value $entry -Encoding utf8
    Write-Warning $entry
}
```

</details>

<details>
<summary>Challenge 13: Identify a process associated with a listening port</summary>

```powershell
$listeners = @(Get-NetTCPConnection -State Listen -ErrorAction Stop)
$listeners | Select-Object LocalAddress, LocalPort, OwningProcess

if ($listeners.Count -gt 0) {
    $selectedPid = $listeners[0].OwningProcess
    Get-Process -Id $selectedPid -ErrorAction SilentlyContinue
}
```

</details>

<details>
<summary>Challenge 14: Export and hash an event timeline</summary>

```powershell
$filePath = Join-Path $env:TEMP ('system-events_{0}.csv' -f [guid]::NewGuid())
Get-WinEvent -LogName System -MaxEvents 50 -ErrorAction Stop |
    Select-Object @{Name='TimeUtc'; Expression={$_.TimeCreated.ToUniversalTime().ToString('o')}},
        Id, ProviderName, RecordId, Message |
    Export-Csv -LiteralPath $filePath -NoTypeInformation -Encoding utf8 -ErrorAction Stop
Get-FileHash -LiteralPath $filePath -Algorithm SHA256
```

</details>

## 21. Command Reference

| Command | Purpose |
| --- | --- |
| `Get-Command` | Discover commands |
| `Get-Help` | Retrieve command documentation |
| `Get-Member` | Inspect object properties and methods |
| `Clear-Host` | Clear the console display |
| `Write-Host` | Display a host message |
| `Write-Output` | Return pipeline output |
| `Test-Path` | Test whether a path exists |
| `Join-Path` | Combine path components |
| `New-Item` | Create a directory or file |
| `Get-Item` | Retrieve an item |
| `Get-ChildItem` | Enumerate items |
| `Copy-Item` | Copy an item |
| `Move-Item` | Move an item |
| `Rename-Item` | Rename an item |
| `Remove-Item` | Remove an item |
| `Get-Content` | Read file contents |
| `Set-Content` | Replace file contents |
| `Add-Content` | Append to a file |
| `Select-String` | Search text |
| `Out-File` | Write formatted output to a file |
| `Select-Object` | Select objects or properties |
| `Where-Object` | Filter objects |
| `ForEach-Object` | Process pipeline objects |
| `Sort-Object` | Sort objects |
| `Invoke-WebRequest` | Send an HTTP request |
| `Invoke-RestMethod` | Interact with REST APIs |
| `Get-Process` | Enumerate running processes |
| `Start-Process` | Start a process |
| `Stop-Process` | Stop a process |
| `Get-Service` | Enumerate services |
| `Get-CimInstance` | Retrieve CIM management data |
| `Get-LocalUser` | Enumerate local accounts |
| `Get-WinEvent` | Query Windows event logs |
| `Get-FileHash` | Calculate file hashes |
| `Get-AuthenticodeSignature` | Inspect a digital signature |
| `Get-NetTCPConnection` | Enumerate TCP connections |
| `Test-NetConnection` | Test network connectivity |
| `Resolve-DnsName` | Perform DNS queries |
| `Export-Csv` | Export objects as CSV |
| `Import-Csv` | Import CSV records |
| `ConvertTo-Json` | Serialize objects to JSON |
| `ConvertFrom-Json` | Deserialize JSON |

## 22. References

- [Microsoft Learn: PowerShell 101](https://learn.microsoft.com/en-us/powershell/scripting/learn/ps101/01-getting-started)
- [Microsoft Learn: Windows PowerShell and PowerShell 7 differences](https://learn.microsoft.com/en-us/powershell/scripting/whats-new/differences-from-windows-powershell)
- [Microsoft Learn: Invoke-WebRequest](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/invoke-webrequest)
- [Microsoft Learn: Invoke-RestMethod](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/invoke-restmethod)
- [Microsoft Learn: Start-Process](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/start-process)
- [Microsoft Learn: Try, Catch, Finally](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_try_catch_finally)
- [Microsoft Learn: PowerShell documentation](https://learn.microsoft.com/en-us/powershell/)
- [PowerShell GitHub repository](https://github.com/PowerShell/PowerShell)
- [ipify public IP API](https://www.ipify.org/)

> The two interface screenshots are retained from the original supplied material and are hosted by third parties. Their availability and republication permissions have not been verified. Replace them with your own screenshots if necessary before public publication. Examples are written for learning and require validation in your particular Windows environment.
