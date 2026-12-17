# clean_beelink_mini
Powershell commands to remove bloatware, etc from win 11, beelink mini pc.
<#
  Beelink-Cleanup.ps1  -  Windows 11 debloat + de-cloud + audit script for a Beelink Mini S

  HOW TO RUN
    1. Save this file somewhere like C:\Users\<you>\Downloads
    2. Right-click the Start button > Terminal (Admin)
    3. Run:
         Set-ExecutionPolicy -Scope Process Bypass -Force
         & "$HOME\Downloads\Beelink-Cleanup.ps1"
       Add -SkipScan to skip the Defender full scan at the end.

  WHAT IT DOES
    - Creates a restore point first
    - Removes common preinstalled/promotional apps
    - Turns off ads, suggestions, tailored experiences, Bing/cloud search
    - Applies Pro-edition policies to block consumer features, Copilot, Recall
    - Uninstalls OneDrive and blocks it from syncing
    - Removes known auto-start entries
    - Audits non-Microsoft programs, scheduled tasks, services, Defender exclusions,
      proxy and hosts file, and LISTS them for you to review (changes nothing)
    - Updates Defender and starts a full scan, then opens Windows Update

  WHAT IT LEAVES ALONE
    Microsoft Store, Photos, Calculator, Notepad, Paint, Snipping Tool,
    Terminal, Sticky Notes, Edge, and all hardware drivers.

  Every change is logged to Desktop\Beelink-Cleanup-Log.txt
#>

param([switch]$SkipScan)

# ---------- Admin check ----------
$isAdmin = ([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()
           ).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)
if (-not $isAdmin) {
    Write-Host "Please run this in an elevated (Administrator) terminal." -ForegroundColor Red
    exit 1
}

$edition = (Get-CimInstance Win32_OperatingSystem).Caption
Write-Host "Detected: $edition"
if ($edition -notmatch 'Pro|Enterprise|Education|Workstation') {
    Write-Warning "Windows Home detected. Per-user tweaks will work, but some machine-wide policies (consumer features, Copilot, telemetry level) may be ignored by Home."
}

$log = Join-Path ([Environment]::GetFolderPath('Desktop')) 'Beelink-Cleanup-Log.txt'
Start-Transcript -Path $log -Force | Out-Null

function Set-Reg {
    param([string]$Path, [string]$Name, $Value, [string]$Type = 'DWord')
    try {
        if (-not (Test-Path $Path)) { New-Item -Path $Path -Force | Out-Null }
        New-ItemProperty -Path $Path -Name $Name -Value $Value -PropertyType $Type -Force | Out-Null
        Write-Host "  set $Name = $Value" -ForegroundColor DarkGray
    } catch {
        Write-Warning "Could not set $Path\$Name : $($_.Exception.Message)"
    }
}

# ---------- 1. Restore point ----------
Write-Host "`n[1/8] Creating restore point..." -ForegroundColor Cyan
try {
    Enable-ComputerRestore -Drive "$env:SystemDrive\" -ErrorAction SilentlyContinue
    Checkpoint-Computer -Description "Before Beelink-Cleanup" -RestorePointType MODIFY_SETTINGS -ErrorAction Stop
} catch {
    Write-Warning "Restore point skipped: $($_.Exception.Message)"
}

# ---------- 2. Remove bloatware apps ----------
Write-Host "`n[2/8] Removing preinstalled apps..." -ForegroundColor Cyan
$bloat = @(
    'Microsoft.Clipchamp',
    'Microsoft.BingNews',
    'Microsoft.BingWeather',
    'Microsoft.BingSearch',
    'Microsoft.MicrosoftSolitaireCollection',
    'Microsoft.GamingApp',
    'Microsoft.XboxApp',
    'Microsoft.Xbox.TCUI',
    'Microsoft.XboxGameOverlay',
    'Microsoft.XboxGamingOverlay',
    'Microsoft.XboxIdentityProvider',
    'Microsoft.XboxSpeechToTextOverlay',
    'Microsoft.GetHelp',
    'Microsoft.Getstarted',
    'Microsoft.MicrosoftOfficeHub',
    'Microsoft.People',
    'Microsoft.WindowsFeedbackHub',
    'Microsoft.YourPhone',
    'MicrosoftWindows.CrossDevice',
    'Microsoft.ZuneMusic',
    'Microsoft.ZuneVideo',
    'Microsoft.MicrosoftTeams',
    'MSTeams',
    'Microsoft.Todos',
    'Microsoft.PowerAutomateDesktop',
    'Microsoft.549981C3F5F10',            # Cortana
    'Microsoft.OutlookForWindows',        # new Outlook (cloud-tied)
    'Microsoft.Copilot',
    'Microsoft.Windows.Ai.Copilot.Provider',
    'Microsoft.MixedReality.Portal',
    '*LinkedIn*',
    '*Spotify*',
    '*Disney*',
    '*TikTok*',
    '*Facebook*',
    '*Instagram*',
    '*Amazon*',
    '*Netflix*',
    '*Booking*',
    '*McAfee*',
    '*Norton*'
)

