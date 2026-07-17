# Linux Backup Utility

This script creates an encrypted tar system backup from a list of files and optionally copies it to additional directories.

## Requirements

*   `Bash`
*   `tar`
*   `gpg`

## Configuration

The script relies on the configuration file `bak.cfg` to define backup settings. **You *must* configure this file before running the script.**

*   `lDir`: Local backup destination directory.
*   `key`: Public GPG key for encryption.
*   `rDirs`: (Optional) Array of additional directories to copy the backup to.
*   `bList`: Array of files to include in the backup. List entries without leading or trailing `/`:
    ```
    bList=("home/user" "etc/crontab" "path/to/file/3" "path/to/file/4")
    ```

## Usage

1.  **Configure `bak.cfg`:** Edit the file with your paths, public GPG key, and backup file list.
2.  **Run the Script:** Execute in shell
3.  **Automation:** Automate with cron or alternative program
