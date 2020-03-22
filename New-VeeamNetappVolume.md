
[![Watch the video](https://i9.ytimg.com/vi/DqhFFcPmQQ8/mq1.jpg?sqp=CKms3_MF&rs=AOn4CLD2IhXbkhtxS79SJwjDV7THPIoERA)](https://www.youtube.com/watch?v=DqhFFcPmQQ8)


Create a new NetApp NFS Volume and add the Export as NFS Server to Veeam.

```PowerShell
New-VeeamNetappVolume -NFS -IP 10.0.2.16 -ExportPolicyName veeam -VolName vol_nfs_01 -VolSize 1 `
-VeeamCacheRepo 'Default Backup Repository' -NetAppAggregate aggr1_data01 -NetAppVserver svm_veeam_nfs `
-NetAppInterface svm_veeam_nfs_nfs_lif1 -NetAppSnapshotPolicy default
```

Create a new NetApp NFS Volume, add the Export as NFS Server to Veeam and create a new Backup Job for the root.

```PowerShell
New-VeeamNetappVolume -NFS -IP 10.0.2.16 -ExportPolicyName veeam -VolName vol_nfs_01 -VolSize 1 `
-CreateBackupJob -VeeamBackupRepo 'Default Backup Repository' `
-VeeamCacheRepo 'Default Backup Repository' -NetAppAggregate aggr1_data01 -NetAppVserver svm_veeam_nfs `
-NetAppInterface svm_veeam_nfs_nfs_lif1 -NetAppSnapshotPolicy default
```