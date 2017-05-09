
## Installing

You need the `devtools` package installed and then you can use:

```
devtools::install_github("zross/sensorDataImport")
```



## Database and tables

This vignette assumes you have already installed PostgreSQL. I have tested on both a Mac and a PC. I have also tested on PostgreSQL 9.3 and 9.6. Once PostgreSQL and the package have been installed you will need to install the database and tables. Note that if you already have a database and table installation you will need to delete the database and re-install if the table structures have changed. Keep in mind that this will delete all data and should only be done if you're sure that this is OK. 

1) If you need to delete the database and reinstall open pgAdmin III (9.3) or pgAdmin IV (9.6), the software to administer the database. Find the database you want to delete in the "object browser" then right click and choose Delete/Drop. On the command line you can also use:

```bash
dropdb columbiaBike
```

2) To reinstall the database you need to load the `sensorDataImport` package with `library(sensorDataImport)` and then type:

```
# Create the database
create_database("columbiaBike")
```

3) To reinstall the tables you then type:

```
# Add all the tables to the database (with no data)
add_tables_db("columbiaBike")
```

Note that if you want to do this without R you can use these commands on the command line:

```bash
createdb -h localhost -p 5432 -U postgres columbiaBike
```

```bash
-- This assumes a standard setup of the PostgreSQL database
psql -p 5432 -U postgres -d columbiaBike -a -f create_tables.sql
```

The file `create_tables.sql` can be found in the sql folder in your package directory. Your package will be installed in one of the paths listed when you type:

```
# In R this will tell you where to find the package folders
.libPaths()
```

Within the folders you can find the sql folder and in that is a file called `create_tables.sql`. 

## Launch app and connect

To launch the Shiny app for uploading data you use:

```
library(sensorDataImport)
runShiny("nyc")
```

**You need to be connected to the DB to upload**

This app was made flexible enough to run multiple projects, for now once you run the Shiny app the first thing you should do is select the biking project in the pulldown on the left. This should connect and update the warning message at the bottom to `connected to db`.

On the "to-do" list we will grey out the upload button if you're not connected but for now you are allowed to click on upload of you're not connected but you will get errors and will need to close and restart!

On the left you will need to make sure the parameters are correct. You will want to select the biking project. Your port is likely 5432. If you have the right parameters you should see "Connected to DB" in green at the bottom left.

## Uploading

To upload you can simply use the upload button and select as many files as you want (using CTRL/CMD to select multiple) and then click OK. You will see a progress indicator. Your filenames need to follow our file naming conventions exactly.

**Please note that we now upload hexoskin files from the binary ZIP file. This converts to CSV and uploads which takes a bit of time.**

**Also note that we now have plotting automatically and this also takes some time. When you click on the plots tab it takes a few seconds to load.**

## Extracting and aggregating data

For now the extraction and aggregation is done within R (rather than a Shiny app). In order to do this you will need a valid connection to the database. The password will be the password you used when you installed Postgres. Please let me know if you have problems with this piece.

```
library(sensorDataImport)
get_connection("columbiaBike","PASSWORD",  host="localhost",
    port=5432, user="postgres")
```

The `get_connection` function creates an object called `.connection` that should look like:

```
src:  postgres 9.3.4 [postgres@localhost:5433/columbiaBike]
tbls: abp, gps, hxi, mae, mpm, pdr
```

With the valid connection you are ready to extract the data. The function is `get_sensor_data` and it allows you to get the raw data or aggregated data. The function arguments look like:

```
tablename = This is the three letter table name (e.g., 'gps')

do_aggregate = Do you want to aggregate? Default is FALSE

clean_first = Do you want to clean the data first (not really implemented). Defaults to TRUE

aggregation_unit = What time unit do you want to aggregate to? Defaults to "15 min". Options might include ("10 min", "1 day", etc). Allows you to use "complete" which means essentially, a time unit of 50000 days.

xtravars = In the RAW data, RAW data only, what extra variables do you want included. Defaults to "all" which gives you all the variables in the table

summarize_vars = What are the variables you want to summarize (average, mean etc). Defaults to NULL which is the only value allowed if you're not aggregating. 

grouping_vars = What variables should be used to aggregate by. Defaults to c("subjectid", "sessionid")
```

