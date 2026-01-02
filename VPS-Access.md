# VPS Access

This runbook documents how to access the VPS server used for the ephemeral environments platform.

---

## Server Details

| Attribute | Value |
|-----------|-------|
| **Provider** | Oracle Cloud Infrastructure (OCI) |
| **Public IP** | `168.138.151.63` |
| **Hostname** | `genilda` |
| **SSH User** | `ubuntu` |
| **SSH Port** | `22` |
| **OS** | Ubuntu 24.04.3 LTS (Noble Numbat) |
| **Architecture** | ARM64 (aarch64) |

---

## SSH Access

### Standard Connection

```bash
ssh ubuntu@168.138.151.63
```

### With Specific Key

```bash
ssh -i ~/.ssh/your_key ubuntu@168.138.151.63
```

### SSH Config (Recommended)

Add to `~/.ssh/config`:

```
Host k8s-preview
    HostName 168.138.151.63
    User ubuntu
    Port 22
    IdentityFile ~/.ssh/id_ed25519
```

Then connect with:

```bash
ssh k8s-preview
```

---

## Adding New Team Members

| Step | Action |
|------|--------|
| 1 | Get the team member's public SSH key |
| 2 | Connect to the VPS |
| 3 | Add the key to authorized_keys |
| 4 | Verify permissions |

```bash
# Add the key
echo "ssh-ed25519 AAAA... user@email" >> ~/.ssh/authorized_keys

# Verify permissions
chmod 600 ~/.ssh/authorized_keys
chmod 700 ~/.ssh
```

---

## Sudo Access

The `ubuntu` user has passwordless sudo access:

```bash
sudo <command>
```

---

## Common Operations

### Check System Resources

| Command | Purpose |
|---------|---------|
| `htop` | CPU and memory usage (interactive) |
| `df -h` | Disk usage |
| `free -h` | Memory summary |

```bash
# CPU and Memory
htop

# Disk usage
df -h

# Memory
free -h
```

### Check Running Services

```bash
# Systemd services
systemctl list-units --type=service --state=running

# k3s status
sudo systemctl status k3s
```

### View Logs

```bash
# System logs
sudo journalctl -f

# k3s logs
sudo journalctl -u k3s -f
```

---

## Troubleshooting

### Connection Refused

**Symptoms:**
- SSH connection times out or is refused

**Investigation:**

| Step | Action |
|------|--------|
| 1 | Check if VPS is running in OCI console |
| 2 | Verify security list allows port 22 |
| 3 | Check SSH service status |

```bash
sudo systemctl status ssh
```

**Resolution:**
- Restart VPS from OCI console if unresponsive
- Update security list rules if port 22 is blocked

---

### Permission Denied

**Symptoms:**
- SSH prompts for password or shows "Permission denied"

**Investigation:**

| Step | Action |
|------|--------|
| 1 | Verify your public key is in `~/.ssh/authorized_keys` |
| 2 | Check file permissions |
| 3 | Review SSH auth logs |

```bash
# Check permissions
ls -la ~/.ssh/

# Check SSH logs
sudo tail -f /var/log/auth.log
```

**Resolution:**
- Add your public key to `~/.ssh/authorized_keys`
- Fix permissions: `chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys`

---

### Disk Full

**Symptoms:**
- Commands fail with "No space left on device"
- Services failing to start

**Investigation:**

```bash
# Check disk usage
df -h

# Find large directories
sudo du -sh /* | sort -rh | head -10
```

**Resolution:**

```bash
# Clean container images
sudo crictl rmi --prune

# Clean old logs
sudo journalctl --vacuum-time=3d

# Clean old containerd data
sudo k3s crictl rmi --prune
```

---

## Emergency Recovery

### VPS Not Responding

| Step | Action |
|------|--------|
| 1 | Access OCI Console |
| 2 | Use Console Connection for serial access |
| 3 | Or reboot instance from console |

### Lost SSH Access

| Step | Action |
|------|--------|
| 1 | Access OCI Console |
| 2 | Use Cloud Shell to connect |
| 3 | Or use Console Connection |
| 4 | Add SSH key via instance metadata |

> **Note:** Oracle Cloud Console provides emergency access when SSH is unavailable.

---

## Related Pages

- [[Operations]]
- [[K3s Operations]]
- [[Cluster Recovery]]