foreach ($name in $bloat) {
    $pk = Get-AppxPackage -AllUsers -Name $name -ErrorAction SilentlyContinue
    if ($pk) {
        Write-Host "  removing $name"
        $pk | Remove-AppxPackage -AllUsers -ErrorAction SilentlyContinue
    }
    # Also remove the provisioned copy so it doesn't return for new accounts
    Get-AppxProvisionedPackage -Online -ErrorAction SilentlyContinue |
        Where-Object { $_.DisplayName -like $name } |
        ForEach-Object {
            Remove-AppxProvisionedPackage -Online -PackageName $_.PackageName -ErrorAction SilentlyContinue | Out-Null
        }
}

# ---------- 3. Ads, suggestions, tailored experiences ----------
Write-Host "`n[3/8] Turning off ads and suggestions..." -ForegroundColor Cyan
$cdm = 'HKCU:\Software\Microsoft\Windows\CurrentVersion\ContentDeliveryManager'
foreach ($n in 'ContentDeliveryAllowed','OemPreInstalledAppsEnabled','PreInstalledAppsEnabled',
               'PreInstalledAppsEverEnabled','SilentInstalledAppsEnabled','SystemPaneSuggestionsEnabled',
               'SoftLandingEnabled','RotatingLockScreenEnabled','RotatingLockScreenOverlayEnabled',
               'SubscribedContent-310093Enabled','SubscribedContent-314559Enabled',
               'SubscribedContent-338387Enabled','SubscribedContent-338388Enabled',
               'SubscribedContent-338389Enabled','SubscribedContent-338393Enabled',
               'SubscribedContent-353694Enabled','SubscribedContent-353696Enabled',
               'SubscribedContent-353698Enabled','SubscribedContent-88000326Enabled') {
    Set-Reg $cdm $n 0
}
Set-Reg 'HKCU:\Software\Microsoft\Windows\CurrentVersion\AdvertisingInfo' 'Enabled' 0
Set-Reg 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Privacy' 'TailoredExperiencesWithDiagnosticDataEnabled' 0
Set-Reg 'HKCU:\Control Panel\International\User Profile' 'HttpAcceptLanguageOptOut' 1
Set-Reg 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced' 'Start_IrisRecommendations' 0
Set-Reg 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced' 'Start_AccountNotifications' 0
Set-Reg 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced' 'ShowSyncProviderNotifications' 0
Set-Reg 'HKCU:\Software\Microsoft\Windows\CurrentVersion\UserProfileEngagement' 'ScoobeSystemSettingEnabled' 0
Set-Reg 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Notifications\Settings' 'NOC_GLOBAL_SETTING_ALLOW_TOASTS_ABOVE_LOCK' 0
Set-Reg 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Privacy' 'TailoredExperiencesWithDiagnosticDataEnabled' 0
Set-Reg 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced' 'TaskbarDa' 0   # Widgets button

# ---------- 4. Cloud search ----------
Write-Host "`n[4/8] Turning off Bing / cloud search..." -ForegroundColor Cyan
Set-Reg 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Search' 'BingSearchEnabled' 0
Set-Reg 'HKCU:\Software\Microsoft\Windows\CurrentVersion\SearchSettings' 'IsAADCloudSearchEnabled' 0
Set-Reg 'HKCU:\Software\Microsoft\Windows\CurrentVersion\SearchSettings' 'IsMSACloudSearchEnabled' 0
Set-Reg 'HKCU:\Software\Microsoft\Windows\CurrentVersion\SearchSettings' 'IsDeviceSearchHistoryEnabled' 0
Set-Reg 'HKCU:\Software\Policies\Microsoft\Windows\Explorer' 'DisableSearchBoxSuggestions' 1
Set-Reg 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\Windows Search' 'AllowCloudSearch' 0
Set-Reg 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\Windows Search' 'ConnectedSearchUseWeb' 0
Set-Reg 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\Windows Search' 'DisableWebSearch' 1