## Backup and restore

There are R functions for doing back up and restore and there is a backup button on the Shiny app. The backup function is called `backup_database` and the restore function is called `restore_database`.

To backup from the Shiny app just click on the backup button and a dump file will be created in the folder listed. To backup from the R package:

```r
# first argument is the full path including the file name without a suffix
# in this example a new file will be created called d:/junk/mybackupfile.dump
# second argument is the connection, see above for the get_connection function
backup_database("d:/junk/mybackupfile", con = ".connection")
```

To restore you can restore as is with the same database name or you can restore to a new database. In either case you will need a connection and it's probably easiest to make the connection to the default postgres database so:

```r
get_connection(dbname = "postgres", 
               host = "localhost", 
               password = "postgres",
               port = 5432,
               user="postgres")
```

Then to restore you have two options:

```r
# here we're creating a new database called columbiaBike_backup
restore_database("/Users/xyz/backup.dump", con=".connection", create_new = TRUE, new_db_name = "columbiaBike_backup")

# here we're creating the exact same db as originally -- in this case columbiaBike
# which was the name of the backed up DB
restore_database("/Users/xyz/backup.dump", con=".connection", create_new = FALSE)
```


### Examples


#### Get connection


```r
library(sensorDataImport)
# your connection parameters will be different with, probably, port 5432
get_connection("columbiaBike","spatial",  host="localhost",
    port=5433, user="postgres")

.connection
## src:  postgres 9.3.4 [postgres@localhost:5433/columbiaBike]
## tbls: abp, gps, hxi, mae, mpm, pdr
```


#### Get info on tables


```r
list_tables()
## [1] "mae" "gps" "abp" "hxi" "pdr" "mpm"
table_exists("blah")
## [1] FALSE
table_exists("gps")
## [1] TRUE
get_column_names("hxi")
##           column_name                   data_type
## 1            datetime timestamp without time zone
## 2      breathing_rate                     numeric
## 3          heart_rate                     numeric
## 4  minute_ventilation                     numeric
## 5             cadence                     numeric
## 6      sleep_position                     numeric
## 7            activity                     numeric
## 8           subjectid                   character
## 9        instrumentid                   character
## 10          sessionid                   character
## 11           filename           character varying
## 12          projectid           character varying
## 13          uniquekey                     integer
## 14          dateadded timestamp without time zone
get_row_count("mpm")
##   count
## 1 33622
```


#### Grab raw data (but it will get cleaned first if there is a cleaning function):


```r
library(sensorDataImport)
# your connection parameters will be different with, probably, port 5432
get_connection("columbiaBike","spatial",  host="localhost",
    port=5433, user="postgres")

.connection
## src:  postgres 9.3.4 [postgres@localhost:5433/columbiaBike]
## tbls: abp, gps, hxi, mae, mpm, pdr
gps_raw_clean <- get_sensor_data("gps")
## [1] "I'm cleaning GPS data"
head(gps_raw_clean) 
## datetime longitude latitude elevation subjectid instrumentid
## 1 2015-06-19 08:21:30 -73.96568 40.80853      30.2  BIKE0001       GPS00 
## 2 2015-06-19 08:22:20 -73.96576 40.80868      29.6  BIKE0001       GPS00 
## 3 2015-06-19 08:22:22 -73.96576 40.80871      29.5  BIKE0001       GPS00 
## 4 2015-06-19 08:22:24 -73.96577 40.80876      29.4  BIKE0001       GPS00 
## 5 2015-06-19 08:22:25 -73.96577 40.80878      29.3  BIKE0001       GPS00 
## 6 2015-06-19 08:22:26 -73.96577 40.80882      29.3  BIKE0001       GPS00 
## sessionid                          filename    projectid uniquekey
## 1        02 BIKE0001_GPS00_S02_150619.gpx.xml columbiaBike     28852
## 2        02 BIKE0001_GPS00_S02_150619.gpx.xml columbiaBike     28853
## 3        02 BIKE0001_GPS00_S02_150619.gpx.xml columbiaBike     28854
## 4        02 BIKE0001_GPS00_S02_150619.gpx.xml columbiaBike     28855
## 5        02 BIKE0001_GPS00_S02_150619.gpx.xml columbiaBike     28856
## 6        02 BIKE0001_GPS00_S02_150619.gpx.xml columbiaBike     28857
## dateadded
## 1 2015-08-25 11:28:39
## 2 2015-08-25 11:28:39
## 3 2015-08-25 11:28:39
## 4 2015-08-25 11:28:39
## 5 2015-08-25 11:28:39
## 6 2015-08-25 11:28:39
```



