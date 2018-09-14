      import java.io.*;
      import java.util.*;

      public class Solution
      {
        public static void main(String[] args) 
        {

        System.out.println(isOneAway("abcde", "abcd"));  // should return true
        System.out.println(isOneAway("abde", "abcde"));  // should return true
        System.out.println(isOneAway("a", "a"));  // should return true
        System.out.println(isOneAway("abcdef", "abqdef"));  // should return true
        System.out.println(isOneAway("abcdef", "abccef"));  // should return true
        System.out.println(isOneAway("abcdef", "abcde"));  // should return true
        System.out.println(isOneAway("aaa", "abc"));  // should return false
        System.out.println(isOneAway("abcde", "abc"));  // should return false
        System.out.println(isOneAway("abc", "abcde"));  // should return false
        System.out.println(isOneAway("abc", "bcc"));  // should return false
    }


    public static Boolean isOneAway(String s1, String s2) 
    {
      //Equals
      if(s1.length() == s2.length() && s1.equals(s2))
      {
        return true;
      }
      //Change
      else if(s1.length() == s2.length())
      {
        for(int x=0; x <s1.length();x++)
        {
          String c1 = s1.substring(x, x+1);
          String c2 = s2.substring(x,x+1);
          if(!c1.equals(c2))
          {
            StringBuilder str = new StringBuilder(s2);
            str.replace(x,x+1,c1);
            //System.out.println("S1: "+s1+" S2: "+s2+ " Str:"+str.toString());
            if(s1.equals(str.toString()))
              return true;
            else
              return false;
          }
          
        }
      }
      
      //Add
      if(s1.length()+1 == s2.length())
      {
        int count =0;
        for(int x=0; x < s1.length();x++)
        {
          String c1 = s1.substring(x, x+1);
          String c2 = s2.substring(x,x+1);
          if(!c1.equals(c2) && count <=1)
          {
            StringBuilder str = new StringBuilder(s1);
            str.insert(x,c2);
            count ++;
            if(s2.equals(str.toString()) && count <= 1)
            {
              return true;
            }
          }
   
        }
        int l = s2.length();
        String c2 = s2.substring(l-1,l);
        StringBuilder str = new StringBuilder(s1);
        str.insert(l-1,c2);
        count ++;
        if(s2.equals(str.toString()) && count <=1)
          return true;
        else
          return false;
      }
      
      //Delete
      if(s2.length()+1 == s1.length())
      {
        int count =0;
        for(int x=0; x < s2.length(); x++)
        {
          String c1 = s1.substring(x, x+1);
          String c2 = s2.substring(x,x+1);
          if(!c1.equals(c2) && count <=1)
          {
            StringBuilder str = new StringBuilder(s1);
            str.delete(x,x);
            count ++;
            System.out.println("S1: "+s1+" S2: "+s2+ " Str:"+str.toString());
            if(s2.equals(str.toString()) && count <=1)
              return true;
          }
        }
        
        int l = s1.length();
        StringBuilder str = new StringBuilder(s1);
        str.delete(l-1,l);
        count ++;
        //System.out.println("S1: "+s1+" S2: "+s2+ " Str:"+str.toString());
        if(s2.equals(str.toString()) && count <=1)
          return true;
        else
          return false;
      }
        return false;
    }
}