# ---------- 5. Pro-edition policies: consumer features, telemetry, Copilot, Recall ----------
Write-Host "`n[5/8] Applying policies (consumer features, telemetry, Copilot, Recall)..." -ForegroundColor Cyan
$pol = 'HKLM:\SOFTWARE\Policies\Microsoft\Windows'

# Stop Windows from silently installing promoted apps
Set-Reg "$pol\CloudContent" 'DisableWindowsConsumerFeatures' 1
Set-Reg "$pol\CloudContent" 'DisableSoftLanding' 1
Set-Reg "$pol\CloudContent" 'DisableCloudOptimizedContent' 1
Set-Reg "$pol\CloudContent" 'DisableWindowsSpotlightFeatures' 1

# Telemetry: Pro can't fully disable, this sets it to the minimum allowed
Set-Reg "$pol\DataCollection" 'AllowTelemetry' 0
Set-Reg "$pol\DataCollection" 'DoNotShowFeedbackNotifications' 1
Set-Reg "$pol\DataCollection" 'AllowCommercialDataPipeline' 0
Set-Reg 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\DataCollection' 'AllowTelemetry' 0

# Activity history / clipboard cloud sync
Set-Reg "$pol\System" 'PublishUserActivities' 0
Set-Reg "$pol\System" 'UploadUserActivities' 0
Set-Reg "$pol\System" 'AllowCrossDeviceClipboard' 0

# Copilot
Set-Reg 'HKCU:\Software\Policies\Microsoft\Windows\WindowsCopilot' 'TurnOffWindowsCopilot' 1
Set-Reg "$pol\WindowsCopilot" 'TurnOffWindowsCopilot' 1
Set-Reg 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced' 'ShowCopilotButton' 0

# Recall / AI data analysis (only exists on Copilot+ PCs; harmless otherwise)
Set-Reg "$pol\WindowsAI" 'DisableAIDataAnalysis' 1
Set-Reg "$pol\WindowsAI" 'AllowRecallEnablement' 0
try {
    $recall = Get-WindowsOptionalFeature -Online -FeatureName Recall -ErrorAction Stop
    if ($recall.State -eq 'Enabled') {
        Disable-WindowsOptionalFeature -Online -FeatureName Recall -NoRestart | Out-Null
        Write-Host "  Recall feature disabled"
    }
} catch { Write-Host "  Recall feature not present on this device (fine)" }

# Widgets / news feed
Set-Reg "$pol\Dsh" 'AllowNewsAndInterests' 0

# ---------- 6. OneDrive ----------
Write-Host "`n[6/8] Removing OneDrive..." -ForegroundColor Cyan
Set-Reg "$pol\OneDrive" 'DisableFileSyncNGSC' 1
Stop-Process -Name OneDrive -Force -ErrorAction SilentlyContinue
$odSetup = @("$env:SystemRoot\System32\OneDriveSetup.exe", "$env:SystemRoot\SysWOW64\OneDriveSetup.exe") |
           Where-Object { Test-Path $_ } | Select-Object -First 1
if ($odSetup) {
    Start-Process -FilePath $odSetup -ArgumentList '/uninstall' -Wait
    Write-Host "  OneDrive uninstalled"
} else {
    Write-Host "  OneDrive installer not found (may already be gone)"
}
# Remove OneDrive from File Explorer's side panel
Set-Reg 'HKCR:\CLSID\{018D5C66-4533-4307-9B53-224DE2ED1FE6}' 'System.IsPinnedToNameSpaceTree' 0 2>$null

# ---------- 7. Startup entries ----------
Write-Host "`n[7/8] Cleaning known auto-start entries..." -ForegroundColor Cyan
$runKeys = @('HKCU:\Software\Microsoft\Windows\CurrentVersion\Run',
             'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run')
$killList = 'OneDrive*','MicrosoftEdgeAutoLaunch*','Teams*','com.squirrel.Teams*','Spotify*','Discord*'
foreach ($k in $runKeys) {
    if (Test-Path $k) {
        $props = (Get-ItemProperty $k).PSObject.Properties |
                 Where-Object { $_.Name -notmatch '^PS' }
        foreach ($p in $props) {
            foreach ($pattern in $killList) {
                if ($p.Name -like $pattern) {
                    Remove-ItemProperty -Path $k -Name $p.Name -ErrorAction SilentlyContinue
                    Write-Host "  removed startup entry: $($p.Name)"
                }
            }
        }
    }
}
Write-Host "  Remaining startup entries (review these in Task Manager > Startup apps):"
foreach ($k in $runKeys) {
    if (Test-Path $k) {
        (Get-ItemProperty $k).PSObject.Properties |
            Where-Object { $_.Name -notmatch '^PS' } |
            ForEach-Object { Write-Host "    - $($_.Name)" }
    }
}

