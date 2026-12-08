# Tutorial 07 — Answers



### Question 1a

```java
import java.util.Random;
import java.io.FileNotFoundException;
import java.io.FileOutputStream;
import java.io.PrintWriter;

public class q1a {
    public static void main(String[] args) {
        Random rand = new Random();
        try {
            PrintWriter printer = new PrintWriter(new FileOutputStream ("integer.txt"));
            for (int i = 0; i < 10; i++) {
                printer.println(rand.nextInt(1001));
            }
            printer.close();
        } catch (FileNotFoundException e) {
            System.out.println(e);
        }
    }

   
}
```



### Question 1b

```java
import java.io.FileNotFoundException;
import java.io.FileInputStream;
import java.util.Scanner;

public class q1b {
    public static void main(String[] args) {
        try {
            Scanner reader = new Scanner(new FileInputStream ("integer.txt"));
            int largest = Integer.MIN_VALUE;
            System.out.print("integer.txt:");
            while (reader.hasNextInt()) {
                int value = reader.nextInt();
                System.out.print(" " + value);
                if (value > largest){
                    largest = value;
                }
            }
            System.out.println("");
            System.out.println("Largest: " + largest);
            reader.close();
        }catch(FileNotFoundException e){
            System.out.println(e);
        }
    }
}
```



### Question 1c

```java
import java.io.FileOutputStream;
import java.io.ObjectOutputStream;
import java.io.IOException;
import java.util.Random;

public class q1c {
    public static void main(String[] args) {
        Random rand = new Random();
        try {
            ObjectOutputStream writer = new ObjectOutputStream(new FileOutputStream ("integer.dat"));
            for (int i = 0; i < 10; i++) {
                writer.writeInt(rand.nextInt(1001));
            }
            writer.close();
        }catch(IOException e){
            System.out.println(e);
        }
    }
}
```



### Question 1d

```java
import java.io.FileInputStream;
import java.io.ObjectInputStream;
import java.io.EOFException;
import java.io.FileNotFoundException;
import java.io.IOException;

public class q1d {
    public static void main(String[] args) throws FileNotFoundException {

        try {
            ObjectInputStream reader = new ObjectInputStream(new FileInputStream("integer.dat"));
            int sum = 0;
            int count = 0;
            System.out.print("integer.dat:");
            try {
                while (true) {
                    int value = reader.readInt();  
                    System.out.print(" " + value);
                    sum += value;
                    count++;
                }
            } catch (EOFException e) {
		
            }
            reader.close();
            System.out.println();
            System.out.printf("Average: %.2f%n", (double) sum / count);
        } catch (FileNotFoundException e) {
            System.out.println(e);
        } catch (IOException e) {
            System.out.println(e);
        }
    }
}
```



### Question 2a

```java
try {
    PrintWriter writer = new PrintWriter(new FileOutputStream("d:\\data\\matrix.txt"));
    writer.close();
} catch (FileNotFoundException e) {
    System.out.println(e);
}
```



### Question 2b

```java
try {
    PrintWriter writer = new PrintWriter(new FileOutputStream("data.txt"));
    writer.println("WIX1002")
    writer.close();
} catch (FileNotFoundException e) {
    System.out.println(e);
}
```



### Question 2c

```java
int num;
try {
    ObjectInputStream a = new ObjectInputStream(new FileInputStream("data.dat"));
    num = a.readInt();
    a.close();
} catch (FileNotFoundException e) {
    System.out.println(e);
} catch (IOException e) {
    System.out.println(e);
}
```



### Question 2d

```java
try {
    ObjectOutputStream o = new ObjectOutputStream(new FileOutputStream("data.dat"));
    o.writeChar('A');
    o.close();
} catch (IOException e) {
    System.out.println(e);
}
```


### Question 3

```java
import java.io.FileInputStream;
import java.io.FileNotFoundException;
import java.io.FileOutputStream;
import java.io.PrintWriter;
import java.util.Scanner;

public class q3 {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.print("Enter a sentence: ");
        String sentence = sc.nextLine();

        try {
            PrintWriter printer = new PrintWriter(new FileOutputStream("data.txt"));
            for (int i = 0; i < sentence.length(); i++) {
                String bits = Integer.toBinaryString(sentence.charAt(i));
                while (bits.length() < 8) {
                    bits = "0" + bits;
                }
                printer.print(bits + " ");
            }
            printer.close();

            Scanner in = new Scanner(new FileInputStream("data.txt"));
            String result = "";
            while (in.hasNext()) {
                int code = Integer.parseInt(in.next(), 2);
                result += (char) code;
            }
            in.close();
            System.out.println(result);
        } catch (FileNotFoundException e) {
            System.out.println(e);
        }
    }
}
```





