7  8  5  4  9  2

find the smallest item and move it to the first position of the list.  

1 iteration:
min = 7    
1st min = 7    
2nd min = 5
3rd min = 4    
4th min = 4      
5th min = 2    
交换list[0]和min, 标记list[0]sorted  
2  8  5  4  9  7

2 iteration  
min = 8   
1st min = 5  
2nd min = 4  
3rd min = 4
4th min = 4
交换min和list[1]
2  4  5  8  9  7  

3 iteration:  
min = 5
1st min = 5  
2nd min = 5  
3rd min = 5  
2  4  5  8  9  7  

4 iteration:  
min = 8
1st min = 8
2nd min = 7    
2  4  5  7  9  8  

5 iteration
min = 9
1st min = 8  
2  4  5  7  8  9  

## Big O
* not fast because it needs nested loop, only for small data
* O(n^2)

## Java Code
i: outer loop 是从index 0 到 index length-2所以是for(i = 0; i < .length - 1; i++)
j: inner loop 是从index i+1 到 index 最后一个就是length - 1所以是for(j = i+1; j < .length; j++)
  