- create table in HBASE:
```
create 'hbase_luxuryloan_portfolio', 'first', 'second', 'third','fourht'
```

- import data in HBASE:
```
hbase org.apache.hadoop.hbase.mapreduce.ImportTsv -Dimporttsv.separator=',' -Dimporttsv.columns=HBASE_ROW_KEY,first:loan_id,first:funded_amount,first:funded_date,first:duration_years,first:duration_months,first:10yrs_treasury_index_date_funded,first:intrest_rate_percent,first:intrest_rate,second:payments,second:toatl_past_payment,second:loan_balance,second:property_value,second:purpose,second:firstname,second:middlename,second:lastname,third:social,third:phone,third:title,third:employement_length,third:building_class_category,third:tax_class_at_present,third:building_class_at_present,third:address1,fourht:address2,fourht:zipcode,fourht:city,fourht:state,fourht:totalunits,fourht:land_square_feet,fourht:gross_square_feet,fourht:tax_class_at_time_of_sale table1 /user/bigdata02/a_backup/LuxuryLoanPortfolio.csv 
```

-scan the table `hbase_luxuryloanportfolio`:
```
scan 'hbase_luxuryloanportfolio`
```

- output:
```
```