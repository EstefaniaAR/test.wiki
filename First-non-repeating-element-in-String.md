    import java.io.*;
    import java.util.*;

    import java.util.HashMap;

    public class Solution
    {
    public static void main(String[] args) 
    {
        // NOTE: The following input values will be used for testing your solution.
        System.out.println(nonRepeating("abcab")); // should return 'c'
        System.out.println(nonRepeating("abab")); // should return null
        System.out.println(nonRepeating("aabbbc")); // should return 'c'
        System.out.println(nonRepeating("aabbdbc")); // should return 'd'
    }

    // Implement your solution below.
    public static Character nonRepeating(String s) 
    {
      Map<String, Integer> map = new HashMap<String,Integer>();
      NavigableMap<String,Integer> map2 = new TreeMap<String, Integer>();
      for(int x =0; x < s.length();x++)
      {
        String c = s.substring(x,x+1);
        if(map.containsKey(c) )
        {
          map.put(c,(map.get(c)+1));
          map2.remove(c);
        }
        else
        {
          map.put(c,1);
          map2.put(c,1);
        }
       
      }
      if(map2.size()<=0)
         return null;
      else
        return map2.lastKey().charAt(0);
         
    }
    }