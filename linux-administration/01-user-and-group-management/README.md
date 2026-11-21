# Linux User and Group Administration

**Status: In progress — this lab has been documented but has not yet been executed or verified.**

## Objective

Create a Linux user named `ahmad`, create a group named `developers`, add the user to that group, and configure a project directory with least-privilege permissions.

## Environment

- Distribution: Linux Mint or Ubuntu
- Shell: Bash
- Environment: Personal test machine or virtual machine
- Privileges: A user with sudo access

> Run this only on your own test system. Do not experiment with user accounts or permissions on a production machine.

## Tasks

1. Create the `ahmad` user.
2. Create the `developers` group (if it does not already exist).
3. Add `ahmad` to `developers`.
4. Create `/home/ahmad/projects`.
5. Set the directory owner to `ahmad` and group to `developers`.
6. Set permissions to `770`: owner and group have full access; everyone else has no access.

## Commands

Run each command and understand its purpose before moving to the next one:

```bash
sudo adduser ahmad
getent group developers || sudo groupadd developers
sudo usermod -aG developers ahmad
sudo mkdir -p /home/ahmad/projects
sudo chown ahmad:developers /home/ahmad/projects
sudo chmod 770 /home/ahmad/projects
```

## Verification

Run:

```bash
id ahmad
getent group developers
ls -ld /home/ahmad/projects
stat -c '%U %G %a %n' /home/ahmad/projects
```

Expected key result from the final command:

```text
ahmad developers 770 /home/ahmad/projects
```

The `id ahmad` output should show `developers` among the user's supplementary groups. If the user was already logged in, start a new login session before testing group membership from that session.

## Evidence to add after completing the lab

- [ ] Terminal output showing `id ahmad`
- [ ] Terminal output showing the `developers` group
- [ ] Terminal output showing directory ownership and mode
- [ ] A short explanation of what `chown`, `chmod 770`, and `usermod -aG` do
- [ ] Any errors encountered and how they were resolved

Add screenshots with sensitive information removed. Do not include passwords, tokens, private keys, or other secrets.

## What this demonstrates

Once executed and verified, this lab can provide evidence of basic Linux account management, group administration, directory ownership, and Unix permission management.

**Important:** This repository documents the exercise. It is not evidence of completion until the commands have been run and the verification output has been added.
