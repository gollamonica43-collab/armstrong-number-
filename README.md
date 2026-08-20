# Armstrong Number in Java

## 📌 Project Name

**Armstrong Number**

## 📖 Project Description

This Java project checks whether a given number is an **Armstrong number**.

An Armstrong number is a number where the sum of each digit raised to the power of the total number of digits is equal to the original number.

### Example

For `153`:

```text
1³ + 5³ + 3³ = 153
```

Therefore, **153 is an Armstrong number**.

## 🎯 Objective

The objective of this project is to learn:

* Java loops
* `while` loop
* Conditional statements
* Modulus operator `%`
* Integer division
* `Math.pow()`
* User input using `Scanner`

## 🛠️ Technologies Used

* Java
* Scanner
* While Loop
* If-Else
* Math.pow()

## 📂 Project Structure

```text
armstrong-number-java/
│
├── ArmstrongNumber.java
└── README.md
```

## 💻 Java Code

```java
import java.util.Scanner;

public class ArmstrongNumber {

    public static void main(String[] args) {

        Scanner scanner = new Scanner(System.in);

        System.out.print("Enter a number: ");
        int number = scanner.nextInt();

        int originalNumber = number;
        int sum = 0;
        int digits = String.valueOf(number).length();

        while (number != 0) {
            int digit = number % 10;
            sum += Math.pow(digit, digits);
            number /= 10;
        }

        if (sum == originalNumber) {
            System.out.println(originalNumber + " is an Armstrong number.");
        } else {
            System.out.println(originalNumber + " is not an Armstrong number.");
        }

        scanner.close();
    }
}
```

## ▶️ How to Run

### Step 1: Check Java Installation

```bash
java -version
```

### Step 2: Compile the Program

```bash
javac ArmstrongNumber.java
```

### Step 3: Run the Program

```bash
java ArmstrongNumber
```

## ⌨️ Example 1

### Input

```text
Enter a number: 153
```

### Output

```text
153 is an Armstrong number.
```

## ⌨️ Example 2

### Input

```text
Enter a number: 370
```

### Output

```text
370 is an Armstrong number.
```

## ⌨️ Example 3

### Input

```text
Enter a number: 123
```

### Output

```text
123 is not an Armstrong number.
```

## 📊 Armstrong Number Examples

Some Armstrong numbers include:

```text
0
1
153
370
371
407
1634
8208
9474
```

## 🔍 How It Works

The program first stores the original number:

```java
int originalNumber = number;
```

It counts the number of digits:

```java
int digits = String.valueOf(number).length();
```

The `while` loop extracts each digit using the modulus operator:

```java
int digit = number % 10;
```

Each digit is raised to the power of the number of digits:

```java
sum += Math.pow(digit, digits);
```

Finally, the calculated sum is compared with the original number:

```java
if (sum == originalNumber) {
    System.out.println(originalNumber + " is an Armstrong number.");
}
```

If they are equal, the number is an Armstrong number.

## ⏱️ Complexity

* **Time Complexity:** O(d)
* **Space Complexity:** O(1)

Here, `d` is the number of digits in the input number.

## 📚 What I Learned

Through this project, I learned:

* How to extract digits from a number
* How to use the modulus operator
* How to use a `while` loop
* How to count digits
* How to use `Math.pow()`
* How to compare calculated results
* How to take input using `Scanner`

## 🚀 Future Improvements

This project can be improved by:

* Finding Armstrong numbers within a range
* Checking multiple numbers
* Creating a menu-based program
* Supporting larger numbers
* Displaying the Armstrong calculation step by step

## 👨‍💻 Author

**Java Beginner Project**

Created for practicing Java loops, mathematical operations, and conditional statements.
