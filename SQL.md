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
select loan_id,interest_rate_percent,purpose from luxuryloanportfolio where purpose='home' order by interest_rate_percent desc limit 1;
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
select funded_amount,property_value,purpose from luxuryloanportfolio limit 10;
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
select purpose,count(purpose) as loan_count from luxuryloanportfolio group by purpose order by loan_count desc limit 1;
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
select interest_rate,loan_balance from luxuryloanportfolio where purpose='home' order by interest_rate desc limit 1;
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
select firstname,lastname,interest_rate_percent from luxuryloanportfolio where interest_rate_percent>5;                              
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
**`Step 2:`** insert the `LuxuryLoanPortfolio.csv` fields into table `luxuryloanportfolio`:
 ```mysql
load data local infile '~/local_capstone_project/completedtrans.csv' into table completedtrans columns terminated by ',' optionally enclosed by '"' lines terminated by '\n' IGNORE 1 ROWS;
```

### Scenario 6: Total number of transaction id and account id by date wise, by month wise, by year wise
**`MySQL query:`**
```mysql
select day,count(trans_id) as transactions,count(account_id) as accounts from completedtrans group by day;
```
 **`output:`**
```mysql
Empty set (0.01 sec)
```