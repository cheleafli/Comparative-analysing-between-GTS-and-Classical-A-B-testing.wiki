A/B testing is a popular experimental design on web and internet.
It can estimate causality effectively by randomisation.
A/B testing uses power analysis to get fixed sample for planned metrics hypothesis.
But people will face inadequate sample size when effect size is small.
And Sequential testing is a beneficial method to reduce sample size, we chose group sequential testing (GST) as a comparative subject.
We use public dataset from mobile game cookie cats, goal metrics are average gamerounds (AG), day1 retention rate (RA1), day7 retention rate (RA7), A group is gate30, and B group is gate40.
It is found GST is not feasible at any situations.
It cannot decrease sample size for metrics AG and RA1.
The reason is maximum available sample size 88000 is less than specific average sample size (ASN), which are respectively 712571.6 for AG and 172571.6 for RA1.
But GST is effective for testing RA7 and it can reduce approx 27.6% sample size for testing RA7, rejecting null hypothesis that there is a difference between gate30 and gate40, hypothesis results in GST and classical A/B testing are similar.
