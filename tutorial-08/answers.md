# Tutorial 08 — Answers



### Question 1a - 1f

```java
public class Student {						//1a
    private String contactNumber;				//1b
    public Student() {						//1c
	contactNumber = null;
    }
    public Student(String contactNumber) {			//1d
	this.contactNumber = contactNumber;
    }
    public String getContactNumber() {				//1e
	return contactNumber;
    }
    public void setContactNumber(String contactNumber) {
	this.contactNumber = contactNumber;
    }
    public void displayContactNumber() {			//1f
	System.out.println("Contact number: " + contactNumber);
    }
}
```


### Question 1g - 1h

```java
Student s = new Student();					//1g
s.setContactNumber("012-3456789");				//1h
```



### Question 1i - 1k

```java
Animal a = new Animal();					//1i
Animal cat = new Animal("cat");					//1j
Number n = new Number(20, 40);					//1k
```



### Question 2

```java
public class Digit {						//2a
    private int number;						//2b
    public Digit(int number) {					//2c
	this.number = number;
    }
    public int digitMultiplication() {				//2d
	int n = Math.abs(number);
	int product = 1;
	do {
	    product *= n % 10;
	    n /= 10;
	} while (n != 0);
	return product;
    }
    public void display() {					//2e
	System.out.println("Digit multiplication of " + number + " = " + digitMultiplication());
    }
}

public class DigitTester {					//2f
    public static void main(String[] args) {
	Digit d = new Digit(4567);
	d.display();
    }
}
```



### Question 3

```java
public class Coordinate{
    private double x;
    private double y;

    public Coordinate() {
	x = 0;
	y = 0;
    }

    public Coordinate(double x, double y) {
	this.x = x;
	this.y = y;
    }

    public double getX() {
        return x;
    }

    public double getY() {
        return y;
    }

    public void setX(double x) {
        this.x = x;
    }

    public void setY(double y) {
        this.y = y;
    }

    public void display() {
        System.out.println("x-coordinate: " + x + ", y-coordinate: " + y);
    }
}

public class CoordinateTester {
    public static void main(String[] args) {
	Coordinate origin = new Coordinate();
	Coordinate n = new Coordinate(3, -2.5);
	origin.display();
	n.display();
	n.setX(-1);
	n.setY(n.getY() + 1);
	n.display();
    }
}
```


### Question 4

```java
public class Payment {
    private double total = 0;

    public void pay(double amount) {
	total += amount;
	System.out.printf("Cash payment of RM %.2f%n", amount);
    }

    public void pay(double amount, String chequeNum) {
	total += amount;
	System.out.printf("Cheque payment of RM %.2f, cheque no. %s%n", amount, chequeNum);
    }
    
    public void pay(double amount, String cardHolder, String cardType, String expiryDate, String validationCode) {
        total += amount;
        System.out.printf("%s card payment of RM %.2f by %s, expires %s, code %s%n",
                cardType, amount, cardHolder, expiryDate, validationCode);
    }

    public double getTotal() {
	return total;
    }
}

public class PaymentTester {
    public static void main(String[] args) {
        Payment p = new Payment();
        p.pay(50.00);
        p.pay(1200.00, "000123");
        p.pay(89.90, "Nur Aina", "Visa", "08/29", "123");
        System.out.printf("Total paid: RM %.2f%n", p.getTotal());
    }
}
```


### Question 5

```java
public class Connection {
    private static int connections = 0;
    private Boolean connected;

    public Connection() {
	connected = true;
	connections++;
    }

    public void disconnect() {
	if (connected) {
	    connected = false;
	    connections--;
	}
    }

    public static void display() {
	System.out.println("Connections to the server: " + connections);
    }
}

public class ConnectionTester {
    public static void main(String[] args) {
	Connection a = new Connection();
        Connection b = new Connection();
        Connection c = new Connection();
	Connection.display();
	b.disconnect();
	b.disconnect();
	Connection.display();
    }
}
```




