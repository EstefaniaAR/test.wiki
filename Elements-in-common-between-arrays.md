import java.util.*;


import java.util.ArrayList;

public class Solution {
    public static void main(String[] args)
    {
        // NOTE: The following input values are used for testing your solution.

        int[] array1A = {1, 3, 4, 6, 7, 9};
        int[] array2A = {1, 2, 4, 5, 9, 10};
        // commonElements(array1A, array2A) should return [1, 4, 9] (an array).
        System.out.println("The common elements between array1A and array2A are:"+Arrays.toString(commonElements(array1A,array2A)));
        int[] array1B = {1, 2, 9, 10, 11, 12};
        int[] array2B = {0, 1, 2, 3, 4, 5, 8, 9, 10, 12, 14, 15};
        // commonElements(array1B, array2B) should return [1, 2, 9, 10, 12] (an array).
        System.out.println("The common elements between array1B and array2B are:"+Arrays.toString(commonElements(array1B,array2B)));
        int[] array1C = {0, 1, 2, 3, 4, 5};
        int[] array2C = {6, 7, 8, 9, 10, 11};
        // common_elements(array1C, array2C) should return [] (an empty array).
        System.out.println("The common elements between array1C and array2C are:"+Arrays.toString(commonElements(array1C,array2C)));
    }

    // Implement your solution below.
    // NOTE: Remember to return an Integer array, not an int array.
    public static Integer[] commonElements(int[] array1, int[] array2) 
    {
      Integer[] resultInArray = new Integer[0];
      List <Integer> res = new ArrayList<Integer>();
      Map<Integer,Integer> map = new HashMap<Integer,Integer>();
      int x=0;
      int y=0;

      while (x < array1.length &&  y < array2.length)
      {
          if(array1[x] == array2[y])
          {
            if(!map.containsKey(array1[x]))
            {
              map.put(array1[x],array1[x]);
              
              res.add(array1[x]);
            }
            x ++;
            y ++;
          }
        else if(array1[x]< array2[y])
          x++;
        else
          y++;
      }
      
      resultInArray = res.toArray(new Integer[res.size()]);
      return resultInArray;
    }
}