import java.util.Scanner;
public class Average {
    public static void main(String[]args){
        int sum=0;
        int arr[]={10,79,45};
        for(int i=0;i<arr.length;i++)
        {
            sum=sum+arr[i];
        }
       double Average=sum/arr.length;
        System.out.println("Average of array is : " + Average);
    }
}
