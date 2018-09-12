    import java.util.*;
    import java.util.HashMap;

    class Solution
    {
    public static void main(String[] args)
    {
        // NOTE: The following input values are used for testing your solution.

        // mostFrequent(array1) should return 1.
        int[] array1 = {1, 3, 1, 3, 2, 1};
        // mostFrequent(array2) should return 3.
        int[] array2 = {3, 3, 1, 3, 2, 1};
        // mostFrequent(array3) should return null.
        int[] array3 = {};
        // mostFrequent(array4) should return 0.
        int[] array4 = {0};
        // mostFrequent(array5) should return -1.
        int[] array5 = {0, -1, 10, 10, -1, 10, -1, -1, -1, 1};
      System.out.println("Most frequent element in array1 is : "+mostFrequent(array1));
      System.out.println("Most frequent element in array2 is : "+mostFrequent(array2));
      System.out.println("Most frequent element in array3 is : "+mostFrequent(array3));
      System.out.println("Most frequent element in array4 is : "+mostFrequent(array4));
      System.out.println("Most frequent element in array5 is : "+mostFrequent(array5));
    }

    // Implement your solution below.
    public static Integer mostFrequent(int[] givenArray) 
    {
      Integer maxItem = null;
      int aux=0;
        Map<Integer,Integer>map = new HashMap<Integer,Integer>();
        
        for(int x=0; x< givenArray.length;x++)
        {
            if(!map.containsKey(givenArray[x]))
            {
                map.put(givenArray[x],1);
              
            }
            else
            {
                map.put(givenArray[x],map.get(givenArray[x])+1);
            }
          if(map.get(givenArray[x])> aux)
          {
            aux = map.get(givenArray[x]);
            maxItem = givenArray[x];
          }
          
        }
        
        
        return maxItem;
    }
    }