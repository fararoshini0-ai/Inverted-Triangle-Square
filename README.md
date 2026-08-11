# Inverted-Triangle-Square
Java program to print an inverted triangle square pattern using nested loops
import java.util.*;
public class Pattern{
    public static void main(String args[])
    {
        Scanner sc=new Scanner(System.in);
        int row=sc.nextInt();
      
        for(int i=row;i>=1;i--)
        {
            for(int j=1;j<=i;j++)
            {
                System.out.print("*");
            }
            System.out.println();
        }
    }
}
