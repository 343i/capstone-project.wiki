# SQOOP: Importing tables to HIVE:

**`Step 1:`** Importing table `completedclient` from MySQL's `bigdata02` database to HIVE:

```bash
sqoop import --connect
jdbc:mysql://ip-10-1-1-204.ap-south-1.compute.internal:3306/bigdata02
--username bigdata02 --password SRLab12
--table completedclient --hive-import -m 1
--driver com.mysql.jdbc.Driver
```

**`Step 2:`** Importing table `completedtrans` from MySQL's `bigdata02` database to HIVE:

```bash
sqoop import --connect
jdbc:mysql://ip-10-1-1-204.ap-south-1.compute.internal:3306/bigdata02
--username bigdata02 --password SRLab12
--table completedtrans --hive-import -m 1
--driver com.mysql.jdbc.Driver
```
**`Step 3:`** Importing table `luxuryloanportfolio` from MySQL's `bigdata02` database to HIVE:
```bash
sqoop import --connect
jdbc:mysql://ip-10-1-1-204.ap-south-1.compute.internal:3306/bigdata02
--username bigdata02 --password SRLab12
--table luxuryloanportfolio --hive-import -m 1 
--driver com.mysql.jdbc.Driver
```

# HIVE: performing analysis based on scenarios
**`Step 1:`** Enable headers in HIVE during output:
```
set hive.cli.print.header=true;
```

### Scenario 1: Highest Interest rate by loan id wise and only for home Loan.
**`HIVE query:`**
```mysql
select loan_id,interest_rate_percent,purpose
from luxuryloanportfolio where purpose='home'
order by interest_rate_percent desc;
```
 **`output:`**
```hive
loan_id interest_rate_percent   purpose
LL0001586       4.828   home
Time taken: 29.977 seconds, Fetched: 1 row(s)
```
**`HIVE query to store output in internal table:`**
```mysql
create table sceanrio1_internal as
select loan_id,interest_rate_percent,purpose
from luxuryloanportfolio where purpose='home'
order by interest_rate_percent desc limit 1;
```
**`HIVE query to create an external table:`**
```mysql
create external table scenario1_external(loan_id
int,interest_rate_percent decimal,purpose string)
row format delimited fields terminated by ','
location '/user/hive/warehouse/scenario1_internal/
scenario1_external.txt';
```
**`HIVE query to insert overwrite contents of internal table in external table:`**
```mysql
insert overwrite table scenario1_external
select * from scenario1_internal;
```

### Scenario 2: What is loan amount property wise and the purpose of Loan.
**`HIVE query:`**
```mysql
select funded_amount,property_value,purpose from luxuryloanportfolio limit 10;
```
 **`output:`**
```hive
OK
funded_amount   property_value  purpose
790000  930250  boat
1720000 1995250 boat
3720000 3881700 boat
1079000 1402450 boat
2028000 2216500 boat
612000  711850  boat
630000  667750  boat
795000  895850  boat
2004000 2068050 boat
4752000 4937150 boat
Time taken: 0.108 seconds, Fetched: 10 row(s)
```
**`HIVE query to store output in internal table:`**
```mysql
create table sceanrio2_internal as
select funded_amount,property_value,purpose
from luxuryloanportfolio limit 10;
;
```
**`HIVE query to create an external table:`**
```mysql
create external table scenario2_external(funded_amount int,property_value int,purpose string)
row format delimited fields terminated by ','
location '/user/hive/warehouse/scenario2_internal/scenario2_external.txt';
```
**`HIVE query to insert overwrite contents of internal table in external table:`**
```mysql
insert overwrite table scenario2_external
select * from scenario2_internal;
```

### Scenario 3: What is the type of loan customers take Highly?
**`HIVE query:`**
```mysql
select purpose,count(purpose) as loan_count from luxuryloanportfolio group by purpose order by loan_count desc limit 1;
```
 **`output:`**
```hive
OK                                                                                                                                          
purpose loan_count                                                                                                                          
investment property     536                                                                                                                 
Time taken: 52.328 seconds, Fetched: 1 row(s)
```
**`HIVE query to store output in internal table:`**
```mysql
create table sceanrio3_internal as select purpose,count(purpose) as loan_count from luxuryloanportfolio group by purpose order by loan_count desc limit 1;
;
;
```
**`HIVE query to create an external table:`**
```mysql
create external table scenario3_external(purpose string,loan_count int) row format delimited fields terminated by ',' location '/user/hive/warehouse/scenario3_internal/scenario3_external.txt';
```
**`HIVE query to insert overwrite contents of internal table in external table:`**
```mysql
insert overwrite table scenario3_external select * from scenario3_internal;
```

