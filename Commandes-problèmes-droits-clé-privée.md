```bash
icacls "C:\LIN3\LIN3_TEAM02_BASTION.pem" /remove:g "BUILTIN\Utilisateurs" "BUILTIN\Users" "NT AUTHORITY\Authenticated Users" "Everyone"
icacls "C:\LIN3\LIN3_TEAM02_BASTION.pem" /inheritance:r
icacls "C:\LIN3\LIN3_TEAM02_BASTION.pem" /grant:r "$($env:USERNAME):R"
icacls "C:\LIN3\LIN3_TEAM02_BASTION.pem"
```