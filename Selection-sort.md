把最小的数字swap到最左侧，先将最左侧的item设置为min， 然后从左比较到右将最小的item设置为min，将min换到最左侧的位置。需要list.length-1个iteration 

## Big O
* not fast because it needs nested loop, only for small data
* O(n^2)

## Java Code

    public static void selectionSort(int[] list){
        int i, j, min, minindex;
        for(i = 0; i < list.length; i++){
            min = list[i];
            minindex = i;
            for(j = i + 1; j < list.length; j++){
                if(list[j] < min){
                    min = list[j];
                    minindex = j;
                }
            }
            swapNumbers(i, j, list);
        }
    }

    public static void swapNumbers(int i, int j, int[] array){
        int temp = array[i];
        array[i] = array[j];
        array[j] = temp;
    }
  