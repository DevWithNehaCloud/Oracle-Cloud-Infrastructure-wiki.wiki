# OCI Block Volume with Backup (Short Concept)

In Oracle Cloud Infrastructure (OCI), a Block Volume is like a virtual hard disk that you attach to a compute instance.

You store data on the block volume (just like a disk).
You can take backups of this volume.
Backups are stored in OCI Object Storage and can be used to:

- Restore lost data
- Create new volumes
- Disaster recovery

👉 Example:
If your server crashes, you can restore the volume from backup and attach it to a new instance.

## LVM Storage Flow (OCI Block Volume to Mounted Path)

```
+--------------------------------------------------------------+
|     OCI Block Volume (Virtual Disk)                           |
|   Persistent storage attached to instance (OCI)               |
+--------------------------------------------------------------+
                          ↓
+--------------------------------------------------------------+
|        Raw Disk (/dev/sdb, /dev/xvdb)                         |
|   Unformatted disk attached to instance (no filesystem yet)   |
+--------------------------------------------------------------+
                          ↓
+--------------------------------------------------------------+
|        Physical Volume (PV) /dev/sdb                          |
|   Disk initialized for LVM (LVM metadata added)               |
|   Can be combined with other disks                            |
+--------------------------------------------------------------+
                          ↓
+--------------------------------------------------------------+
|        Volume Group (VG_data)                                 |
|   Storage pool created from one or more PVs                   |
|   Provides flexible space allocation                          |
|   (Extendable by adding more disks anytime)                   |
+--------------------------------------------------------------+
                          ↓
+--------------------------------------------------------------+
|        Logical Volume (LV_data)                               |
|   Virtual partition from VG                                   |
|   Acts like real disk (/dev/VG_data/LV_data)                  |
|   Supports dynamic resize (extend/shrink)                     |
+--------------------------------------------------------------+
                          ↓
+---------------------------------------------------------------------+
|     File System (ext4 / xfs / btrfs)                                 |
|   Organizes data into files (within directory structure)             |
|   OS can read/write data properly                                   |
+---------------------------------------------------------------------+
                          ↓
+--------------------------------------------------------------+
|        Mounted Path (/data)                                   |
|   Directory where storage is attached                         |
|   Makes storage usable for applications/users                 |
|   (Configured via mount / /etc/fstab)                         |
+--------------------------------------------------------------+
```


**Raw Disk →** Just attached disk, no structure

**PV →**Disk prepared for LVM

**VG →** Storage pool (combine multiple disks)

**LV →** Actual usable partition (flexible)

**File System→** Makes data readable (files/folders)

**Mount →** Final usable path for apps


### These are three file systems that manage data on disk. Here is a comparison between them:

| File System | Best For          | Special Feature       |
|-------------|------------------|----------------------|
| ext4        | General use      | Stable & simple      |
| xfs         | Large data       | High performance     |
| btrfs       | Advanced features| Snapshot, compression|


## Steps to create Block volume with Backup

1.Navigate to the Burger Menu, select Storage, then go to Block Volumes.


<img width="1918" height="776" alt="image" src="https://github.com/user-attachments/assets/43cc3f04-fd89-4047-9ec5-be7d43d3df82" />

2. Select the compartment hub-compute-and-storage and click on Create Block Volume


<img width="1877" height="657" alt="image" src="https://github.com/user-attachments/assets/99cb13d2-0012-4f96-8e45-9708de3b6b2a" />

3. Enter all the required fields like  Block Volume name, Select the Compartment, Select the Availability Domain(AD must be the same as the instance).

<img width="1918" height="751" alt="image" src="https://github.com/user-attachments/assets/f2cfbb38-7987-4e68-9ebd-80688445a747" />

4. Select the option custom and enter the volume size.

<img width="1918" height="622" alt="image" src="https://github.com/user-attachments/assets/41ac5e46-6a8b-4f63-9eef-2a40f3a9e7bd" />

5. Select the compartment hub-compute-and-storage and select backup policy as gold.

<img width="1908" height="640" alt="image" src="https://github.com/user-attachments/assets/6ec9dffe-0428-417e-a2ff-ed36a97fdb54" />

6. select volume encryption as "Encrypt using oracle-managed keys" and click on create block volume.

<img width="1917" height="818" alt="image" src="https://github.com/user-attachments/assets/de5469f9-3dad-4953-b8d3-0be0941077a0" />

<img width="1918" height="757" alt="image" src="https://github.com/user-attachments/assets/43648f4f-c4de-4147-8889-5c19ce17f808" />

<img width="1587" height="641" alt="image" src="https://github.com/user-attachments/assets/52aff655-61ef-4357-9d92-f768dd3221ca" />

