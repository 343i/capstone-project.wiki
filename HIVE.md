# SQOOP: Importing tables to HIVE:

**`Step 1:`** Importing table `completedclient` from MySQL's `bigdata02` database to HIVE:

```bash
sqoop import --connect jdbc:mysql://ip-10-1-1-204.ap-south-1.compute.internal:3306/bigdata02 --username bigdata02 --password SRLab12 --table completedclient --hive-import -m 1 --driver com.mysql.jdbc.Driver
```

**`Step 2:`** Importing table `completedtrans` from MySQL's `bigdata02` database to HIVE:

```bash
sqoop import --connect jdbc:mysql://ip-10-1-1-204.ap-south-1.compute.internal:3306/bigdata02 --username bigdata02 --password SRLab12 --table completedtrans --hive-import -m 1 --driver com.mysql.jdbc.Driver
```
**`Step 3:`** Importing table `luxuryloanportfolio` from MySQL's `bigdata02` database to HIVE:
```bash
sqoop import --connect jdbc:mysql://ip-10-1-1-204.ap-south-1.compute.internal:3306/bigdata02 --username bigdata02 --password SRLab12 --table luxuryloanportfolio --hive-import -m 1 --driver com.mysql.jdbc.Driver
```

# HIVE: performing analysis based on scenarios
