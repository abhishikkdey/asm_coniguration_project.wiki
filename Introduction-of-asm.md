## ASM (Automatic Storage Management)
ASM (Automatic Storage Management) is an Oracle-provided storage management solution that simplifies and optimizes the way Oracle databases store and access data files. It acts as a volume manager + file system specifically designed for Oracle databases

It is a feature in oracle where ASM itself balence the data on the disk and give best performance
before the introduction of asm data is tuned manually on the disk by dba
ASM gives features of add/remove disk to move the data automatically.
file management system is automatically managed by ASM. Before asm fileas are managed manually
logical volume manager is manually manage by DBA . BUT ASM Automatically manage the volume no require of logical volume manager
reducing the errors associated to manually manual maintenance task.

## Benifits of using ASM
ASM stripe and mirror everything policy coupled with automatic rebalancing operation means that input/outpur performance tuning aimed at balencing disk utilization and eliminating disk hot spot is not required

data file movements and reorganization placement of datafiles to satisfy performance requirement and spae constraints is not required.

no longer need to define and enforce a file naming policy 
logical volume , file system, cluster file system and raw device management not required.

## ASM instance primary process

<img width="615" height="403" alt="image" src="https://github.com/user-attachments/assets/789ff12d-be6f-46f4-86da-988e7e9493d1" />



<img width="549" height="386" alt="image" src="https://github.com/user-attachments/assets/9eed8c1f-6516-4016-9f1d-a46723dffe28" />

<img width="608" height="360" alt="image" src="https://github.com/user-attachments/assets/ea3cc2ff-742d-48db-9dd2-6791911b76eb" />

## BACKBROUND PROCESS concerning to ASM
asm instane comprising of mandatory background process as well as option background process
among the background process some of these are listed below
ARCn,
ckpt,
dbwn,
diag,
jnnn,
pmon,
psp0,
reco
smon and many others
## these background process are not always do the same task as it would do in case of database instance for e.g lgwr proess is reposible for copying the change vector of from the log buffer of sga to rego log on disk. in the case of asm instance does not contain log buffer on its sga and also it does not use online rego log file on disk. the lgwr process in asm instance copying the log information to a asm disk.

## ASM instance primary process

<img width="615" height="403" alt="image" src="https://github.com/user-attachments/assets/954e2a29-d607-4cf9-88e2-e7b96de05346" />

#  Why ASM is Used

Before ASM, DBAs had to manage:
##	Raw devices
##	File systems
##	Manual disk striping and mirroring
ASM automates these tasks and improves performance and availability

#  Key Features of ASM

## Automatic disk striping
## Automatic mirroring (data redundancy)
## Online disk add/drop (rebalance)
## High performance I/O
## Simplified storage management
## Integrated with Oracle RAC and Data Guard





