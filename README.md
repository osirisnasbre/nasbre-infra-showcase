[Portfolio](https://github.com/osirisnasbre) / [Infrastructure](https://github.com/users/osirisnasbre/projects/14)

# NASBRE Infrastructure

I built this project to help me restore the NASBRE website on a new server. The website has its own version history. The recovery guide points to a specific release so I know which version to start with.

## Keeping a usable backup

A missing file can mean two very different things. I may have deliberately removed it, or the backup process may have failed to read it. If a required file is missing, the backup stops and keeps the previous copy. I can then investigate the change before accepting a new backup.

## Checking a restore

An offline check verifies that the saved configuration can be read and has the expected format. Some questions need a live test. For example, a configuration file can pass every local check while an external service no longer accepts it. The recovery guide covers both stages and explains how to roll back a change.

---

This public overview covers the recovery process. The implementation and configuration remain private.
