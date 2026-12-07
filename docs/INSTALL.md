# Install

## Requirements

- Windows 10 22H2 / 11, x64
- administrator rights
- network off or a firewall rule for `Photoshop.exe`
- 20 GB free, SSD

## Steps

1. Extract with the README password
2. Network off, or the rule below
3. Run `Photoshop_2026_installer.exe` as administrator
4. Default path, clear the launch checkbox
5. Copy `patch` into the install folder, overwrite everything
6. Start Photoshop, `Help → Manage my account` must show no trial
7. Preferences → Scratch Disks → pick a non-system SSD

## Firewall

```powershell
New-NetFirewallRule -DisplayName "PS block" -Direction Outbound -Program "C:\Program Files\Adobe\Adobe Photoshop 2026\Photoshop.exe" -Action Block
```

Removal: `Remove-NetFirewallRule -DisplayName "PS block"`.

## Troubleshooting

- Trial banner: patch too late, repeat step 5
- Neural filters greyed: `models` from `patch` missing
- Camera Raw refuses: patch depth wrong
- Flicker: turn GPU compositing on
