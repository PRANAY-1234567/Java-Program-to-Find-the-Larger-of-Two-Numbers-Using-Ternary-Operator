# Find Larger Number Using Ternary Operator in Java

## 📌 Description
This Java program finds the larger of two numbers entered by the user using the **Ternary Operator (`?:`)**.

It takes two integer inputs from the user and compares them. The larger number is displayed as the output.

## 🛠️ Concepts Used
- Java Basics
- Scanner Class
- User Input (`nextInt()`)
- Ternary Operator (`?:`)
- Conditional Expressions
- System.out.println()

## 💻 Source Code
```java
class Ternary2 {
    public static void main(String[] args) {
        java.util.Scanner sc = new java.util.Scanner(System.in);
        int a, b;

        System.out.print("Enter first number :");
        a = sc.nextInt();

        System.out.print("Enter second number :");
        b = sc.nextInt();

        System.out.println("Larger number is :" + (a > b ? a : b));
    }
}
```

## ▶️ How to Run

1. Make sure Java (JDK) is installed.
2. Save the file as `Ternary2.java`.
3. Open the terminal in the file location.
4. Compile the program:

   ```bash
   javac Ternary2.java
   ```

5. Run the program:

   ```bash
   java Ternary2
   ```

## 📤 Sample Output

```text
Enter first number : 25
Enter second number : 40
Larger number is :40
```

## 🧠 How the Ternary Operator Works

**Syntax:**
```java
condition ? expression1 : expression2;
```

In this program:

```java
a > b ? a : b
```

- If `a > b` is true, it returns `a`.
- If `a > b` is false, it returns `b`.

## 🎯 Purpose
This program helps beginners understand how to use the ternary operator as a shorter alternative to an `if-else` statement in Java.

---
**Language:** Java  
**Topic:** Ternary Operator  
**Level:** Beginner
