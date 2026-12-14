# windows-file-server-testing

CyberCZ sandbox definition for **Windows-FileServer**.

The image is Windows Server 2025 Standard Evaluation with the File Server role, SMB shares, NTFS permissions, and file-access auditing. Evaluation media is for platform validation and is not a production license.

File Server is a Windows Server role. The 4 vCPU, 8 GB RAM, and 120 GB disk specification is enough for SMB shares, local accounts, and the Wazuh agent. Windows Server 2025 needs at least 2 GB RAM and 32 GB disk.

- Glance image: `Windows-FileServer`
- mgmt_user: `Administrator`
- mgmt protocol: SSH
- flavor: `mcte.file-server` (4 vCPU, 8 GB RAM, 120 GB disk)
- group: `mcte-windows`

Shares:

- `Public` — authenticated users can read and change files
- `Finance` — `finance` can change files, `trainee` is denied
- `HR` — `hruser` can change files, `trainee` is denied
- `Restricted` — Administrators only

The playbook enrolls the Wazuh agent and writes the five MCTE labels. It also collects these Windows channels:

- `Security` (file access, share access, and permission changes)
- `Microsoft-Windows-SMBServer/Security`
- `Microsoft-Windows-SMBServer/Operational`

After enrollment it performs a denied read of `Finance` as `trainee` and a write to `Public`, so file-access events are sent with the MCTE labels.
