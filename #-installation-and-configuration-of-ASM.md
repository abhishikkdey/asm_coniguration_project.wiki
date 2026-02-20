# # # here i made a complete new machine in my virtual box after that i install linux then oracle then [Configure Oracle ASM]), [Install Grid Software], configure asm diskgroup, install oracle software then create a database on asm through DBCA.
[Install Oracle Software](https://www.support.dbagenesis.com/post/oracle-12c-installation-on-linux-with-asm#viewer-6kuop)

# creating a VM allocate disk and install linux - 1 step
<img width="966" height="602" alt="image" src="https://github.com/user-attachments/assets/79b46ad1-7dc1-449b-96d0-ce389b08208d" />

note - asm configuration will be done on machine asm

# [Prerequisites]
yum install -y oracle-database-preinstall-19c
yum -y install oracleasm*
yum -y install kmod-oracleasm*
# Add below OS groups
groupadd -g 54327 asmdba
groupadd -g 54328 asmoper
groupadd -g 54329 asmadmin
# Addasmdba as secondary group to Oracle user
usermod -a -G asmdba oracle
# Create Grid User
useradd -u 54331 -g oinstall -G dba,asmdba,asmoper,asmadmin,racdba grid
Change the password for Oracle and Grid user

passwd oracle
passwd grid
# Create the Directories for Oracle Database installation
mkdir -p /u01/app/oracle

mkdir -p /u01/app/oracle/product/19.0.0/dbhome_1

chwon -R oracle:oinstall /u01
# Create the Directories for Oracle Grid installation
mkdir –p  /u01/app/grid

mkdir –p  /u01/app/grid/product/19.0.0/grid_home

chown -R grid:oinstall  /u01/app/grid

chmod -R 775 /u01
# Step2. Configure Oracle ASM
'oracleasm configure -i'

<img width="648" height="344" alt="image" src="https://github.com/user-attachments/assets/ea66ef51-a099-4137-b920-01121527ef4d" />

'oracleasm init'

<img width="528" height="141" alt="image" src="https://github.com/user-attachments/assets/2e190e22-c7e3-4eae-8622-34bc195e2894" />

# disk added 30 gb
<img width="626" height="214" alt="image" src="https://github.com/user-attachments/assets/e0666ae1-96d5-4674-862a-8d19325ddef0" />

# 'fdisk -l' to list the disk and for partition 'fdisk /dev/sdb'
<img width="620" height="310" alt="image" src="https://github.com/user-attachments/assets/74e5019c-53e2-4694-a8de-13821ac5055e" />

<img width="602" height="82" alt="image" src="https://github.com/user-attachments/assets/f07303bd-5e04-4be5-a171-acc856e3fc68" />

# creating disk for data and fra

<img width="512" height="128" alt="image" src="https://github.com/user-attachments/assets/dfe6e0dc-baf3-4576-ac78-5e23a9ab6b79" />

# To check the disk 'ls -lrt /dev/oracleasm/disks'

<img width="445" height="93" alt="image" src="https://github.com/user-attachments/assets/f0dc3033-1367-44d4-bcf2-43a06b5f6281" />

<img width="1069" height="422" alt="image" src="https://github.com/user-attachments/assets/f6227ca1-cdb4-4317-9e7e-a9af7ff786cb" />
#unzip from grid user

'unzip linuxx64_12201_grid_home.zip-d /u01/app/grid/product/19.3.0/grid_home'

'cd /u01/app/grid/product/19.0.0/grid_home'

<img width="831" height="551" alt="image" src="https://github.com/user-attachments/assets/7c6f4e58-8def-4230-914e-c71f40f609dd" />


<img width="728" height="173" alt="image" src="https://github.com/user-attachments/assets/40cd202c-f5d1-4fe2-b17d-ecd88f449908" />

<img width="824" height="549" alt="image" src="https://github.com/user-attachments/assets/322047e6-cca9-4c24-8bb9-3a1d0b4d7730" />

<img width="815" height="543" alt="image" src="https://github.com/user-attachments/assets/9228924d-9b0f-4f34-aa9f-5865520597be" />

<img width="834" height="539" alt="image" src="https://github.com/user-attachments/assets/24f6f055-f534-400c-acfc-c9ee766d01ce" />

#from grid

# 'cd /u01/app/grid/product/19.0.0/grid_home/bin'

# './asmca'

<img width="1033" height="449" alt="image" src="https://github.com/user-attachments/assets/c4155b02-f2f0-4cbd-8644-8b440d21fd36" />

<img width="959" height="607" alt="image" src="https://github.com/user-attachments/assets/06fe2a5e-a694-4d23-9714-7f7c40be0b82" />

<img width="968" height="606" alt="image" src="https://github.com/user-attachments/assets/2ab9a5e6-dbe0-4607-8f63-f5d1d7cfcee0" />

<img width="989" height="612" alt="image" src="https://github.com/user-attachments/assets/48c9ca05-9522-4f7f-881c-9a3fe25ef7b5" />

##'init 6' to restart and login from oracle

# create container database with advance configuration from oracle user path '/u01/app/oracle/product/19.0.0/dbhome_1/bin' using ./dbca

<img width="868" height="608" alt="image" src="https://github.com/user-attachments/assets/26201525-3f08-4d25-beec-92f0b6ff32e0" />

# DBCA Does Not Display ASM Disk Groups in 19c

##following permission is to be given before ./dbca to list both the disk

##'chmod 6751 /u01/app/oracle/product/19.0.0/dbhome_1/'

<img width="681" height="277" alt="image" src="https://github.com/user-attachments/assets/081a655a-af5a-44f2-b264-fb5e6b153763" />


<img width="723" height="187" alt="image" src="https://github.com/user-attachments/assets/b75ff53f-646d-44b9-be8c-16bfb1f9af68" />


<img width="852" height="208" alt="image" src="https://github.com/user-attachments/assets/fb136452-1f72-4f25-b096-3460d586fb65" />



<img width="820" height="606" alt="image" src="https://github.com/user-attachments/assets/dc8632df-b93b-4a9e-adef-2ae6d40ab58e" />





