Solution 1 

    import java.io.*;
    import java.util.*;
    import java.util.stream.Collectors;
    class Solution {
    public static void main(String[] args) {
         List<Integer> list = new ArrayList<Integer>();
         list.add(2);
         list.add(4);
         list.add(1);
         list.add(6);
         list.add(5);
         list.add(40);
         list.add(-1);
         int k=20;
    
         Map<Integer,Integer> map  = list
                                    .stream()
                                    .sorted()
                                    .collect(Collectors
                                         .toMap(Integer::intValue,Integer::intValue));
         loop:for (Map.Entry<Integer, Integer>  entry: map.entrySet()) 
         {
           if(entry.getKey() < k)
           {
             Iterator<Map.Entry<Integer, Integer>> entries = map.entrySet().iterator();
             while(entries.hasNext())
             {
               Map.Entry<Integer, Integer> aux = entries.next();
               if(entries.hasNext())
               {
                 aux = entries.next();
                 if(aux.getKey() < k)
                 {
                   int x1 = entry.getKey();
                   int x2 = aux.getKey();

                   double x3 = k/(x1*x2);
                   if((x3 % 1 == 0))
                   {
                     int ix3=(int)x3;
                     if(map.containsKey(ix3))
                     {
                       System.out.println("x1:"+x1);
                       System.out.println("x2:"+x2);
                       System.out.println("x3:"+ix3);
                       System.out.println("--");
                       break loop;
                     }
                   }
                 }
                 else
                   break;
               }
             }
           }
           else
             break loop;
         }
       }
     }

Solution 2
     import java.io.*;
     import java.util.*;
     import java .util.stream.Collectors;

     class Solution {
       public static void main(String[] args) 
       {
         List<Integer> list = new ArrayList<Integer>();
         list.add(2);
         list.add(4);
         list.add(1);
         list.add(6);
         list.add(5);
         list.add(40);
         list.add(-1);
         int k=20;
    
         Map<Integer,Integer> map  = list
                                    .stream()
                                    .sorted()
                                    .collect(Collectors
                                              .toMap(Integer::intValue,Integer::intValue));
         loop:for (Map.Entry<Integer, Integer> entry : map.entrySet()) 
         {
           if(entry.getKey()< k)
           {
             for(int x=1;x < k/entry.getKey();x++ )
             {
               double x2x3= k/ entry.getKey();
               if(map.containsKey(x))
               {
                 double x2 = x2x3/x;
                 if(x2 % 1 == 0)
                 {
                   int ix2=(int) x2;

                   if(map.containsKey(ix2))
                   {
                     double x3 = k/(x*x2);
                     if(x3 % 1 == 0)
                     {
                       int ix3=(int) x3;
                       if(map.containsKey(ix3))
                       {
                         System.out.println("Number 1: "+x);
                         System.out.println("Number 2: "+ix2);
                         System.out.println("Number 3: "+ix3);
                         System.out.println("---");
                         break loop;
                       }
                     }
                   }
                 }
               }
             }
           }
         }              
       }
     }