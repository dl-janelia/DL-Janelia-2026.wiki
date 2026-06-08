# Downloading Files from Remote Machines with rsync

Use `rsync` to efficiently download files from remote machines. It's faster than `scp` for large files or repeated transfers.

## Linux / WSL / Mac

### Basic: Single File
```bash
rsync -e "ssh -i ~/.ssh/S-XX.pem" S-XX@REMOTE_IP:/path/to/remote/file ~/local/destination/
```

### With Directory (recursive)
```bash
rsync -e "ssh -i ~/.ssh/S-XX.pem" -r --progress S-XX@REMOTE_IP:/path/to/remote/dir/ ~/local/destination/
```

---

## Windows (PowerShell or WSL)

### Option 1: WSL Terminal (Recommended)
Use the Linux commands above directly in WSL.

### Option 2: PowerShell with scp (no extra tools needed)
```powershell
scp -i $env:USERPROFILE\.ssh\S-XX.pem -r S-XX@REMOTE_IP:/path/to/remote/dir/ C:\local\destination\
```

**Note**: `scp` is slower but works out-of-the-box on modern Windows with OpenSSH.

---

## Key Points

- **SSH Key**: Replace `~/.ssh/S-XX.pem` with your actual key path
- **Remote User**: `S-XX` replace this with your key name
- **Remote IP**: Replace `REMOTE_IP` with the actual machine IP that you got sent
- **Trailing slash**: The trailing `/` after remote path means "contents of directory"
- **Local destination**: Use `~/` for home directory or absolute paths

## Example

Download results from a job:
```bash
rsync -e "ssh -i ~/.ssh/S-XX.pem" -r --progress S-XX@122.188.1.100:~/job_results/ ~/Downloads/results/
```

---

## Troubleshooting

- **Permission denied**: Check SSH key permissions: `chmod 600 ~/.ssh/TA-RS.pem`
- **Host key verification**: First SSH in manually to accept the host key
- **Connection timeout**: Verify the IP address and that the remote machine is reachable
