Welcome to the ThaiSyllableCutterAdaboost wiki!
for 1vs1 model<br>
if iterate  once, accuracy is 39.36%<br>
if iterate 10 times accuracy goes up to 99.66%<br>
if iterate 20 times accuracy goes up to 99.98%<br>
later around 99.98%<br>
for 1vsO model<br>
if iterate once accuracy is 39.36%<br>
if iterate 10 times, accuracy is 96.03% <br>
if iterate 20 times, accuracy is 99.96% <br>
if iterate 30 times, accuracy is 99.97% <br>

for 1vs just iterate once, we have the following<br>
LabelId:<br>
0->S<br>
1->B<br>
2->M<br>
3->E<br>
positiveLabelId=0 negtiveLabelId=1  iteration=0 Min Train Error 0.00380683  Min weightedError 0.00380683  a 4.01585 bestSplit 0 bestDirection 0<br>
positiveLabelId=0 negtiveLabelId=2  iteration=0 Min Train Error 0.00565063  Min weightedError 0.00565063  a 3.7296  bestSplit 0 bestDirection 0<br>
positiveLabelId=0 negtiveLabelId=3  iteration=0 Min Train Error 0.00380683  Min weightedError 0.00380683  a 4.01585 bestSplit 0 bestDirection 0<br>
positiveLabelId=1 negtiveLabelId=2  iteration=0 Min Train Error 0.0829781 Min weightedError 0.0829781 a 1.73308 bestSplit 31  bestDirection 1<br>
positiveLabelId=1 negtiveLabelId=3  iteration=0 Min Train Error 0.13587 Min weightedError 0.13587 a 1.33451 bestSplit 1 bestDirection 0<br>
positiveLabelId=2 negtiveLabelId=3  iteration=0 Min Train Error 0.0829781 Min weightedError 0.0829781 a 1.73308 bestSplit 31  bestDirection<br>
the above phenomena mean a very simple classifier can separate two labels well, two labels are nearly linear separatable<br>

positiveLabelId=0 negtiveLabelId=-1 iteration=0 Min Train Error 0.00222053  Min weightedError 0.00222053  a 4.40584 bestSplit 0 bestDirection 0<br>
positiveLabelId=1 negtiveLabelId=-1 iteration=0 Min Train Error 0.0824768 Min weightedError 0.0824768 a 1.73784 bestSplit 1 bestDirection 0<br>
positiveLabelId=2 negtiveLabelId=-1 iteration=0 Min Train Error 0.0345768 Min weightedError 0.0345768 a 2.40164 bestSplit 31  bestDirection 0<br>
positiveLabelId=3 negtiveLabelId=-1 iteration=0 Min Train Error 0.0869179 Min weightedError 0.0869179 a 1.69651 bestSplit 2 bestDirection 0<br>