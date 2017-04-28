# Examples of plots for discussion


## MPM

Request is for two plots: time against `RH-Corrected Nephelometer HR` and against `vector sum composite (activity)`

### Here is the neph plot including NA values

![mpm1](images/mpm1.png) 

### Here is the neph plot without NA values

![mpm2](images/mpm2.png) 


### Here is the vector sum plot including NA values

![mpm4](images/mpm4.png) 

## MAE

This one brings up the issue that a plot without separating sessions is not ideal. You've asked for `bc` and `ATN` from microaeth.

### Here is the plot of all the data in the file

![mae1](images/mae1.png) 

### Here is the plot with removed NA and a panel for each session

![mae2](images/mae2.png) 

### Here is the plot of `atn`

![mae3](images/mae3.png) 




## HXI

Again, separating by session is probably important. Request is for three plots, `activity`, `minute_ventilation`, `heart_rate`

### Here is the plot of all the data in the file

![hxi1](images/hxi1.png) 

### Here is the `activity` plot with removed NA and a panel for each session

![hxi2](images/hxi2.png) 


### Here is the `minute_ventilation` plot with removed NA and a panel for each session

![hxi3](images/hxi3.png) 


### Here is the `heart_rate` plot with removed NA and a panel for each session

![hxi4](images/hxi4.png) 




## Quick code

```r
res<-get_sensor_data("mae", clean_first=FALSE) 

res1 <- filter(res, !is.na(atn))
res1$sessionid <- paste("Session", trimws(res1$sessionid))
ggplot(res1, aes(datetime, atn)) + geom_point() + 
  ggtitle("MAE atn") +
  facet_wrap(~sessionid, scales = "free", ncol = 1)

res2 <- filter(res, !is.na(vectorsumcomp))
ggplot(res2, aes(datetime, vectorsumcomp)) + geom_point() + ggtitle("MPM vector sum comp")

ggsave(filename = "/Users/zevross/git-repos/sensorDataImport.wiki/images/mae3.png",
       dpi = 72, width = 6, height = 4)
```


