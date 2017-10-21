从第二个item开始往左比较，换到它们该在的位置。往左比较遇到比自己大的就换到它左边。

## Big O
* not fast because using nested loop  
* O(n^2)  

## Java code 

    public static void insertionSort(int[] list){
        int i, j;
        for(i = 1; i < list.length; i++){
            j = i;
            //while括号里的东西是有顺序的，不如这里如果交换了顺序就会出现java.lang.ArrayIndexOutOfBoundsException: -1
            while(j > 0 && list[j] < list[j - 1]){
                swapNumbers(j, j-1, array);
                j--;
            }
        }
    }
