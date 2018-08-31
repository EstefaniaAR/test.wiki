### 1. Get the most frequent element in a list - java 8
    class Solution 
    {
      public static void main(String[] args) 
      {
         //Init list
         List<Integer> list = new ArrayList<Integer>();
         list.add(1);
         list.add(3);
         list.add(1);
         list.add(3);
         list.add(2);
         list.add(1);
    
         int most=mostFrequentElement(list);
         //Print result
         System.out.print("The most frequent element in list is:"+most);
      }
      //Method that return the most frequent element in array
      public static int mostFrequentElement(List<Integer> list)
      {
        //Group the list in a map by the number of appareance
        Map<Integer,Long> group = list
                                 .stream()
                                 .collect
                                  (
                                    Collectors
                                    .groupingBy
                                    (
                                       Function.identity()
                                      ,Collectors.counting()
                                    )
                                 )
        ;
       
        Map<Integer, Long> finalMap = new LinkedHashMap<>();
        //This method does not mutate the original map. 
        //Put in first place the element which have more appearances than the others one based on the previous group
        group
       .entrySet()
       .stream()
       .sorted
       (
         Map
         .Entry
         .<Integer,Long>comparingByValue()
         .reversed()
       )
       .forEachOrdered(e -> finalMap.put(e.getKey(),e.getValue()));
        
       return finalMap.entrySet().stream().findFirst().get().getKey();
     }
    }
### 2. Get the elements in common between two lists - java 8
     class Solution 
     {
       public static void main(String[] args) 
       {
         //Init a
         List<Integer> a = new ArrayList<Integer>();
         a.add(1);
         a.add(3);
         a.add(4);
         a.add(6);
         a.add(8);
         a.add(9);

         //Init b
         List<Integer> b= new ArrayList<Integer>();
         b.add(1);
         b.add(2);
         b.add(3);
         b.add(5);
         b.add(6);
         b.add(8);
    
         List<Integer> commons = commonElements(a,b);
         //Print Result
         System.out.print("The elements in common between a and b are :"+ commons);
       }
       
       //method that find common elements between two lists
       public static List<Integer> commonElements(List<Integer> a,List<Integer>b)
       {
         List<Integer> result = new ArrayList<Integer>();
         //Maybe you would need to override equals and hash method for complex objects
         //This method find an element of a in b 
         //This can be work in java 7 and less by replacing forEach to for block 
         a.forEach(item->
                        {
                          if(b.contains(item))
                             result.add(item);
                        });
         return result;
       }
     }
### 3. Find two numbers within an array that their sum be K - java 8
     import java.io.*;
     import java.util.*;
     import java.util.Map;
     import java.util.stream.Collectors;

     class Solution 
     {
       public static void main(String[] args) 
       {
         ArrayList<Integer> array = new ArrayList<Integer>();
         array.add(10);
         array.add(15);
         array.add(3);
         array.add(7);
         int k=17;
         List<Integer> result=getNumbers(k,array);
         if(result.size()==2)
           System.out.println(result.get(0)+" + "+result.get(1)+" = "+ k);
         else
           System.out.println("No numbers found");
    
       }
  
       public static List<Integer> getNumbers(int k, List<Integer>array)
       {
         Map<Integer,Integer> map = array
                                   .stream()
                                   .sorted()
                                   .collect(Collectors
                                             .toMap(Integer::intValue,Integer::intValue));
         List <Integer> result= new ArrayList<Integer>();
         for (Map.Entry<Integer, Integer> entry : map.entrySet())
         {
           int reo = k - entry.getKey();
           if((reo == entry.getKey() && reo + entry.getKey()> k) )
           {
             break;
           }
           else if(reo < (1+entry.getKey()))
           {
             break;
           }
           else
           {
             if(map.containsKey(reo))
             {
               result.add(reo);
               result.add(entry.getKey());
               break;
             }
           }
         }
         return result;
       }
     }