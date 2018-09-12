import java.io.*;
import java.util.*;


import java.util.ArrayList;

public class Solution
{
    public static void main(String[] args)
    {
        // NOTE: The following input values will be used for testing your solution.
        int[] array1 = {1, 2, 3, 4, 5, 6, 7};
        int[] array2a = {4, 5, 6, 7, 8, 1, 2, 3};
        // isRotation(array1, array2a) should return false.
      System.out.println("array 2a is roration of arra 1: "+isRotation(array1, array2a));
        int[] array2b = {4, 5, 6, 7, 1, 2, 3};
        // isRotation(array1, array2b) should return true.
      System.out.println("array 2b is roration of arra 1: "+isRotation(array1, array2b));
        int[] array2c = {4, 5, 6, 9, 1, 2, 3};
        // isRotation(array1, array2c) should return false.
      System.out.println("array 2c is roration of arra 1: "+isRotation(array1, array2c));
        int[] array2d = {4, 6, 5, 7, 1, 2, 3};
        // isRotation(array1, array2d) should return false.
      System.out.println("array 2d is roration of arra 1: "+isRotation(array1, array2d));
        int[] array2e = {4, 5, 6, 7, 0, 2, 3};
        // isRotation(array1, array2e) should return false.
      System.out.println("array 2e is roration of arra 1: "+isRotation(array1, array2e));
        int[] array2f = {1, 2, 3, 4, 5, 6, 7};
        // isRotation(array1, array2f) should return true.
      System.out.println("array 2f is roration of arra 1: "+isRotation(array1, array2f));
    }

    // Implement your solution below.
    public static Boolean isRotation(int[] array1, int[] array2)
    {
      boolean ban =false;
      int first = array1[0];
      int last = array1[array1.length-1];
      int x =0;
      int y=0;
      int aux=array2[x]-2;
      while (x<array1.length & y< array2.length  & array1.length == array2.length )
      {
        System.out.println(array2[x]);
        if(array2[x]==0)
          return false;
        if( array2[x] >=first && array2[x]<= last)
        {
                y = array2[x]-1;
          if(array1[y]!= array2[x] && aux +1 != array2[x])
          {
            ban = false;
            break;
          }
          else
          {ban = true;}
          aux = array2[x];
          x++;
        }
        else
        {
          ban = false;
          x = array2.length;
          break;
        }
  
      }
      System.out.println("ban:"+ban);
        return ban;
    }
}