# Resizing Block Volumes (OCI)

In Oracle Cloud Infrastructure, block volumes can be resized to increase storage capacity without recreating the volume or losing data.

This feature allows you to: 

- Expand storage as your data grows

- Avoid downtime in most cases

- Dynamically scale your infrastructure

👉 After resizing the block volume in OCI, you must also extend the partition/LVM and file system at the OS level to use the additional space.