### Scenario 4: Highest interest rate by home loan with loan balance
**`HIVE query:`**
```mysql
select interest_rate,loan_balance from luxuryloanportfolio where purpose='home' order by interest_rate desc limit 1;
```
 **`output:`**
```hive
OK                                                                                                                                          
interest_rate   loan_balance                                                                                                                
0.04828   1678473.21                                                                                                                          
Time taken: 27.872 seconds, Fetched: 1 row(s)
```
**`HIVE query to store output in internal table:`**
```mysql
create table sceanrio4_internal as select interest_rate,loan_balance from luxuryloanportfolio where purpose='home' order by interest_rate desc limit 1;
```
**`HIVE query to create an external table:`**
```mysql
create external table scenario4_external(interest_rate double,loan_balance double) row format delimited fields terminated by ',' location '/user/hive/warehouse/scenario4_internal/scenario4_external.txt';
```
**`HIVE query to insert overwrite contents of internal table in external table:`**
```mysql
insert overwrite table scenario4_external select * from scenario4_internal;
```

### Scenario 5: Retrieve Customer details (first name, last name) who has taken high interest rate ( >5%)
**`HIVE query:`**
```mysql
select firstname,lastname,interest_rate_percent from luxuryloanportfolio where interest_rate_percent>5;                              
```
 **`output:`**
```hive
OK                                                                                                                                          
firstname       lastname        interest_rate_percent                                                                                       
Time taken: 20.172 seconds
```
### Scenario 6: Total number of transaction id and account id by date wise, by month wise, by year wise
**`HIVE query:`**
```mysql
select day,count(trans_id) as transactions,count(account_id) as accounts from completedtrans group by day;
select month,count(trans_id) as transactions,count(account_id) as accounts from completedtrans group by month;
select year,count(trans_id) as transactions,count(account_id) as accounts from completedtrans group by year;
```
 **`output:`**
```hive
OK                                                                                                                                          
year    transactions    accounts                                                                                                            
2013    28205   28205                                                                                                                       
2016    196779  196779                                                                                                                      
2014    91628   91628                                                                                                                       
2017    284409  284409                                                                                                                      
2015    133022  133022                                                                                                                      
2018    322277  322277                                                                                                                      
Time taken: 36.891 seconds, Fetched: 6 row(s)
```
**`HIVE query to store output in internal table:`**
```mysql
create table sceanrio6a_internal as select day,count(trans_id) as transactions,count(account_id) as accounts from completedtrans group by day;
create table scenario6b_internal as select month,count(trans_id) as transactions,count(account_id) as accounts from completedtrans group by month;
create table scenario6c_internal as select year,count(trans_id) as transactions,count(account_id) as accounts from completedtrans group by year;
```
**`HIVE query to create an external table:`**
```mysql
create external table scenario6a_external(day int,transcations bigint,account bigint) row format delimited fields terminated by ',' location '/user/hive/warehouse/scenario6a_internal/scenario6a_external.txt';
create external table scenario6b_external(month int,transcations bigint,account bigint) row format delimited fields terminated by ',' location '/user/hive/warehouse/scenario6b_internal/scenario6b_external.txt';
create external table scenario6c_external(year int,transcations bigint,account bigint) row format delimited fields terminated by ',' location '/user/hive/warehouse/scenario6c_internal/scenario6c_external.txt';
```
**`HIVE query to insert overwrite contents of internal table in external table:`**
```mysql
insert overwrite table scenario6a_external select * from scenario6a_internal;
insert overwrite table scenario6b_external select * from scenario6b_internal;
insert overwrite table scenario6c_external select * from scenario6c_internal;
```

### Scenario 7: Which is created highly (transaction’s Id or Account Id’s)
**`HIVE query:`**
```mysql
select count(trans_id) as transactions,count(account_id) as accounts from completedtrans;
```
 **`output:`**
```hive
OK                                                                                                                                          
transactions    accounts                                                                                                                    
1056320 1056320                                                                                                                             
Time taken: 29.514 seconds, Fetched: 1 row(s)
```
**`HIVE query to store output in internal table:`**
```mysql
create table sceanrio7_internal as select count(trans_id) as transactions,count(account_id) as accounts from completedtrans;
```
**`HIVE query to create an external table:`**
```mysql
create external table scenario7_external(transcations bigint,accounts bigint) row format delimited fields terminated by ',' location '/user/hive/warehouse/scenario7_internal/scenario7_external.txt';
```
**`HIVE query to insert overwrite contents of internal table in external table:`**
```mysql
insert overwrite table scenario7_external select * from sceanrio7_internal;
```

### Scenario 8: List all client id’s (gender) and age wise (>45)
**`HIVE query:`**
```mysql
select client_id,sex,age from completedclient where age>45 limit 10;
```
 **`output:`**
