K-Mers are substring of length "K" that are contained within the biological sequence. K-Mers analysis is important to understand whether there is any contamination in the sequence or not. K-mers are generally preferred in odd number to avoid any palindrome.

In this work, there are two tasks associated with K-Mer analysis:
* Finding effect of neighbors on mutation motives.
* # Finding effect of long sequences of mutation motives.

# #**Finding effect of neighbors on mutation motives**
The very first task is to deal with finding out at patient level:
* frequency of K-Mers
* Location of K-Mers

Data-set granularity:
Chromosome data in VCF file->patient wise mutations->map to reference genome->K-Mer Construction

This work is in progress.
![1st](https://user-images.githubusercontent.com/104989737/174603942-2d105149-f382-403d-a12c-0cc0db877e90.PNG)

