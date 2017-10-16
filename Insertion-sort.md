左边的items永远都更小,像bubblesort把最小的换到最左边  
永远从index=1开始因为index=0左边没有items

8  5  3  9  1  

index=1 key=5
5  8  

index=2 key=3  
5  3  8  
3  5  8  

index=3 key=9  
4  5  8  9  不用再比较了因为如果9<8而8前面的数字都比它小所以没必要再和8前面的数字比较了  

index=4 key=1  
4  5  8  1  9  
4  5  1  8  9  
4  1  5  8  9  
1  4  5  8  9  

## Big O
* not fast because using nested loop  
* O(n^2)  

## Java code 
i: outer loop从index=1开始直到最后一个for(i=1; i<.length;i++)
j: inner loop从i-1开始,如果list[j]>key就交换 while(key<list[j] && j>=0) swap;j--;