# ---------- 7b. Audit: things a mini-PC maker's image might leave behind ----------
# This section only LISTS things for you to review. It changes nothing.
Write-Host "`n[7b/8] Audit (review only, nothing is changed here)..." -ForegroundColor Cyan

Write-Host "`n  -- Installed programs NOT from Microsoft/Intel/AMD/NVIDIA/Realtek/Google --" -ForegroundColor Yellow
$uninstRoots = @('HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*',
                 'HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*',
                 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*')
Get-ItemProperty $uninstRoots -ErrorAction SilentlyContinue |
    Where-Object { $_.DisplayName -and $_.Publisher -notmatch 'Microsoft|Intel|Advanced Micro|AMD|NVIDIA|Realtek|Google' } |
    Sort-Object DisplayName |
    ForEach-Object { Write-Host ("    {0}  [{1}]" -f $_.DisplayName, $_.Publisher) }

Write-Host "`n  -- Scheduled tasks outside the Microsoft folder --" -ForegroundColor Yellow
Get-ScheduledTask -ErrorAction SilentlyContinue |
    Where-Object { $_.TaskPath -notlike '\Microsoft\*' -and $_.State -ne 'Disabled' } |
    ForEach-Object { Write-Host ("    {0}{1}" -f $_.TaskPath, $_.TaskName) }

Write-Host "`n  -- Services running from outside C:\Windows --" -ForegroundColor Yellow
Get-CimInstance Win32_Service -ErrorAction SilentlyContinue |
    Where-Object { $_.PathName -and $_.PathName -notmatch '(?i)\\Windows\\' -and $_.StartMode -ne 'Disabled' } |
    Sort-Object Name |
    ForEach-Object { Write-Host ("    {0}  ->  {1}" -f $_.Name, $_.PathName) }

Write-Host "`n  -- Defender exclusions (malware often adds these; you should see none) --" -ForegroundColor Yellow
try {
    $mp = Get-MpPreference
    @($mp.ExclusionPath) + @($mp.ExclusionProcess) + @($mp.ExclusionExtension) |
        Where-Object { $_ } | ForEach-Object { Write-Host "    $_" }
    if (-not ($mp.ExclusionPath -or $mp.ExclusionProcess -or $mp.ExclusionExtension)) { Write-Host "    none (good)" }
} catch { Write-Host "    could not read Defender settings" }

Write-Host "`n  -- Proxy and hosts file (should be empty/default) --" -ForegroundColor Yellow
netsh winhttp show proxy | ForEach-Object { Write-Host "    $_" }
$ps = Get-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings' -ErrorAction SilentlyContinue
Write-Host "    User proxy enabled: $($ps.ProxyEnable)  Server: $($ps.ProxyServer)  AutoConfig: $($ps.AutoConfigURL)"
$hosts = Get-Content "$env:SystemRoot\System32\drivers\etc\hosts" -ErrorAction SilentlyContinue |
         Where-Object { $_ -and $_.Trim() -notmatch '^#' }
if ($hosts) { Write-Host "    hosts file entries:"; $hosts | ForEach-Object { Write-Host "      $_" } }
else { Write-Host "    hosts file: no custom entries (good)" }

Write-Host "`n  Anything above you don't recognize is worth a web search before you leave it installed." -ForegroundColor Yellow

# ---------- 8. Defender + Windows Update ----------
Write-Host "`n[8/8] Defender and Windows Update..." -ForegroundColor Cyan
try {
    Update-MpSignature -ErrorAction Stop
    Write-Host "  Defender definitions updated"
} catch { Write-Warning "Could not update Defender definitions: $($_.Exception.Message)" }

Write-Host "  Opening Windows Update - click 'Check for updates' and install everything,"
Write-Host "  including Advanced options > Optional updates (firmware/drivers)."
Start-Process 'ms-settings:windowsupdate'

# Restart Explorer so UI changes take effect
Stop-Process -Name explorer -Force -ErrorAction SilentlyContinue

if (-not $SkipScan) {
    Write-Host "`nStarting Defender FULL scan (can take an hour or more; you can keep working)..." -ForegroundColor Cyan
    Start-MpScan -ScanType FullScan -AsJob | Out-Null
    Write-Host "  Check results in: Windows Security > Virus & threat protection > Protection history"
}

Write-Host "`nDone. Restart the PC when convenient. Log saved to: $log" -ForegroundColor Green
Stop-Transcript | Out-Null