#### For GPS, get subject-specific centroid by averaging all records by subject/session

Note that this is NOT averaging by a time interval -- it's averaging all records by the grouping variables.



```r
# by default aggregate is by subject, session
get_sensor_data("gps", do_aggregate=TRUE, aggregation_unit="complete",
                                   xtravars=NULL, summarize_vars=c("latitude", "longitude"))
## [1] "I'm cleaning GPS data"
##   subjectid sessionid latitude_avg latitude_sd latitude_cnt longitude_avg
## 1  BIKE0001        01     40.89911  0.05539662         3624     -73.93822
## 2  BIKE0001        02     40.89854  0.05549700         3677     -73.93870
## 3  BIKE0001        03     40.89827  0.05513719         3738     -73.93871
## 4  BIKE0001        04     40.89829  0.05612170         3578     -73.93851
## 5  BIKE0001        10     40.16865  0.01308769         3203     -74.02161
##   longitude_sd longitude_cnt tot_cnt
## 1   0.01585117          3624    3624
## 2   0.01617592          3677    3677
## 3   0.01603509          3738    3738
## 4   0.01613981          3578    3578
## 5   0.00512813          3203    3203
```


#### You can aggregate at odd intervals if desired

The aggregation_unit argument accepts any number of minutes, hours or days.



```r
micropem <- get_sensor_data("mpm",
                do_aggregate     = TRUE,
                aggregation_unit = "13 min",
                xtravars         = NULL,
                summarize_vars   = c("temperature", "flow", "neph_rhcorrect"),
                grouping_vars    = c("subjectid", "sessionid"))
## [1] "I'm cleaning MPM data"

head(micropem)
##   interval               begin                 end subjectid sessionid
## 1   13 min 2015-06-16 20:51:00 2015-06-16 21:04:00  BIKE0001        01
## 2   13 min 2015-06-16 21:04:00 2015-06-16 21:17:00  BIKE0001        01
## 3   13 min 2015-06-16 21:17:00 2015-06-16 21:30:00  BIKE0001        01
## 4   13 min 2015-06-16 21:30:00 2015-06-16 21:43:00  BIKE0001        01
## 5   13 min 2015-06-16 21:43:00 2015-06-16 21:56:00  BIKE0001        01
## 6   13 min 2015-06-16 21:56:00 2015-06-16 22:09:00  BIKE0001        01
##   temperature_avg temperature_sd temperature_cnt  flow_avg     flow_sd
## 1        27.07000     0.48773855              10 0.4040000 0.005163978
## 2        27.26923     0.04803845              13 0.4023077 0.004385290
## 3        27.27692     0.07250111              13 0.4030769 0.004803845
## 4        27.23846     0.05063697              13 0.4038462 0.005063697
## 5        27.13846     0.06504436              13 0.4046154 0.005188745
## 6        27.10000     0.00000000              13 0.4046154 0.005188745
##   flow_cnt neph_rhcorrect_avg neph_rhcorrect_sd neph_rhcorrect_cnt tot_cnt
## 1       10          1.4074074         1.4212470                 27      70
## 2       13          0.1025641         0.4469117                 39      91
## 3       13          1.6410256         1.3857770                 39      91
## 4       13          3.3846154         2.3909411                 39      91
## 5       13          3.4615385         1.4840583                 39      91
## 6       13          3.9743590         2.9690259                 39      91
```




