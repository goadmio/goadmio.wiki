*Restore cPanel Backup*

You can restore a full cPanel backup to GoAdmio using these methods:

*Web Method*
1. Login to GoAdmio on port 2020
2. Go to Backups > Restore a Full Backup
3. Upload the cPanel backup archive to: `/backup`

*CLI Method (as root)*
```
bash
/go/restore example
```
- Replace `example` with:
    - cPanel username
    - or filename.tar.gz
- The archive must already be in `/backup`

*Notes*
- Make sure the backup file is in `/backup` before restoring
- Check disk space before restoring large backups
- Test on a test server first if possible