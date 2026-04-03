**Rman Backup:**

RMAN (Recovery Manager) backup is used to restore and recover data the old data in an Oracle database. If any datafile, control file, or redo log file is deleted or corrupted, we can restore it from the backup and recover the database to a consistent and up-to-date state.

To take a complete and recoverable backup, the database should be in ARCHIVELOG mode. 
***
**How to Start RMAN Backup Process:**

To start the RMAN backup process, first ensure that the database is running and in OPEN mode so that the datafiles can be accessed. After that, go to the operating system prompt ($) and type "rman target /". This command will open the RMAN utility and connect it to the target database, after which the RMAN prompt will appear, allowing you to perform backup operations.

<img width="726" height="186" alt="image" src="https://github.com/user-attachments/assets/fa9c0f23-701f-434a-859c-e96c693cb998" />
***

***

**We can take backups in various ways depending on our requirements.**

* Full database backup
* Database backup along with archive logs
* Backup of individual datafiles

For a full database backup, we simply need to execute the command backup database; at the RMAN prompt. This command backs up all the datafiles, control file, and SPFILE. RMAN automatically creates the required path and stores the backup data, and the location is displayed in the output. Typically, the datafiles are stored in backup sets, while the control file and SPFILE are stored in autobackup.

<img width="753" height="538" alt="image" src="https://github.com/user-attachments/assets/7ef380ee-6d4d-46b0-8d5c-6f6019cfa68a" />
***

***

**RMAN ‘LIST BACKUP’ command displays all backup sets, showing details such as backup type, size, device type, elapsed time, completion time, and the datafiles included in each backup; for example, the full backup completed on 03-APR-26 includes system01.dbf, sysaux01.dbf, undotbs01.dbf, and users01.dbf.**

<img width="969" height="452" alt="image" src="https://github.com/user-attachments/assets/048db4ec-a5bb-4ab6-97c9-99ff127efc75" />

***

AMZON recovery folder has archivelogs, backups, online logs, and a control file to help manage database recovery.

<img width="887" height="158" alt="image" src="https://github.com/user-attachments/assets/71d5a344-8240-4f7b-9c1f-906434d37e19" />
***

After the backup is completed, the RMAN backup files are generated and stored in the specified path, as shown in the output.

<img width="727" height="130" alt="image" src="https://github.com/user-attachments/assets/d4ce5d4d-806c-4e48-93de-a964068fe35c" />
***

***
We can also take a backup along with archive logs by using the command backup database plus archivelog; at the RMAN prompt, which backs up all datafiles, control file, SPFILE, and both current and archived redo log files, and stores them in the specified path with a date and time format.

<img width="722" height="409" alt="image" src="https://github.com/user-attachments/assets/336a29f1-6c3c-401d-ae9f-77828c086141" />
***

**We can take backup one by datafile like, I have one datafile users01.dbf, I want to backup that specific datafile, for that I have to know at first the file_id (1,2,3,5,7…) that file id get to know from dba_data_files view. We have type the command for backup “backup datafile 7;"**

<img width="762" height="531" alt="image" src="https://github.com/user-attachments/assets/f5f7f2a8-19fb-4ccc-8213-f73f3c93b339" />
***

***

**If the users01.dbf datafile gets deleted for any reason, the database will generate errors and the corresponding tablespace will become inaccessible.**

<img width="915" height="369" alt="image" src="https://github.com/user-attachments/assets/50afec25-8ec9-4c7c-8216-26eab5675bd1" />

***

**We can restore the database from a full backup or a specific datafile backup; if a specific datafile backup is not available, we need to start the database in mount mode, restore and recover the datafile using RMAN with ‘RESTORE DATAFILE 7’ and ‘RECOVER DATAFILE 7’, and then bring the tablespace online using ‘ALTER TABLESPACE users ONLINE’.**

<img width="883" height="34" alt="image" src="https://github.com/user-attachments/assets/ba3c61d9-efdf-42fd-87fa-03338a9badb9" />

<img width="893" height="39" alt="image" src="https://github.com/user-attachments/assets/780d17c5-5406-48b7-ba21-31b805ab0cf4" />


<img width="902" height="321" alt="image" src="https://github.com/user-attachments/assets/53205877-c6fd-4a14-8235-fbab5c939522" />

**Now, the datafile will be restored and reflected in the same path.:**

<img width="911" height="373" alt="image" src="https://github.com/user-attachments/assets/4e753ce1-e9b2-4cfb-901c-7c372f82c374" />

**Similarly, any specific datafile can be restored using this method**

<img width="888" height="212" alt="image" src="https://github.com/user-attachments/assets/33fb0462-bb2d-4e0d-8adb-85f558a9cc6a" />


***

**After completing the datafile recovery using RMAN, the RMAN session was exited, and then the specific tablespace ‘users’ was brought online using the SQL command ‘ALTER TABLESPACE users ONLINE’, confirming that the tablespace was successfully altered.**

<img width="887" height="198" alt="image" src="https://github.com/user-attachments/assets/83697c34-d724-486e-9130-0c8b53dad78b" />




