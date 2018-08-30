Useful tool in java 

### 1. Grouping elements of a List -Java 8

    List<Integer> list = new ArrayList<Integer>();
    list.add(1);
    list.add(3);
    list.add(1);
    list.add(3);
    list.add(2);
    list.add(1);
    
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
    System.out.println(group); // out: {1=3, 2=1, 3=2}