# SQL:(MySQL)
## Scenarios on `luxuryloanportfolio.csv`

**`Step 1:`** create table `luxuryloanportfolio`: in mysql
```mysql
create table luxuryloanportfolio
(
    loan_id                             varchar(100),
    funded_amount                       int,
    funded_date                         date,
    duration_years                      int,
    duration_months                     int,
    10yrs_treasury_index_date_funded    decimal(10,2),
    interest_rate_percent                decimal(10,3),
    interest_rate                        decimal(10,5),
    payments                            decimal(10,2),
    total_past_payment                  int,
    loan_balance                        decimal(10,2),
    property_value                      int,
    purpose                             varchar(100),
    firstname                           varchar(100),
    middlename                          varchar(100),
    lastname                            varchar(100),
    social                              varchar(100),
    phone                               varchar(100),
    title                               varchar(100),
    employement_length                  int,
    building_class_category             varchar(100),
    tax_class_at_present                varchar(100),
    building_class_at_present           varchar(100),
    address1                            varchar(100),
    address2                            int,
    zipcode                             int,
    city                                varchar(100),
    state                               varchar(100),
    totalunits                          int,
    land_square_feet                    int,
    gross_square_feet                   int,
    tax_class_at_time_of_sale           int
);
```
**`Step 2:`** insert the `LuxuryLoanPortfolio.csv` fields into table `luxuryloanportfolio`:
 ```mysql
 load data local infile '~/local_capstone_project/LuxuryLoanPortfolio.csv' into table luxuryloanportfolio columns terminated by ',' optionally enclosed by '"' lines terminated by '\n' IGNORE 1 ROWS;
 ```

### Scenario 1: Highest Interest rate by loan id wise and only for home Loan.
**`MySQL query:`**
```mysql
select loan_id,interest_rate_percent,purpose from luxuryloanportfolio
where purpose='home' order by interest_rate_percent desc limit 1;
```
 **`output:`**
```mysql
+-----------+-----------------------+---------+
| loan_id   | interest_rate_percent | purpose |
+-----------+-----------------------+---------+
| LL0001586 |                 4.828 | home    |
+-----------+-----------------------+---------+
1 row in set (0.01 sec)
```

### Scenario 2: What is loan amount property wise and the purpose of Loan.
**`MySQL query:`**
```mysql
select funded_amount,property_value,
purpose from luxuryloanportfolio limit 10;
```
 **`output:`**
```mysql
+---------------+----------------+---------+
| funded_amount | property_value | purpose |
+---------------+----------------+---------+
|        790000 |         930250 | boat    |
|       1720000 |        1995250 | boat    |
|       3720000 |        3881700 | boat    |
|       1079000 |        1402450 | boat    |
|       2028000 |        2216500 | boat    |
|        612000 |         711850 | boat    |
|        630000 |         667750 | boat    |
|        795000 |         895850 | boat    |
|       2004000 |        2068050 | boat    |
|       4752000 |        4937150 | boat    |
+---------------+----------------+---------+
10 rows in set (0.00 sec)
```
### Scenario 3: What is the type of loan customers take Highly?
**`MySQL query:`**
```mysql
select purpose,count(purpose) as
loan_count from luxuryloanportfolio
group by purpose
order by loan_count desc limit 1;
```
 **`output:`**
```mysql
+---------------------+------------+
| purpose             | loan_count |
+---------------------+------------+
| investment property |        536 |
+---------------------+------------+
1 row in set (0.01 sec)
```
### Scenario 4: Highest interest rate by home loan with loan balance
**`MySQL query:`**
```mysql
select interest_rate,loan_balance
from luxuryloanportfolio where purpose='home'
order by interest_rate desc limit 1;
```
 **`output:`**
```mysql
+---------------+--------------+
| interest_rate | loan_balance |
+---------------+--------------+
|       0.04828 |   1678473.21 |
+---------------+--------------+
1 row in set (0.00 sec)
```
### Scenario 5: Highest interest rate by home loan with loan balance
**`MySQL query:`**
```mysql
select firstname,lastname,interest_rate_percent
from luxuryloanportfolio where interest_rate_percent>5;                              
```
 **`output:`**
```mysql
Empty set (0.01 sec)
```

## Scenarios on `completedtrans.csv`
**`Step 1:`** create table `completedtrans`: in mysql
```mysql
create table completedtrans
(
    id                  int,
    trans_id            varchar(100),
    account_id          varchar(100),
    type                varchar(100),
    operation           varchar(100),
    amount              int,
    balance             int,
    k_symbol            varchar(100),
    bank                varchar(100),
    account             varchar(100),
    year                int,
    month               int,
    day                 int,
    fulldate            date,
    fulltime            varchar(100),
    fulldatewithtime    varchar(100)
);
```
**`Step 2:`** insert the `completedtrans.csv` fields into table `completedtrans`:
 ```mysql
load data local infile '~/local_capstone_project/completedtrans.csv' into table completedtrans columns terminated by ',' optionally enclosed by '"' lines terminated by '\n' IGNORE 1 ROWS;
```

### Scenario 6: Total number of transaction id and account id by date wise, by month wise, by year wise
**`MySQL query for DAY:`**
```mysql
select day,count(trans_id) as transactions,
count(account_id) as accounts
from completedtrans group by day;
```
 **`output for DAY:`**
