
#3 - Central Tendency
```
examAnxiety <- read.csv("examAnxiety.csv", stringsAsFactors = FALSE)
```

## The mean
```
mean (examAnxiety$Exam.Score)
mean (examAnxiety[,3])
```
## The median
```
median (examAnxiety$Exam.Score)
median (examAnxiety[,3])
```
## The mode
```
median (examAnxiety$Exam.Score)
median (examAnxiety[,3])
```

## SD
```
sd (examAnxiety$Exam.Score)
sd (examAnxiety[,3])
```



## IQR and range - two ways
```
range(examAnxiety$Exam.Score)
min(examAnxiety$Exam.Score)
max(examAnxiety$Exam.Score)
```
also... IQR
```
> IQR(examAnxiety$Exam.Score)
[1] 40
> quantile(examAnxiety$Exam.Score)
  0%  25%  50%  75% 100% 
   2   40   60   80  100 
```

## Summary 
```
> summary(examAnxiety$Exam.Score)
   Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
   2.00   40.00   60.00   56.57   80.00  100.00 
```

## Running commands by groups - introduction to the "by" function
## (variable of interest, group you want to split "by", function)
```
> by(examAnxiety$Exam.Score, examAnxiety$Sex, mean)
examAnxiety$Sex: Female
[1] 56.45098
----------------------------------------------------------------- 
examAnxiety$Sex: Male
[1] 56.69231
```








