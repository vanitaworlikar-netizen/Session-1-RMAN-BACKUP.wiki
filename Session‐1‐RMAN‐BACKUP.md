** *Rman Backup:**

RMAN (Recovery Manager) backup is used to restore and recover data the old data in an Oracle database. If any datafile, control file, or redo log file is deleted or corrupted, we can restore it from the backup and recover the database to a consistent and up-to-date state.

To take a complete and recoverable backup, the database should be in ARCHIVELOG mode. 
***
**How to Start RMAN Backup Process:**

To start the RMAN backup process, first ensure that the database is running and in OPEN mode so that the datafiles can be accessed. After that, go to the operating system prompt ($) and type "rman target /". This command will open the RMAN utility and connect it to the target database, after which the RMAN prompt will appear, allowing you to perform backup operations.

<img width="726" height="186" alt="image" src="https://github.com/user-attachments/assets/fa9c0f23-701f-434a-859c-e96c693cb998" />
