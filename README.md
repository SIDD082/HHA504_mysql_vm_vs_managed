# HHA504_mysql_vm_vs_managed MySQL Deployment

Cloud Provider and Regions:

Google GCP 
Resources deployed: Google GCP Virtual Machine  

Managed MySql Azure Database for MySQL Flexible Server was deplyed using Region us-central1-a




VM path self-hosted MySql:

Vm creation with region, OS and public IP

![alt text](<screenshots/vm/VM creation.png>)

![alt text](<screenshots/vm/firewall wall rule.png>)

MySql server installed, also changed bind address to 0.0.0.0

![alt text](<screenshots/vm/mysql-server client.png>)

![alt text](<screenshots/vm/changed bind address.png>)

![alt text](<screenshots/shell connection to mysql.png>)

Managed Azure creation: please note multiple deployment failures as only specific regions were available for successful deployment.

![alt text](<screenshots/managed/Azure creation.png>)

![alt text](<screenshots/managed/Screenshot 2025-11-08 175018.png>)

![alt text](screenshots/managed/creation.png)



## Loom demo: https://www.loom.com/share/8aa22dacb8984133a6cc15929e85075a


Python output:

![alt text](<screenshots/vm/python output.png>)

![Env file](<screenshots/vm/.env file.png>)