<img width="1592" height="792" alt="image" src="https://github.com/user-attachments/assets/b875d8c3-4488-4406-883c-740c33ef77d1" />

7. Once the block volume is created, go to the Block Volume details page. On the right side, click Attached Instances.

<img width="1915" height="787" alt="image" src="https://github.com/user-attachments/assets/012e847b-5fc7-48cb-a350-039e0c33d04c" />

8.  Select the compartment hub-compute-and-storage and then click on Attach to Instance.

<img width="1577" height="286" alt="image" src="https://github.com/user-attachments/assets/57da2f66-6c9a-4e32-a018-8c7f50b0579b" />

9. Select the Attachment Type as iSCSI and the Access Type as Read/Write.

<img width="1527" height="642" alt="image" src="https://github.com/user-attachments/assets/c603876b-3a00-48b6-8cd1-55b4f363034a" />

10. Select the instance(bastion-server) from the specific compartment(hub-compute-and-storage) where you want to attach the block volume then click Attach.

<img width="1521" height="657" alt="image" src="https://github.com/user-attachments/assets/7e1af065-9a46-4586-a7d1-d4c3b366a722" />

<img width="1533" height="736" alt="image" src="https://github.com/user-attachments/assets/ab4b969b-8432-4930-a41d-3e88e43781c5" />

<img width="750" height="270" alt="image" src="https://github.com/user-attachments/assets/f31340f7-b681-49b4-a6fe-e5fbc7396834" />

<img width="1590" height="660" alt="image" src="https://github.com/user-attachments/assets/3f47ba28-b957-42f7-8f69-01ce4e97a5ab" />

<img width="825" height="590" alt="image" src="https://github.com/user-attachments/assets/bd4918ff-bec4-4d80-b28e-ab5913801f1a" />

<img width="822" height="515" alt="image" src="https://github.com/user-attachments/assets/a7583514-8cd7-4682-a813-201193b32c37" />


<img width="1918" height="722" alt="image" src="https://github.com/user-attachments/assets/d0a988bd-ec53-48e6-b867-63193830914c" />

<img width="1538" height="757" alt="image" src="https://github.com/user-attachments/assets/4edf489f-e73e-4db9-bb2f-78f290a8832d" />

<img width="1548" height="137" alt="image" src="https://github.com/user-attachments/assets/c2d3c6db-fd3c-4498-8ea9-29361bdd7d57" />

<img width="722" height="211" alt="image" src="https://github.com/user-attachments/assets/d39dd36d-c823-46fc-a45b-95b9fe85edf9" />

<img width="860" height="301" alt="image" src="https://github.com/user-attachments/assets/9b03e703-aa94-4c55-a8eb-55a5c463829c" />

<img width="1918" height="1021" alt="image" src="https://github.com/user-attachments/assets/113a66b7-76e2-4264-ae65-d6a12af470c1" />

<img width="1012" height="590" alt="image" src="https://github.com/user-attachments/assets/680d1599-050e-464c-a549-44169ecf855e" />

<img width="887" height="351" alt="image" src="https://github.com/user-attachments/assets/75f9524b-7535-4fa5-b46d-cd17b5277277" />

<img width="913" height="545" alt="image" src="https://github.com/user-attachments/assets/d4aa7365-eec3-4a9c-8065-c1c301abab04" />

<img width="748" height="297" alt="image" src="https://github.com/user-attachments/assets/79474f36-cddc-4193-8db3-4398412cf1b7" />

<img width="856" height="72" alt="image" src="https://github.com/user-attachments/assets/b627d61b-f0de-4814-8f53-1515ada425fc" />

<img width="882" height="313" alt="image" src="https://github.com/user-attachments/assets/b5017e79-cdf7-4743-a9df-76a3bd93911a" />

<img width="702" height="52" alt="image" src="https://github.com/user-attachments/assets/214e9887-ce68-4b6a-ab91-a660746013e2" />

<img width="687" height="489" alt="image" src="https://github.com/user-attachments/assets/540f87ca-e594-4b22-a950-552d92674108" />

<img width="805" height="271" alt="image" src="https://github.com/user-attachments/assets/3271d40c-3dea-4e4f-91c9-2462749eee35" />

<img width="898" height="314" alt="image" src="https://github.com/user-attachments/assets/62e97064-b521-4b49-a474-2edb81dd429d" />

<img width="640" height="247" alt="image" src="https://github.com/user-attachments/assets/898fbee6-fe2e-4ed5-8a74-3e2b55bcd01e" />

<img width="393" height="27" alt="image" src="https://github.com/user-attachments/assets/bb7d3c8e-5a34-471f-8049-da1a43afd9ab" />

<img width="885" height="307" alt="image" src="https://github.com/user-attachments/assets/dcfd82c7-a2de-4691-a87a-a1ed27a02087" />















































