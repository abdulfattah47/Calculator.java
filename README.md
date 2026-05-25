import java.util.Scanner;

public class Calculator {

    public static void main(String[] args) {

        Scanner input = new Scanner(System.in);

        double num1, num2, result;
        char operator;

        System.out.println("===== SIMPLE CALCULATOR =====");

        // Input first number
        System.out.print("Enter first number: ");
        num1 = input.nextDouble();

        // Input operator
        System.out.print("Enter operator (+, -, *, /): ");
        operator = input.next().charAt(0);

        // Input second number
        System.out.print("Enter second number: ");
        num2 = input.nextDouble();

        // Perform calculation
        switch(operator) {

            case '+':
                result = num1 + num2;
                System.out.println("Result: " + result);
                break;

            case '-':
                result = num1 - num2;
                System.out.println("Result: " + result);
                break;

            case '*':
                result = num1 * num2;
                System.out.println("Result: " + result);
                break;

            case '/':
                if(num2 != 0) {
                    result = num1 / num2;
                    System.out.println("Result: " + result);
                } else {
                    System.out.println("Error! Cannot divide by zero.");
                }
                break;

            default:
                System.out.println("Invalid operator!");
        }

        input.close();
    }
}