# A complete and relevant example

#### Get connected


```r
get_connection("columbiaBike","spatial",  host="localhost",
               port=5433, user="postgres")
```



#### Grab the data



```r
# get the hex data at one minute
# this might take some time
hex <- get_sensor_data("hxi",
                            do_aggregate     = TRUE,
                            aggregation_unit = "1 min",
                            xtravars         = NULL,
                            summarize_vars   = c("breathing_rate", "heart_rate", "minute_ventilation", "cadence"),
                            grouping_vars    = c("subjectid", "sessionid"))
## [1] "I'm cleaning HXI data"




# careful, no compliance or HEPA correction applied
micropem <- get_sensor_data("mpm",
                            do_aggregate     = TRUE,
                            aggregation_unit = "1 min",
                            xtravars         = NULL,
                            summarize_vars   = c("temperature", "flow", "neph_rhcorrect"),
                            grouping_vars    = c("subjectid", "sessionid"))
## [1] "I'm cleaning MPM data"



gps<- get_sensor_data("gps",
                      do_aggregate     = TRUE,
                      aggregation_unit = "1 min",
                      xtravars         = NULL,
                      summarize_vars   = c("latitude", "longitude"),
                      grouping_vars    = c("subjectid", "sessionid"))
## [1] "I'm cleaning GPS data"
```


#### Add date and see if there's overlap

For the pre-pilot data the dates/times do not seem to correspond that well so let's add date to make it easier to see where they match.


```r
library(dplyr)
hex <- mutate(hex, date = format(begin, "%Y-%m-%d"))
micropem <- mutate(micropem, date = format(begin, "%Y-%m-%d"))
gps <- mutate(gps, date = format(begin, "%Y-%m-%d"))


# take a look at unique combos

select(hex, date, subjectid, sessionid) %>% distinct
##         date subjectid sessionid
## 1 2015-06-17  BIKE0001        01
## 2 2015-06-17  BIKE0001        02
## 3 2015-06-17  BIKE0001        03
## 4 2015-06-18  BIKE0001        04
## 5 2015-06-19  BIKE0001        04
## 6 2015-06-21  BIKE0001        05
## 7 2015-06-22  BIKE0001        05
## 8 2015-06-24  BIKE0001        06
select(micropem, date, subjectid, sessionid) %>% distinct
##         date subjectid sessionid
## 1 2015-06-16  BIKE0001        01
## 2 2015-06-17  BIKE0001        01
## 3 2015-06-18  BIKE0001        02
## 4 2015-06-19  BIKE0001        02
## 5 2015-06-21  BIKE0001        03
## 6 2015-06-22  BIKE0001        03
## 7 2015-06-23  BIKE0001        04
## 8 2015-06-24  BIKE0001        04
select(gps, date, subjectid, sessionid) %>% distinct
##         date subjectid sessionid
## 1 2015-05-23  BIKE0001        10
## 2 2015-06-17  BIKE0001        01
## 3 2015-06-19  BIKE0001        02
## 4 2015-06-22  BIKE0001        03
## 5 2015-06-24  BIKE0001        04
```



#### Join the data

In theory this would work -- but in the pre-pilot testing data there is not a lot of matching data.


```r
hex_pem <- inner_join(hex, micropem, by=c("subjectid", "sessionid",  "begin", "end"))
hex_gps <- inner_join(hex, gps, by=c("subjectid","sessionid",  "begin", "end"))
pem_gps <- inner_join(micropem, gps, by=c("subjectid", "sessionid",  "begin", "end"))

# clean up example
pem_gps <- mutate(pem_gps, date = date.y) %>% 
  select(-c(interval.x, interval.y, date.x))
```


#### A map


```r
library(ggplot2)
library(ggmap)
qmap("George Washington Bridge, NYC", zoom = 11, color = "bw", legend = "topleft")+
  geom_point(data=pem_gps, aes(longitude_avg, latitude_avg, color=temperature_avg))+
  scale_color_gradient(low="darkkhaki", high="darkgreen")
```

![plot of chunk unnamed-chunk-11](images/example.png) 


  









