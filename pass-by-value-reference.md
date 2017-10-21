认真理解 Java manipulates objects by references, but it passes object references to methods by value.

例交换两个数字：

public static void swapNumbers(int i, int j, int[] array){
    int temp = array[i];
    array[i] = array[j];
    array[j] = temp;
}