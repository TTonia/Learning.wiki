Given an array of items (integers, strings) sort them in increasing order.

             5  8  1  6  9  2
number them  0  1  2  3  4  5

repeatedly compares adjacent items larger one bubble right

1 iteration:
1st comparison  5  8
2nd comparison  5  8  1  -->  5  1  8
3rd comparison  5  1  8  6  ->  5  1  6  8
4th comparison  5  1  6  8  9 
5th comparison  5  1  6  8  9  2  -->  5  1  6  8  2  9
能确保最大的被bubble到了最右侧

2 iteration:
1st comparison  5  1  -->  1  5
2nd comparison  1  5  6
3rd comparison  1  5  6  8
4th comparison  1  5  6  8  2  -->  1  5  6  2  8
最右侧两个数字已经sorted

3 iteration:
1st comparison: 1  5
2nd comparison: 1  5  6
3rd comparison: 1  5  6  2  -->  1  5  2  6

4 iteration:
1st comparison: 1  5
2nd comparison: 1  5  2  --> 1  2  5

5 iteration:
1st comparison: 1  2

## Big O
