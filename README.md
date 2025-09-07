## **1) S — Single Responsibility** principle

### What is **Single Responsibility?**

  ⇒ A class should have a single responsibility.

### **Why to use Single Responsibility?**

    ⇒ If a Class has many responsibilities, it increases the possibility of bugs because making changes to one of its responsibilities, could affect the other ones without you knowing.

    ⇒ If a class has **many responsibilities**, it means it’s doing too many different things. When you try to change one part (one responsibility), it might break another part that you didn’t intend to affect, leading to bugs.

### Example Code with out SCP multiple responsibilities in one class (bad design):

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
        // Imagine this sends an email
        System.out.println("Sending email to " + user.getEmail() + ": " + message);
    }
}

class User {
    private String name;
    private String email;

    // Constructor, getters and setters

    public User(String name, String email) {
        this.name = name;
        this.email = email;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getEmail() {
        return email;
    }
}

```

### What’s wrong here?

- `UserManager` is doing **two things**: managing the user data and sending emails.
- If the email sending code changes or breaks, it could unintentionally affect user management.
- It’s harder to maintain and test.

---

### Example code with SRP
Better design: separate responsibilities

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
        // Imagine this sends an email
        System.out.println("Sending email to " + user.getEmail() + ": " + message);
    }
}

class User {
    private String name;
    private String email;

    // Constructor, getters and setters

    public User(String name, String email) {
        this.name = name;
        this.email = email;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getEmail() {
        return email;
    }
}

```

---

### Usage example:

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

## **2) O — Open-Closed** principle(OCP)

### What is open-closed principle?

   **Open for extension, closed for modification.**
   Classes should be open for extension, but closed for modification

### **Why to use OCP?**

    You should be able to **add new functionality** **without modifying existing code**.

### **Why avoid modifying existing code?**

**Reduce Bugs and Side Effects:**

- Every time you modify existing, working code, you risk introducing new bugs.
- Even small changes can have unexpected side effects, breaking parts of the system that depended on the old behavior.

 **Increase Stability:**

- Stable code means fewer regressions.
- If you keep existing code unchanged, you know that part works as expected.
- New features or fixes get added by extending code, leaving the stable parts untouched.

 **Easier Testing and Maintenance:**

- When existing code is unchanged, tests related to that code stay valid.
- You don’t have to retest everything from scratch with every new feature.
- Maintenance becomes easier and less risky.

**Improves Readability and Understanding:**

- Changing code all the time can create a mess, making the codebase harder to understand.
- When existing code remains intact, it’s easier to reason about the system.

 **Supports Modular and Scalable Design:**

- By adding new functionality through **extensions** (new classes, modules, plugins), the system grows in a clean, modular way.
- This makes the system scalable and easier to evolve over time.

### code without OCP (problematic):

```java
class PaymentProcessor {
    public void pay(PaymentDetails paymentDetails){
        if("gpay".equals(paymentDetails.getProvider())){
            // logic for GPay
        } else if("phonepe".equals(paymentDetails.getProvider())){
            // logic for PhonePe
        } else {
            // hard-cash or other
        }
    }
}

```

- Every time you add a new payment provider, you must **modify** this class.
- Violates OCP because the class is not closed for modification.

---

### code with OCP approach:

```java
interface IPaymentProcessor {
    public void pay(PaymentDetails paymentDetails);
}

class PaymentProcessGpay implements IPaymentProcessor {
    public void pay(PaymentDetails paymentDetails) {
        // logic for GPay
    }
}

class PaymentProcessPhonepe implements IPaymentProcessor {
    public void pay(PaymentDetails paymentDetails) {
        // logic for PhonePe
    }
}

class PaymentProcessPaypal implements IPaymentProcessor {
    public void pay(PaymentDetails paymentDetails) {
        // logic for Paypal
    }
}

```

### Why this follows OCP better:

- To add a new payment method, you:
    - Create a new class implementing `IPaymentProcessor`.
- The `PaymentProcessor` classes themselves **never change** once written.
- Client code just uses the interface.

## **3) L— Liskov Substitution** Principle (LSP)

### What is Liskov Substitution Principle (LSP)?

⇒ Objects of a superclass should be replaceable with objects of a subclass without affecting the correctness of the program.

### How does this relate to LSP?

- LSP says: **If class B is a subclass of class A, then objects of class B should be substitutable for objects of class A without altering the correctness of the program.**
- This means, **a child class *must* behave like its parent class** — it can add or specialize behavior, but it cannot **break or contradict** the parent’s behavior.

### Why to use LSP?

- If the child **does not behave like the parent**, then using the child object **instead of the parent breaks the program**.
- For example:
    - Child throws exceptions where parent doesn’t.
    - Child returns incorrect or inconsistent results.
    - Child doesn’t support methods the parent promises.

Solving the above we go for LSP

## Code **without LSP**

```java
interface IHomeAutomation {
  void speed();
  void turnOn();
  void turnOff();
}
```

Here, all devices **must implement `speed()`**, even if it makes no sense for them (e.g., `Light`).

This leads to **LSP violation**:

```java
class Fan implements IHomeAutomation {
  public void turnOn() {
    // actual logic;
  }
  public void turnOff() {
    // actual logic;
  }
  public void speed() {
    // actual logic;
  }
}

class Light implements IHomeAutomation {
  public void turnOn() {
    // actual logic;
  }
  public void turnOff() {
    // actual logic;
  }
  public void speed() {
    throw new UnsupportedOperationException();
  }
}

```

### 👎 Why this is wrong:

- The interface is forcing all devices to do something they **can’t or shouldn’t** do.
- If `IHomeAutomation` promises that `.speed()` works, then `Light` should be able to support it. But it doesn’t.
- This breaks LSP: **“subtypes must be substitutable for their base types without breaking behavior.”**

## Code **LSP**

```java
interface IHomeAutomation {
  void speed();
  void turnOn();
 }
 
interface ISpeedControllable {
    void speed();
}
```

```java
class Fan implements IHomeAutomation, ISpeedControllable {
    public void turnOn() { //actual logic}
    public void turnOff() {//actual logic }
    public void speed() { //actual logic}
}

class Light implements IHomeAutomation {
    public void turnOn() {//actual logic }
    public void turnOff() {//actual logic }
    // no speed() — perfect!
}
```

## **4) I — Interface Segregation Principle (ISP)**

## What is Interface Segregation Principle (ISP)?

