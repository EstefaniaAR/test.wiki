import java.io.*;
import java.util.*;
import static java.util.Comparator.*;
/*
 * To execute Java, please define "static void main" on a class
 * named Solution.
 *
 * If you need more classes, simply define them inline.
 */

class Solution 
{
  public static void main(String[] args) 
  {
    List <Integer>array = new ArrayList<Integer>();
    array.add(3);
    array.add(4);
    array.add(-1);
    array.add(1);
    int res = getMin(array);
    if(res >0)
      System.out.println("Min number that lefts in array is "+res);
    else
      System.out.println("No number found");
  }
  
  public static int getMin(List<Integer>array)
  {
    array.sort(Integer::compareTo);
    int res =0;
    for(int x=0; x<array.size();x++)
    {
      if(x+1 < array.size())
      {
        int aux = array.get(x)+1;
        if(array.get(x+1)> aux && aux >0)
        {
          res =array.get(x)+1;
          break;
        }
      }
    }
    return res;
  }
  
}