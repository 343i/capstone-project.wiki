## HBASE:

- **`create table in HBASE:`**
```
create 'hbase_luxuryloan_portfolio', 'first', 'second', 'third','fourht'
```

- **`import data in HBASE table`:**
```
hbase org.apache.hadoop.hbase.mapreduce.ImportTsv -
Dimporttsv.separator=','
Dimporttsv.columns=HBASE_ROW_KEY,
first:loan_id,first:funded_amount,first:funded_date,
first:duration_years,first:duration_months,
first:10yrs_treasury_index_date_funded,
first:intrest_rate_percent,first:intrest_rate,
second:payments,second:toatl_past_payment
second:loan_balance,second:property_value,
second:purpose,second:firstname,second:middlename,
second:lastname,third:social,third:phone,
third:title,third:employement_length,
third:building_class_category,third:tax_class_at_present,
third:building_class_at_present,third:address1,
fourht:address2,fourht:zipcode,fourht:city,fourht:state
,fourht:totalunits,fourht:land_square_feet,
fourht:gross_square_feet,fourht:tax_class_at_time_of_sale
hbase_luxuryloan_portfolio /user/bigdata02/a_backup/LuxuryLoanPortfolio.csv 
```

-scan the table `hbase_luxuryloanportfolio`:
```
scan 'hbase_luxuryloanportfolio`
```

- output:
```truncated
LL0000262                           column=fourht:state, timestamp=1665677052247, value=1                                                  
 LL0000262                           column=fourht:totalunits, timestamp=1665677052247, value=0                                             
 LL0000262                           column=fourht:zipcode, timestamp=1665677052247, value=New York City                                    
 LL0000262                           column=second:firstname, timestamp=1665677052247, value=Janelle                                        
 LL0000262                           column=second:lastname, timestamp=1665677052247, value=376-21-4463                                     
 LL0000262                           column=second:loan_balance, timestamp=1665677052247, value=1414950.00                                  
 LL0000262                           column=second:middlename, timestamp=1665677052247, value=Hines                                         
 LL0000262                           column=second:payments, timestamp=1665677052247, value=87                                              
 LL0000262                           column=second:property_value, timestamp=1665677052247, value=commerical property                       
 LL0000262                           column=second:purpose, timestamp=1665677052247, value=Emely                                            
 LL0000262                           column=second:toatl_past_payment, timestamp=1665677052247, value=750576.31                             
 LL0000262                           column=third:address1, timestamp=1665677052247, value=3                                                
 LL0000262                           column=third:building_class_at_present, timestamp=1665677052247, value=2530 EAST 17TH   STREET         
 LL0000262                           column=third:building_class_category, timestamp=1665677052247, value=1C                                
 LL0000262                           column=third:employement_length, timestamp=1665677052247, value=04 TAX CLASS 1 CONDOS                  

 LL0000262                           column=third:phone, timestamp=1665677052247, value=Owner                                               
 LL0000262                           column=third:social, timestamp=1665677052247, value=495-837-4609                                       
 LL0000262                           column=third:tax_class_at_present, timestamp=1665677052247, value=R6                                   
 LL0000262                           column=third:title, timestamp=1665677052247, value=9                                                   
 LL0000263                           column=first:10yrs_treasury_index_date_funded, timestamp=1665677052247, value=4.278                    
 LL0000263                           column=first:duration_months, timestamp=1665677052247, value=2.68                                      
 LL0000263                           column=first:duration_years, timestamp=1665677052247, value=360                                        
 LL0000263                           column=first:funded_amount, timestamp=1665677052247, value=2013-10-09                                  
 LL0000263                           column=first:funded_date, timestamp=1665677052247, value=30                                            
 LL0000263                           column=first:intrest_rate, timestamp=1665677052247, value=8933.81                                      
 LL0000263                           column=first:intrest_rate_percent, timestamp=1665677052247, value=0.04278                              
 LL0000263                           column=first:loan_id, timestamp=1665677052247, value=1810000.00                                        
 LL0000263                           column=fourht:address2, timestamp=1665677052247, value=10033                                           
 LL0000263                           column=fourht:city, timestamp=1665677052247, value=NY                                                  
 LL0000263                           column=fourht:gross_square_feet, timestamp=1665677052247, value=4                                      
 LL0000263                           column=fourht:land_square_feet, timestamp=1665677052247, value= -                                      
 LL0000263                           column=fourht:state, timestamp=1665677052247, value=1                                                  
 LL0000263                           column=fourht:totalunits, timestamp=1665677052247, value= -                                            
 LL0000263                           column=fourht:zipcode, timestamp=1665677052247, value=New York City                                    
 LL0000263                           column=second:firstname, timestamp=1665677052247, value=Gage                                           
 LL0000263                           column=second:lastname, timestamp=1665677052247, value=918-35-9604                                     
 LL0000263                           column=second:loan_balance, timestamp=1665677052247, value=2043750.00                                  
 LL0000263                           column=second:middlename, timestamp=1665677052247, value=Montgomery                                    
 LL0000263                           column=second:payments, timestamp=1665677052247, value=74                                              
 LL0000263                           column=second:property_value, timestamp=1665677052247, value=investment property                       
 LL0000263                           column=second:purpose, timestamp=1665677052247, value=Kameron                                          
 LL0000263                           column=second:toatl_past_payment, timestamp=1665677052247, value=1148898.31                            
 LL0000263                           column=third:address1, timestamp=1665677052247, value=10C                                              
 LL0000263                           column=third:building_class_at_present, timestamp=1665677052247, value=39TH   AVENUE                   
 LL0000263                           column=third:building_class_category, timestamp=1665677052247, value=4                                 
 LL0000263                           column=third:employement_length, timestamp=1665677052247, value=43 CONDO OFFICE BUILDINGS              

 LL0000263                           column=third:phone, timestamp=1665677052247, value=Tax Director                                        
 LL0000263                           column=third:social, timestamp=1665677052247, value=682-138-0812                                       
 LL0000263                           column=third:tax_class_at_present, timestamp=1665677052247, value=RB                                   
 LL0000263                           column=third:title, timestamp=1665677052247, value=18                                                  
 LL0000264                           column=first:10yrs_treasury_index_date_funded, timestamp=1665677052247, value=3.399                    
 LL0000264                           column=first:duration_months, timestamp=1665677052247, value=1.8                                       
 LL0000264                           column=first:duration_years, timestamp=1665677052247, value=360                                        
 LL0000264                           column=first:funded_amount, timestamp=1665677052247, value=2019-09-18                                  
 LL0000264                           column=first:funded_date, timestamp=1665677052247, value=30                                            
 LL0000264                           column=first:intrest_rate, timestamp=1665677052247, value=6739.23                                      
 LL0000264                           column=first:intrest_rate_percent, timestamp=1665677052247, value=0.03398                              
 LL0000264                           column=first:loan_id, timestamp=1665677052247, value=1520000.00                                        
 LL0000264                           column=fourht:address2, timestamp=1665677052247, value=10109                                           
 LL0000264                           column=fourht:city, timestamp=1665677052247, value=NY                                                  
 LL0000264                           column=fourht:gross_square_feet, timestamp=1665677052247, value=1                                      
 LL0000264                           column=fourht:land_square_feet, timestamp=1665677052247, value=0                                       
 LL0000264                           column=fourht:state, timestamp=1665677052247, value=1                                                  
 LL0000264                           column=fourht:totalunits, timestamp=1665677052247, value=0                                             
 LL0000264                           column=fourht:zipcode, timestamp=1665677052247, value=New York City                                    
 LL0000264                           column=second:firstname, timestamp=1665677052247, value=Addilyn                                        
 LL0000264                           column=second:lastname, timestamp=1665677052247, value=564-88-9724                                     
 LL0000264                           column=second:loan_balance, timestamp=1665677052247, value=1585250.00                                  
 LL0000264                           column=second:middlename, timestamp=1665677052247, value=Estrada                                       
 LL0000264                           column=second:payments, timestamp=1665677052247, value=3                                               
 LL0000264                           column=second:property_value, timestamp=1665677052247, value=investment property                       
 LL0000264                           column=second:purpose, timestamp=1665677052247, value=Jenna                                            
 LL0000264                           column=second:toatl_past_payment, timestamp=1665677052247, value=1499782.31                            
 LL0000264                           column=third:address1, timestamp=1665677052247, value=2                                                
 LL0000264                           column=third:building_class_at_present, timestamp=1665677052247, value=1548 43RD   STREET              
 LL0000264                           column=third:building_class_category, timestamp=1665677052247, value=1C                                
 LL0000264                           column=third:employement_length, timestamp=1665677052247, value=04 TAX CLASS 1 CONDOS                  

 LL0000264                           column=third:phone, timestamp=1665677052247, value=SVP IT/CIO                                          
 LL0000264                           column=third:social, timestamp=1665677052247, value=658-748-3580                                       
 LL0000264                           column=third:tax_class_at_present, timestamp=1665677052247, value=R6                                   
 LL0000264                           column=third:title, timestamp=1665677052247, value=6                                                   
 LL0000265                           column=first:10yrs_treasury_index_date_funded, timestamp=1665677052247, value=4.694                    
 LL0000265                           column=first:duration_months, timestamp=1665677052247, value=3.1                                       
 LL0000265                           column=first:duration_years, timestamp=1665677052247, value=360                                        
 LL0000265                           column=first:funded_amount, timestamp=1665677052247, value=2018-10-24                                  
 LL0000265                           column=first:funded_date, timestamp=1665677052247, value=30                                            
 LL0000265                           column=first:intrest_rate, timestamp=1665677052247, value=30614.64                                     
 LL0000265                           column=first:intrest_rate_percent, timestamp=1665677052247, value=0.04694                              
 LL0000265                           column=first:loan_id, timestamp=1665677052247, value=5907000.00                                        
 LL0000265                           column=fourht:address2, timestamp=1665677052247, value=10175                                           
 LL0000265                           column=fourht:city, timestamp=1665677052247, value=NY                                                  
 LL0000265                           column=fourht:gross_square_feet, timestamp=1665677052247, value=2                                      
 LL0000265                           column=fourht:land_square_feet, timestamp=1665677052247, value= -                                      
 LL0000265                           column=fourht:state, timestamp=1665677052247, value=1                                                  
 LL0000265                           column=fourht:totalunits, timestamp=1665677052247, value= -                                            
 LL0000265                           column=fourht:zipcode, timestamp=1665677052247, value=New York City                                    
 LL0000265                           column=second:firstname, timestamp=1665677052247, value=Amari                                          
 LL0000265                           column=second:lastname, timestamp=1665677052247, value=451-42-2885                                     
 LL0000265                           column=second:loan_balance, timestamp=1665677052247, value=5988700.00                                  
 LL0000265                           column=second:middlename, timestamp=1665677052247, value=Miranda                                       
 LL0000265                           column=second:payments, timestamp=1665677052247, value=14                                              
 LL0000265                           column=second:property_value, timestamp=1665677052247, value=home                                      
 LL0000265                           column=second:purpose, timestamp=1665677052247, value=Abby                                             
 LL0000265                           column=second:toatl_past_payment, timestamp=1665677052247, value=5478395.09                            
 LL0000265                           column=third:address1, timestamp=1665677052247, value=10                                               
 LL0000265                           column=third:building_class_at_present, timestamp=1665677052247, value=17 EAST 12TH STREET             
 LL0000265                           column=third:building_class_category, timestamp=1665677052247, value=2C                                
 LL0000265                           column=third:employement_length, timestamp=1665677052247, value=15 CONDOS - 2-10 UNIT RESIDENTIAL
```