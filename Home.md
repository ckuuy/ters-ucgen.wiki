import java.util.Scanner;

public class Main {
    public static void main(String[] args){
        Scanner input=new Scanner(System.in);
        System.out.print("Lütfen bir sayı giriniz:");
        int n = input.nextInt();
        for (int t = n-1; t >= 0 ; t--) {
            for (int c = 1; c <= (n - t); c++) {
                System.out.print(" ");
            }
            for (int g = 1; g <= (2 * t + 1); g++) {
                System.out.print("*");

            }
            System.out.println(" ");

        }
    }
}