```mysql
+------+--------------+----------+
| day  | transactions | accounts |
+------+--------------+----------+
|    1 |        11560 |    11560 |
|    2 |        12039 |    12039 |
|    3 |        11761 |    11761 |
|    4 |        11952 |    11952 |
|    5 |        47250 |    47250 |
|    6 |        46226 |    46226 |
|    7 |        45022 |    45022 |
|    8 |        45188 |    45188 |
|    9 |        45358 |    45358 |
|   10 |        43929 |    43929 |
|   11 |        44884 |    44884 |
|   12 |        60723 |    60723 |
|   13 |        47420 |    47420 |
|   14 |        48006 |    48006 |
|   15 |        13088 |    13088 |
|   16 |        13070 |    13070 |
|   17 |        13185 |    13185 |
|   18 |        14816 |    14816 |
|   19 |        11779 |    11779 |
|   20 |        11790 |    11790 |
|   21 |        11476 |    11476 |
|   22 |        11406 |    11406 |
|   23 |        11348 |    11348 |
|   24 |        11237 |    11237 |
|   25 |        11244 |    11244 |
|   26 |        11202 |    11202 |
|   27 |        11160 |    11160 |
|   28 |        32458 |    32458 |                                                                                                          
|   29 |        15162 |    15162 |                                                                                                          
|   30 |       128499 |   128499 |                                                                                                          
|   31 |       202082 |   202082 |                                                                                                          
+------+--------------+----------+                                                                                                          
31 rows in set (1.61 sec)
```

**`MySQL query for MONTH:`**
```mysql
select month,count(trans_id) as transactions,
count(account_id) as accounts 
from completedtrans group by month;
```
 **`output for YEAR:`**
```mysql
+-------+--------------+----------+
| month | transactions | accounts |
+-------+--------------+----------+
|     1 |       122214 |   122214 |
|     2 |        70382 |    70382 |
|     3 |        75364 |    75364 |
|     4 |        76954 |    76954 |
|     5 |        79931 |    79931 |
|     6 |        88276 |    88276 |
|     7 |        83791 |    83791 |
|     8 |        86204 |    86204 |
|     9 |        87955 |    87955 |
|    10 |        90839 |    90839 |
|    11 |        91890 |    91890 |
|    12 |       102520 |   102520 |
+-------+--------------+----------+
12 rows in set (1.52 sec)
```

**`MySQL query for YEAR:`**
```mysql
select year,count(trans_id) as transactions,
count(account_id) as accounts 
from completedtrans group by year;
```
 **`output for YEAR:`**
```mysql
+------+--------------+----------+
| year | transactions | accounts |
+------+--------------+----------+
| 2013 |        28205 |    28205 |
| 2014 |        91628 |    91628 |
| 2015 |       133022 |   133022 |
| 2016 |       196779 |   196779 |
| 2017 |       284409 |   284409 |
| 2018 |       322277 |   322277 |
+------+--------------+----------+
6 rows in set (1.88 sec)
```

### Scenario 7: Which is created highly (transaction’s Id or Account Id’s)
**`MySQL query:`**
```mysql
select count(trans_id) as transactions,
count(account_id) as accounts
from completedtrans;
```
 **`output:`**
```mysql
+--------------+----------+
| transactions | accounts |
+--------------+----------+
|      1056320 |  1056320 |
+--------------+----------+
1 row in set (1.33 sec)
```

## Scenarios on `completedclient.csv`
**`Step 1:`** create table `completedclient`: in mysql
```mysql
create table completedclient
(
    client_id     varchar(100),
    sex           varchar(100),
    fulldate      date,
    day           int,
    month         int,
    year          int,
    age           int,
    social        varchar(100),
    firstname     varchar(100),
    middlename    varchar(100),
    lastname      varchar(100),
    phone         varchar(100),
    email         varchar(100),
    address_1     varchar(100),
    address_2     varchar(100),
    city          varchar(100),
    state         varchar(100),
    zipcode       int,
    district_id   int
);
```
**`Step 2:`** insert the `completedclient.csv` fields into table `completedclient`:
```mysql
load data local infile '~/local_capstone_project/completedclient.csv' into table completedclient columns terminated by ',' optionally enclosed by '"' lines terminated by '\n' IGNORE 1 ROWS;
```

### Scenario 8: List all client id’s (gender) and age wise (>45)
**`MySQL query:`**
```mysql
select client_id,sex,age 
from completedclient where age>45
limit 10;
```
 **`output:`**
```mysql
+-----------+--------+------+
| client_id | sex    | age  |
+-----------+--------+------+
| C00000002 | Male   |   54 |
| C00000003 | Female |   59 |
| C00000006 | Male   |   80 |
| C00000007 | Male   |   71 |
| C00000008 | Female |   61 |
| C00000009 | Male   |   64 |
| C00000010 | Male   |   56 |
| C00000011 | Female |   49 |
| C00000014 | Female |   57 |
| C00000015 | Female |   81 |
+-----------+--------+------+
10 rows in set (0.00 sec)
```

### Scenario 9: Check if year wise more female or male accounts are created. 
**`MySQL query:`**
```mysql
select year,
count(case when(sex)='Male'then 1 end)as Male,
count(case when(sex)='Female'then 1 end) as Female 
from completedclient group by year;
```
 **`output:`**
```mysql
+------+------+--------+
| year | Male | Female |
+------+------+--------+
| 1946 |   18 |     18 |                                                                                                                    
| 1947 |   19 |     31 |                                                                                                                    
| 1948 |   26 |     30 |                                                                                                                    
| 1949 |   17 |     24 |                                                                                                                    
| 1950 |   28 |     26 |                                                                                                                    
| 1951 |   32 |     24 |                                                                                                                    
| 1952 |   27 |     25 |                                                                                                                    
| 1953 |   27 |     28 |                                                                                                                    
| 1954 |   27 |     30 |                                                                                                                    
| 1955 |   52 |     17 |                                                                                                                    
+------+------+--------+                                                                                                                    
10 rows in set (0.01 sec)
```