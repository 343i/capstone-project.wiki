## Prerequisites:
**`Step 1:`** Analyze the given datasets based on the scenarios and tasks

**`Step 2:`** Filter out the `.csv` files that are needed for the mentioned scenarios and tasks

**`Step 3:`** Upload the necessary `.csv` files under `hdfs_capstone_project` directory inside HDFS via vlab's HUE Portal login.
        <img width="600" alt="image" src="https://user-images.githubusercontent.com/99955667/196047592-ae0ecaec-d0e2-40d5-bb77-6092edbb07bc.png">

**`Step 4:`** Export the `.csv` files to linux console directory via the following command:
```
#copying LuxuryLoanportfolio.csv,completedtrans.csv,completedclient.csv to local_capstone_project directory
hadoop fs -get hdfs_capstone_project/* local_capstone_project
```
**`Step 5:`** Checking contents under `local_capstone_project` via the following command:
| `command` | `output` | `screenshot` |
| --------- | ---------| -------------|
| ```ls ~/local_capstone_project``` | ```completedclient.csv completedclient.csv LuxuryLoanPortfolio.csv``` | <img width="433" alt="image" src="https://user-images.githubusercontent.com/99955667/196048517-f83a726d-f588-425c-8d57-b1910e30cef5.png"> |




 