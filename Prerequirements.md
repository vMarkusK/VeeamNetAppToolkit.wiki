## PowerShell Modules / SnapIns

### NetApp

* NetApp DataONTAP PowerShell Module

```PowerShell
Import-Module DataONTAP
Connect-NcController 10.0.2.11
```

### Veeam

* Veeam PowerShell SnapIn

```PowerShell
Add-PSSnapin VeeamPSSnapin
Connect-VBRServer -Server localhost
```