  ⇒ Clients should not be forced to depend on methods they do not use.

### why to use  Interface Segregation Principle (ISP)?

- Don't create **fat interfaces** that force classes to implement **irrelevant methods**.
- Instead, split them into **smaller, role-specific interfaces**.

## code  **without ISP** (fat interface)

```java
interface Gpay {
    void checkBalance();
    void  upiPinChange();
    void recharge();
}

class primaryBankAccount {

 public void checkBalance() {
   // actualLogic
 }
 public void upiPinChange(){
   // actualLogic
 }
 public void recharge() {
    throw new UnsupportedException();  // Violates ISP
 }
 
}
 

class UpiLite {
   public void checkBalance() {
   //actualLogic
  }
  public void recharge() {
    //actualLogic 
  }
   public upiPinChange(){
    throw new UnsupportedException();  // Violates ISP
 }
}

```

### ❌ Problem:

- `primaryBankAccount`  **don’t support `recharge()`**, so they throw exceptions.
- This means you're **forcing classes to depend on and implement methods they don’t actually need** — this violates ISP.

---

## ✅ Code **with ISP** version (segregated interfaces)

```java
interface Gpay {
    void checkBalance();
    void  upiPinChange();
}
interface IUpiLite {
    void recharge();
}

```

Now:

- `primaryBankAccount` and  implement only the methods they actually use (`Gpay`)
- `IUpiLite` implements both `Gpay` and `IUpiPay`, because it supports recharge.

```java
class UpiPay implements Gpay, IUpiPay {
    public void checkBalance() { ... }
    public void send() { ... }
    public Boolean upiPinVerification() { ... }
    public void recharge() { ... }
}

```

- Each class implements only what it **needs**.
- No dummy or throwaway implementations.
- Clients can depend only on the methods they require — **this is Interface Segregation Principle in action.**

---

---

---

## **5) D — Dependency Inversion Principle (DIP)**

### What is **Dependency Inversion**?

 ⇒ High-level modules should not depend on low-level modules. Both should depend on abstractions.

How do we decide whether a class is high-level or low-level? On what basis do we say that?

## 🔧 **Definition in DIP terms**

In the context of **Dependency Inversion Principle (DIP)**:

- **High-level modules**: These are classes that contain **business rules, core logic, or decision-making**.
    
    They define *what* the application does.
    
- **Low-level modules**: These are classes that handle **implementation details**, like APIs, databases, or third-party tools.
    
    They define *how* things are done.
    

### Why to use **Dependency Inversion?**

       ⇒ Your business logic should **not depend directly on concrete classes**.

## Code Without DIP — tightly coupled code

```java
class cardPayment {
  public boolean pay() {
     // actual logic
     return true;
  }
}

class OrderProcessing {
  cardPayment payment = new cardPayment();

  public void order(OrderDetails order) {
     payment.pay();  // tightly coupled to cardPayment
  }
}
```

### ❌ What's wrong here?

- `OrderProcessing` is tightly coupled to `cardPayment`.
- If you want to switch to `Gpay` or `Paypal`, you have to **change this class**.
- This violates **Open/Closed Principle** and **DIP**.

## ✅ With DIP — loosely coupled code

```java
interface IPaymentProcessor {
  boolean pay();
}

class Gpay implements IPaymentProcessor {
   public boolean pay() {
     // GPay logic
     return true;
   }
}

class Card implements IPaymentProcessor {
   public boolean pay() {
     // Card logic
     return true;
   }
}

```

Now the `OrderProcessing` class depends on the **abstraction**, not a specific payment method:

```java
class OrderProcessing {
  private IPaymentProcessor paymentProcessor;

  // Constructor injection
  public OrderProcessing(IPaymentProcessor paymentProcessorImpl) {
      this.paymentProcessor = paymentProcessorImpl;
  }

  public void order(OrderDetails order) {
     paymentProcessor.pay();  // No idea if it's Card, GPay, etc.
  }
}

```

## 🔍 In Our DIP Example:

```java
class OrderProcessing {
  IPaymentProcessor payment;

  public void order(OrderDetails order) {
     payment.pay();
  }
}
```

### 🔹 Is `OrderProcessing` high-level or low-level?

✅ **High-level module**

- It contains **core business logic**: processing orders.
- It shouldn't care *how* the payment is done — only that it *is* done.

---

```java
class Gpay implements IPaymentProcessor {
   public boolean pay() {
     // Gpay-specific logic
   }
}
```

### 🔹 Is `Gpay` high-level or low-level?

✅ **Low-level module**

- It contains **implementation details** for one payment method.
- It's a detail that can change — e.g., you may replace `Gpay` with `PhonePe` or `Stripe`.
