# Shellcam

**shellcam** - A script to log user terminal sessions on remote SSH connections to restricted, immutable files.

## Overview

Shellcam attaches itself to SSHD using the `ForceCommand` directive to force users
into a logging script that runs with *elevated privileges*.
This ensures that terminal session logs are stored in a restricted directory that average users cannot modify or delete,
providing non-repudiable audit trails for SSH sessions.

## Features

### Session Logging

1. **Full session logging to text files**
  - Records everything the user sees and types
  - Logs are append-only while active, immutable when complete
  - Logging operates at the root level while the user shell runs at user level
  - Non-privileged users cannot stop the logging process
  - If logging dies, the shell dies—simple fail-safe design

1. **Bash history immutability**
  - Bash history files cannot be deleted
  - Only new entries may be added
  - Prevents history tampering or erasure

1. **Username consistency**
  - Username remains consistent across privilege escalation commands
  - Works across `sudo -i`, `sudo su`, and `sudo bash` transitions
  - Maintains audit trail continuity even with privilege changes

## Installation

Run the installation script from the repository root:

```bash
shellcam/install.sh
```

Answer the prompts as they appear. The installer will:

- Create the logging directory (`/var/log/sessions/`)
- Set appropriate permissions and immutability flags
- Configure the `ForceCommand` directive in SSHD config
- Add sudoers permissions for the logging script

## How It Works

### The Sudoers Mechanism

The installation script adds a directive to `/etc/sudoers`,
allowing all users to execute the Shellcam script with `sudo` privileges—and only this script.
This is the key to keeping logs immutable:

```bash
# Added to /etc/sudoers
ALL ALL = (root) NOPASSWD: /path/to/shellcam.sh
```

This allows the logging script to write to `/var/log/sessions/` (which is protected at the root level)
while the user's shell executes at their own privilege level.

### SSHD Integration

The `ForceCommand` directive in `/etc/ssh/sshd_config` forces every SSH session through Shellcam:

```bash
ForceCommand /path/to/shellcam.sh
```

When a user connects via SSH:

1. SSHD accepts the connection
1. ForceCommand invokes Shellcam
1. Shellcam starts logging the session
1. Shellcam spawns the user's shell
1. Everything the user does is logged
1. When the shell exits, logging stops and the log becomes immutable

## Configuration

### Default Log Location

Logs are stored in `/var/log/sessions/` with names based on username and timestamp,
something like: `/var/log/sessions/john.doe-20240115-143022.log`

### Log Immutability

Logs are protected using the `chattr` (change attribute) command:

```bash
chattr +ia /var/log/sessions/*
```

The `+ia` flags mean:

- `i`: immutable—file cannot be modified, deleted, or renamed
- `a`: append-only—new data can only be appended, not overwritten

## Integration with BullSH

Shellcam can be integrated with BullSH (a honeypot shell) to create a layered defense:

### Correct Integration

Ensure Shellcam leads into BullSH, **not** vice versa:

```
SSH Connection
		↓
Shellcam (logging at root level)
		↓
BullSH (deception at user level)
```

This allows Shellcam to capture everything within a BullSH session.

## Usage

### Automatic Operation

Once installed, Shellcam operates automatically for all SSH sessions.
Users won't notice any difference in their SSH experience.

### Reviewing Logs

#### Queue All Logs for Review

Use this command (or function) to view logs in descending order (newest first):

```bash
mapfile -t logs < <(ls -1t /var/log/sessions/*)

for log in "${logs[@]}"; do
	 less -R "${log}" && read -r -e -p "Delete \"${log}\"?: " del
	 if [[ "${del}" =~ ^[yY] ]]; then
		  chattr -i -a "${log}"
		  rm -v "${log}"
	 fi
done
```

#### Add to `.bashrc`

For easier access, add this as a function in your `~/.bashrc`:

```bash
review_sessions() {
	 mapfile -t logs < <(ls -1t /var/log/sessions/*)

	 for log in "${logs[@]}"; do
		  less -R "${log}" && read -r -e -p "Delete ${log@Q}?: " del
		  if [[ "${del}" =~ ^[yY] ]]; then
				chattr -i -a "${log}"
				rm -v "${log}"
		  fi
	 done
}
```

Then run `review_sessions` anytime you launch Bash.

### Active Monitoring of History Files

Monitor all bash history files in home directories in real-time:

```bash
mapfile -t histories < <(find /home -maxdepth 2 -type f -name '*history')

for history in "${histories[@]}"; do
	 printf 'Monitoring %s:\n\n' "${history}"
	 sleep 1.5
	 tail -f -n 10 "${history}" &
done
```

This command:

1. Finds all history files in user home directories
1. Starts monitoring the last 10 lines of each file
1. Updates in real-time as users add new commands to history

## Security Considerations

### What Shellcam Logs

- [x] **All terminal input**: Every command the user types
- [x] **All terminal output**: Everything displayed to the user
- [x] **Session metadata**: Username, timestamps, privilege escalation events
- [x] **Bash history**: Command history even if user attempts deletion
- [ ] **Keystroke timing**: When exactly keys were pressed (only what was typed)
- [ ] **GUI applications**: Only terminal input/output

### Limitations

1. **Root users can still escalate**: A user with root access or `sudo` to root can potentially disable logging
1. **Requires proper permissions**: The logging directory must have proper ownership and permissions
1. **Disk space**: Verbose sessions will consume significant disk space—monitor `/var/log/sessions/` capacity
