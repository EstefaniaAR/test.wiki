     public class Solution 
      {
       public static void main(String[] args)
       {
        // NOTE: The following input values will be used for testing your solution.
        int[][] bombs1 = {{0, 2}, {2, 0}};
        mineSweeper(bombs1, 3, 3);
        // [[0, 1, -1],
        //  [1, 2, 1],
        //  [-1, 1, 0]]
        System.out.println("---");
        int[][] bombs2 = {{0, 0}, {0, 1}, {1, 2}};
        mineSweeper(bombs2, 3, 4);
        // [[-1, -1, 2, 1],
        //  [2, 3, -1, 1],
        //  [0, 1, 1, 1]]
        System.out.println("---");
        int[][] bombs3 = {{1, 1}, {1, 2}, {2, 2}, {4, 3}};
        mineSweeper(bombs3, 5, 5);
        // [[1, 2, 2, 1, 0],
        //  [1, -1, -1, 2, 0],
        //  [1, 3, -1, 2, 0],
        //  [0, 1, 2, 2, 1],
        //  [0, 0, 1, -1, 1]]
    }

       // Implement your solution below.
       public static int[][] mineSweeper(int[][] bombs, int numRows, int numCols) 
        {
        int[][] field = new int[numRows][numCols];
      for(int x=0;x<bombs.length;x++)
      {
        int i= bombs[x][0];
        int j=bombs [x][1];
        field[i][j]=-1;
      }
      for(int x=0;x < field.length;x++)
      {
        for(int y=0;y<field[x].length;y++)
        {
          if(!isBoom(x,y,field))
            countBombs(field,x,y,numRows,numCols);
          System.out.print(field[x][y]+",");
        }
        System.out.println();
      }
        return field;
    }
  
     private static void countBombs(int[][] field, int x, int y, int numRows, int numCols)
     {
      int count =0;
      //up (x-1,y)
      if(exist (x-1,y,numRows,numCols))
      if(isBoom(x-1,y,field))
      count ++;
    //down
    if(exist (x+1,y,numRows,numCols))
      if(isBoom(x+1,y,field))
        count++;
    //left
    if(exist (x,y-1,numRows,numCols))
      if(isBoom(x,y-1,field))
        count++;
    //right
    if(exist (x,y+1,numRows,numCols))
      if(isBoom(x,y+1,field))
        count++;
    //diag up left
    if(exist(x-1,y-1,numRows,numCols))
      if(isBoom(x-1,y-1,field))
        count++;
    //diag up right
    if(exist(x-1,y+1,numRows,numCols))
      if(isBoom(x-1,y+1,field))
        count++;
    //diag down left
    if(exist(x+1,y-1,numRows,numCols))
      if(isBoom(x+1,y-1,field))
        count++;
    //diag down right
    if(exist(x+1,y+1,numRows,numCols))
      if(isBoom(x+1,y+1,field))
        count++;
    field[x][y]= count;
    }
  
     private static boolean exist(int x,int y, int numRows, int numCols)
     {
    if(x >=0 && y>=0 && x< numRows && y < numCols)
      return true;
    return false;
     }
     private static boolean isBoom (int x, int y , int[][]grid)
     {
    if(grid[x][y]==-1)
      return true;
    return false;
      }
      }