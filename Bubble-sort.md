比较相邻的两个数，[0]和[1]比 [1]和[2]比 [2]和[3]层次递进下去，将bigger item换到右侧所以每一个iteration将最大的值bubble到最右侧。所以一共需要array.length-1次iteration  
     
## Big O
* not efficient because it uses nested loops like insertion sort. Only for small data set   
* O(n^2)   

## Java code
i: outer loop  
j: inner loop   

    public static void bubbleSort(int[] list){
        int i, j;
        for(i = 0; i < list.length; i++){
            for(j = 0; j < list.length - 1 - i; j++){
                if(list[j] > list[j + 1]){
                    swapNumbers(j, j+1, list);
                }
            }
        }
    }

    public static void swapNumbers(int i, int j, int[] array){
        int temp = array[i];
        array[i] = array[j];
        array[j] = temp;
    }
