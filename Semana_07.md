![Imagen de WhatsApp 2025-05-24 a las 15 35 23_b5e249e4](https://github.com/user-attachments/assets/74d7a1c8-d7ea-41d7-bbad-ce4b307c52e7)
# Código en java:
```java
package analisisalgoritmosfibonacci;

import java.util.Scanner;

public class AnalisisAlgoritmosFibonacci {

    public static int fibonacci(int n) {
        if (n <= 1) {
            return n;
        }
        return fibonacci(n - 1) + fibonacci(n - 2);
    }

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        System.out.print("Cuantos terminos de la serie Fibonacci deseas mostrar? ");
        int cantidad = scanner.nextInt();

        System.out.println("Serie de Fibonacci con " + cantidad + " terminos:");
        for (int i = 0; i < cantidad; i++) {
            System.out.print(fibonacci(i) + " ");
        }

        scanner.close();
    }
}
```
