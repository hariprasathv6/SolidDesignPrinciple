
# 🎯 SOLID Principles in Java

---

## 1️⃣ S — Single Responsibility Principle (SRP)

### 📘 What is **Single Responsibility?**
⇒ A class should have a single responsibility.

### 💡 Why use SRP?
- If a Class has many responsibilities, it increases the possibility of bugs because making changes to one responsibility could affect the others.
- If a class has **many responsibilities**, it’s doing too many things. Changing one part might break another part unexpectedly.

### ❌ Example (without SRP – bad design)
```java
public class UserManager {
    private User user;

    public UserManager(User user) {
        this.user = user;
    }

    public void changeUserName(String newName) {
        user.setName(newName);
        sendEmail("Your name has been changed to " + newName);
    }

    private void sendEmail(String message) {
        System.out.println("Sending email to " + user.getEmail() + ": " + message);
    }
}

class User {
    private String name;
    private String email;

    public User(String name, String email) {
        this.name = name;
        this.email = email;
    }

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public String getEmail() { return email; }
}
````

**What’s wrong?**

* `UserManager` is doing **two things**: user management + sending emails.
* Harder to maintain and test.

---

### ✅ Example (with SRP – better design)

```java
public class UserManager {
    private User user;

    public UserManager(User user) {
        this.user = user;
    }

    public void changeUserName(String newName) {
        user.setName(newName);
    }
}

public class EmailSender {
    public void sendEmail(User user, String message) {
        System.out.println("Sending email to " + user.getEmail() + ": " + message);
    }
}

class User {
    private String name;
    private String email;

    public User(String name, String email) {
        this.name = name;
        this.email = email;
    }

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public String getEmail() { return email; }
}
```

---

### 🛠 Usage Example

```java
public class Main {
    public static void main(String[] args) {
        User user = new User("Alice", "alice@example.com");
        UserManager userManager = new UserManager(user);
        EmailSender emailSender = new EmailSender();

        userManager.changeUserName("Alice Cooper");
        emailSender.sendEmail(user, "Your name has been changed to Alice Cooper");
    }
}
```

---

## 2️⃣ O — Open/Closed Principle (OCP)

### 📘 What is OCP?

**Open for extension, closed for modification.**

### 💡 Why use OCP?

* Add new functionality **without modifying existing code**.
* Reduces bugs, improves stability, makes testing easier.

### ❌ Without OCP

```java
class PaymentProcessor {
    public void pay(PaymentDetails paymentDetails){
        if("gpay".equals(paymentDetails.getProvider())){
            // GPay logic
        } else if("phonepe".equals(paymentDetails.getProvider())){
            // PhonePe logic
        } else {
            // Other
        }
    }
}
```

* New provider = modify existing code ❌

---

### ✅ With OCP

```java
interface IPaymentProcessor {
    void pay(PaymentDetails paymentDetails);
}

class PaymentProcessGpay implements IPaymentProcessor {
    public void pay(PaymentDetails paymentDetails) { /* GPay logic */ }
}

class PaymentProcessPhonepe implements IPaymentProcessor {
    public void pay(PaymentDetails paymentDetails) { /* PhonePe logic */ }
}

class PaymentProcessPaypal implements IPaymentProcessor {
    public void pay(PaymentDetails paymentDetails) { /* PayPal logic */ }
}
```

* Adding new provider = create a new class ✔️

---

## 3️⃣ L — Liskov Substitution Principle (LSP)

### 📘 What is LSP?

Objects of a superclass should be replaceable with objects of a subclass **without breaking correctness**.

### ❌ Without LSP

```java
interface IHomeAutomation {
  void speed();
  void turnOn();
  void turnOff();
}

class Fan implements IHomeAutomation {
  public void turnOn() {}
  public void turnOff() {}
  public void speed() {}
}

class Light implements IHomeAutomation {
  public void turnOn() {}
  public void turnOff() {}
  public void speed() {
    throw new UnsupportedOperationException();
  }
}
```

* `Light` is forced to implement `speed()` which makes no sense.

---

### ✅ With LSP

```java
interface IHomeAutomation {
  void turnOn();
  void turnOff();
}

interface ISpeedControllable {
  void speed();
}

class Fan implements IHomeAutomation, ISpeedControllable {
  public void turnOn() {}
  public void turnOff() {}
  public void speed() {}
}

class Light implements IHomeAutomation {
  public void turnOn() {}
  public void turnOff() {}
}
```

* Now subclasses only implement what makes sense ✔️

---

## 4️⃣ I — Interface Segregation Principle (ISP)

### 📘 What is ISP?

Clients should **not be forced** to depend on methods they do not use.

### 💡 Why use ISP?

* Avoid **fat interfaces**.
* Split them into **smaller, role-specific interfaces**.

### ❌ Without ISP

```java
interface Gpay {
    void checkBalance();
    void upiPinChange();
    void recharge();
}

class PrimaryBankAccount {
    public void checkBalance() {}
    public void upiPinChange(){}
    public void recharge() {
        throw new UnsupportedException();  // Violates ISP
    }
}

class UpiLite {
    public void checkBalance() {}
    public void recharge() {}
    public void upiPinChange(){
        throw new UnsupportedException();  // Violates ISP
    }
}
```

* Classes are forced to implement methods they don’t need.

---

### ✅ With ISP

```java
interface Gpay {
    void checkBalance();
    void upiPinChange();
}
interface IUpiLite {
    void recharge();
}

class UpiPay implements Gpay, IUpiLite {
    public void checkBalance() { ... }
    public void upiPinChange() { ... }
    public void recharge() { ... }
}
```

* Each class implements only what it **needs** ✔️

---

## 5️⃣ D — Dependency Inversion Principle (DIP)

### 📘 What is DIP?

High-level modules should not depend on low-level modules.
Both should depend on **abstractions**.

* **High-level modules** = business logic (what the app does).
* **Low-level modules** = implementation details (how it’s done).

### ❌ Without DIP

```java
class CardPayment {
  public boolean pay() {
     return true;
  }
}

class OrderProcessing {
  CardPayment payment = new CardPayment();

  public void order(OrderDetails order) {
     payment.pay();  // tightly coupled
  }
}
```

* `OrderProcessing` is tied to `CardPayment`.

---

### ✅ With DIP

```java
interface IPaymentProcessor {
  boolean pay();
}

class Gpay implements IPaymentProcessor {
   public boolean pay() { return true; }
}

class Card implements IPaymentProcessor {
   public boolean pay() { return true; }
}
```

Now:

```java
class OrderProcessing {
  private IPaymentProcessor paymentProcessor;

  public OrderProcessing(IPaymentProcessor paymentProcessorImpl) {
      this.paymentProcessor = paymentProcessorImpl;
  }

  public void order(OrderDetails order) {
     paymentProcessor.pay();  // works with any processor
  }
}
```

* High-level depends on abstraction, not implementation ✔️

---

```

Do you want me to also generate this as a **ready-to-download `.md` file**?
```
