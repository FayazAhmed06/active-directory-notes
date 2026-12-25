# Active Directory Notes

Practical Active Directory Domain Services (AD DS) notes by **FayazTheSysAdmin** — from real administration and troubleshooting work.

## Topics
- What is Active Directory & Domain Controller
- Forest, Tree, Domain, OU, Objects (User, Computer, Group, Contact, Printer)
- Schema, Global Catalog, Partitions
- Group Policy & LSDOU order (Local → Site → Domain → OU)
- Account lockout troubleshooting
- Domain join & DNS dependency
- Password policies, fine-grained policies
- Replication basics & `repadmin` checks

## Useful Commands
```powershell
Get-ADUser -Identity <username> -Properties LockedOut, LastLogonDate
Unlock-ADAccount -Identity <username>
Get-ADComputer -Filter * | Select-Object Name, Enabled
repadmin /replsummary
dcdiag /v
gpresult /r
gpupdate /force
```

## Rule
Never test policy changes directly on production OU. Use a test OU, document the change, and keep a rollback plan.

Follow daily IT lessons: https://youtube.com/@fayazthesysadmin
