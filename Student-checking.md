# Student checking
First make sure to configure the list of students that need to check and the periods.

When the student will come to check, it will look something like this:

![None students have checked](http://puu.sh/eX8Hr/c515ecb600.png)

At this point, the student only need to get his card in front of of the reader and he'll be added to the checked students for this period:

![Card checking](http://puu.sh/eX8Mf/919be78af1.png)

After that he can leave and come back for the next period. The check is now logged in a csv file named "checked_xxxx_yy_z.csv" where xxxx is the year, yy the month and z the week of the month.

NB: If the student check again in the same period, this won't be exported in the csv file!