```hive
OK                                                                                                                                          
client_id       sex     age                                                                                                                 
C00000002       Male    54                                                                                                                  
C00000003       Female  59                                                                                                                  
C00000006       Male    80                                                                                                                  
C00000007       Male    71                                                                                                                  
C00000008       Female  61                                                                                                                  
C00000009       Male    64                                                                                                                  
C00000010       Male    56                                                                                                                  
C00000011       Female  49                                                                                                                  
C00000014       Female  57                                                                                                                  
C00000015       Female  81                                                                                                                  
Time taken: 20.345 seconds, Fetched: 10 row(s)
```
**`HIVE query to store output in internal table:`**
```mysql
create table scenario8_internal as select client_id,sex,age from completedclient where age>45 limit 10;

```
**`HIVE query to create an external table:`**
```mysql
create external table scenario8_external(client_id string,sex string,age int) row format delimited fields terminated by ',' location '/user/hive/warehouse/scenario8_internal/scenario8_external.txt';
```
**`HIVE query to insert overwrite contents of internal table in external table:`**
```mysql
insert overwrite table scenario8_external select * from scenario8_internal;
```

## Partitioning:

 ```mysql
 create table hive_luxuryloanportfolio
 (
     loan_id                                 string,
     funded_amount                           int,
     funded_date                             string,
     duration_years                          int,
     duration_months                         int,
     10yrs_treasury_index_date_funded        double,
     interest_rate_percent                    double,
     interest_rate                            double,
     payments                                double,
     total_past_payment                      int,
     loan_balance                            double,
     property_value                          int,
     purpose                                 string,
     firstname                               string,
     middlename                              string,
     lastname                                string,
     social                                  string,
     phone                                   string,
     title                                   string,
     employement_length                      int,
     building_class_category                 string,
     tax_class_at_present                    string,
     building_class_at_present               string,
     address1                                string,
     address2                                int,
     zipcode                                 int,
     city                                    string,
     state                                   string,
     totalunits                              int,
     land_square_feet                        int,
     gross_square_feet                       int,
     tax_class_at_time_of_sale               int
 )row format delimited fields terminated by ',';
 ```

 ```mysql
 load data inpath 'hdfs_capstone_project/luxuryloanportfolio.csv' into table hive_luxuryloanportfolio;
 ```
## Partitioning:

 ```
 set hive.exec.dynamic.partition=true;
 set hive.exec.dynamic.partition.mode=nonstrict;
 ```

 ```mysql
 create table hive_luxuryloanportfolio_partition
 (
     loan_id                                 string,
     funded_amount                           int,
     interest_rate_percent                    double,
     interest_rate                            double,
     loan_balance                            double,
     property_value                          int,
     firstname                               string,
     lastname                                string
 ) partitioned by (purpose string)
row format delimited fields
terminated by ',' ;
 ```

 ```mysql
insert overwrite table
hive_luxuryloanportfolio_partition
partition(purpose) select loan_id,funded_amount,
interest_rate_percent,interest_rate,
loan_balance,property_value,
firstname,lastname,purpose
from hive_luxuryloanportfolio limit 25;
 ```

### Scenario 1: Highest Interest rate by loan id wise and only for home Loan.
**`HIVE query:`**
```mysql
select loan_id,interest_rate_percent,purpose
from hive_luxuryloanportfolio_partition
where purpose='home' order by interest_rate_percent desc;
```
 **`output:`**
```hive
loan_id interest_rate_percent   purpose
LL0001586       4.828   home
Time taken: 19.437 seconds, Fetched: 1 row(s)
```

## Buckets:
```mysql
 create table hive_luxuryloanportfolio_bucket
 (
     loan_id                                 string,
     funded_amount                           int,
     interest_rate_percent                    double,
     interest_rate                            double,
     loan_balance                            double,
     property_value                          int,
     firstname                               string,
     lastname                                string,
     purpose                                 string
 ) clustered by (purpose) into 3 buckets
row format delimited fields terminated by ',' ;
 ```

 ```mysql
 insert overwrite table hive_luxuryloanportfolio_bucket
select loan_id,funded_amount,interest_rate_percent,
interest_rate,loan_balance,property_value,
firstname,lastname,purpose
from hive_luxuryloanportfolio;
 ```

 ```
 set hive.enforce.bucketing=true
 ```

 ```mysql
 select loan_id,interest_rate_percent,purpose from
hive_luxuryloanportfolio_bucket
tablesample (bucket 2 out of 3
on purpose where purpose='home')
order by interest_rate_percent desc;
 ```

**`output:`**
```hive
loan_id interest_rate_percent   purpose
LL0001586       4.828   home
Time taken: 29.437 seconds, Fetched: 1 row(s)
```