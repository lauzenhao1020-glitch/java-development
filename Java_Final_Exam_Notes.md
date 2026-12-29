# Java Final Exam Notes (based on teacher's tips)

Exam map (from "tips for exam"):

| Q | Marks | Topic | What to prepare |
|---|-------|-------|-----------------|
| Q1 | 25 | Exception handling (Ch 6) | (a) explain try/catch/finally; (b) trace code with ArrayIndexOutOfBounds; (c) throw vs throws |
| Q2 | 25 | File handling (Ch 7) | (A) 10 True/False × 2M; (B) trace program output 5M |
| Q3 | 25 | Abstract class + inheritance (Ch 3, 4, 5) | abstract superclass, 2 subclasses, private vars, constructor + `super`, getters/setters, abstract method override |
| Q4 | 25 | Interface + polymorphism (Ch 5) | interface, abstract superclass, 2 subclasses, superclass references |

> Past practice papers in your folder (`21 Dec`, `24 dec`, `28th exercise`) match Q3, Q4 and Q2 exactly. **Redo them by hand.**

---

# Q1 – EXCEPTION HANDLING

## 1(a) try, catch, finally

| Keyword | Meaning |
|---|---|
| `try` | Block holding code that **may throw** an exception. Must be followed by `catch` or `finally`. |
| `catch` | Block that **handles** a specific exception type thrown in the try. Several allowed; runs only if the type matches. |
| `finally` | Block that **always executes** (exception or not, even if `return`) – used for cleanup (close files, connections). |

```java
try {
    int r = 10 / 0;                       // may fail
} catch (ArithmeticException e) {         // handles failure
    System.out.println("Cannot divide by zero");
} finally {                               // always runs
    System.out.println("Cleanup done");
}
```
Output: `Cannot divide by zero` then `Cleanup done`.

Key rules:
- Once an exception occurs, the rest of the **try block is skipped**; control jumps to the matching catch.
- After the catch/finally, the program **continues normally**.
- Specific exceptions first, general (`Exception`) last. Child before parent (`FileNotFoundException` before `IOException`) otherwise compile error.
- Multi-catch: `catch (A | B e)` – types must not be parent/child.
- `finally` does not run only if `System.exit()` is called or JVM crashes.
- Avoid `return` inside finally (overrides earlier return / hides exception).
- Try-with-resources auto-closes: `try (BufferedReader br = ...) { }`.

## 1(b) Trace code with ArrayIndexOutOfBoundsException

### Exception facts
- `ArrayIndexOutOfBoundsException` = **unchecked** (RuntimeException) thrown when index `< 0` or `>= length`.
- Valid indexes: `0` to `length-1`. Array of size 5 → index 0–4; `arr[5]` is invalid.
- Other common ones: `ArithmeticException` (/ by zero), `NumberFormatException` (`Integer.parseInt("abc")`), `NullPointerException`, `InputMismatchException`, `FileNotFoundException` (checked), `IOException` (checked).

### Typical exam program & trace
```java
public class Test {
    public static void main(String[] args) {
        int[] nums = {10, 20, 30};
        try {
            System.out.println("Start");
            int x = 10 / 0;                      // (1) ArithmeticException
            System.out.println(nums[5]);         // (2) ArrayIndexOutOfBounds
            System.out.println("End of try");
        } catch (ArithmeticException e) {
            System.out.println("Arithmetic error");
        } catch (ArrayIndexOutOfBoundsException e) {
            System.out.println("Index error: " + e.getMessage());
        } finally {
            System.out.println("Finally block");
        }
        System.out.println("After try");
    }
}
```
**Trace output:**
```
Start
Arithmetic error
Finally block
After try
```
Why: line (1) throws → rest of try skipped (line 2 **never runs**) → ArithmeticException catch → finally → continues.

**If statement (1) is removed:** line (2) runs → `ArrayIndexOutOfBoundsException` is triggered:
```
Start
Index error: Index 5 out of bounds for length 3
Finally block
After try
```
(Message format: `Index 5 out of bounds for length 3`.)

### Answer templates
- **Explain finally block in the code:** "The finally block always executes whether or not an exception occurs and whether or not it is caught. Here it prints 'Finally block' after the catch is done. It's usually used for releasing resources/cleanup."
- **Which exception if statement X is removed:** find the *next* risky statement (division by zero → ArithmeticException; index ≥ length → ArrayIndexOutOfBounds; parseInt on text → NumberFormatException; null.method() → NullPointerException).
- **Explain ArrayIndexOutOfBoundsException:** "It's a runtime (unchecked) exception thrown when the program accesses an array index that is negative or ≥ the array's length. Arrays are zero-indexed, so valid indexes are 0 to length−1. Prevent with loop condition `i < arr.length` or handle with try-catch."
- Typical bug: `for (int i = 0; i <= arr.length; i++)` → crashes on the last iteration (`<=` should be `<`).
- Unhandled exception: program terminates and prints stack trace; later lines never run.

## 1(c) throw vs throws

| | `throw` | `throws` |
|---|---|---|
| Purpose | **Actually throws** one exception object | **Declares** exceptions a method might throw |
| Location | Inside method body | In method signature (after parameter list) |
| Followed by | An exception **object** (`new ...`) | Exception **class name(s)**, comma separated |
| Count | One at a time | Can declare multiple |
| Effect | Immediately stops normal flow | Passes responsibility to the caller (handle or re-declare) |
| Mainly for | Checked or unchecked | Checked exceptions (required); unchecked optional |

```java
// throw – create and send exception
void setAge(int age) {
    if (age < 0) {
        throw new IllegalArgumentException("Age cannot be negative");
    }
    this.age = age;
}

// throws – declare checked exception; caller must handle
void readFile(String name) throws FileNotFoundException {
    FileReader fr = new FileReader(name);
}

// Caller
try {
    readFile("data.txt");
} catch (FileNotFoundException e) {
    System.out.println("File missing");
}
```
Both together:
```java
void withdraw(double amt) throws InsufficientFundsException {
    if (amt > balance) throw new InsufficientFundsException("Not enough");
}
```
Custom exception: `class InsufficientFundsException extends Exception { InsufficientFundsException(String m){ super(m);} }`

**Checked** (compiler forces handle/declare): IOException, FileNotFoundException. **Unchecked** (RuntimeException): ArithmeticException, ArrayIndexOutOfBounds, NullPointer, NumberFormat, IllegalArgument.

---

# Q2 – FILE HANDLING

## 2(A) True/False – facts to memorise (10 × 2M)

| Class | Works with | Notes |
|---|---|---|
| `FileReader` | characters | `read()` returns an `int`; **-1 = end of file** |
| `BufferedReader` | lines, buffered | `readLine()` returns `String`; **null = end of file**; removes newline; faster |
| `Scanner` | tokens/typed values | `nextInt()`, `nextLine()`, `hasNext()`; splits on whitespace; slower for big files |
| `FileWriter` | characters (write) | `new FileWriter("f.txt")` **overwrites**; `new FileWriter("f.txt", true)` **appends** |

Probable TRUE/FALSE statements:
- `new FileWriter("a.txt")` **overwrites** existing content → TRUE.
- `new FileWriter("a.txt", true)` appends → TRUE.
- If file doesn't exist, FileWriter **creates** it → TRUE. FileReader on a missing file → `FileNotFoundException`.
- `readLine()` returns `null` at end of file (NOT -1) → TRUE; `read()` returns -1.
- `FileNotFoundException` is a subclass of `IOException` → TRUE.
- File I/O methods can throw `IOException` (checked) → must use try-catch or throws → TRUE.
- You should **close** files (`close()`) or use try-with-resources → TRUE.
- Not closing a FileWriter may leave data unwritten (buffer not flushed) → TRUE.
- `\n` writes a new line; `write()` doesn't add newline automatically → TRUE.
- `BufferedReader` can't be used alone: needs a `Reader` – `new BufferedReader(new FileReader("f.txt"))` → TRUE.
- `Scanner` can read from a File: `new Scanner(new File("x.txt"))` → TRUE (throws FileNotFoundException).
- `Integer.parseInt(line)` on non‑number text → `NumberFormatException`.
- try-with-resources closes resources automatically, in **reverse order** → TRUE.
- Text file stores data permanently; variables vanish when program ends → TRUE.
- Resources in try-with-resources must implement `AutoCloseable`.

## 2(B) Trace output – method
1. Find what is **written** (FileWriter): each `write()` adds text; `\n` = new line.
2. Overwrite vs append (`true`)? A second `new FileWriter(name)` without true wipes earlier content.
3. Then trace the **read loop**: `readLine()` one at a time until null.
4. `print` vs `println`: print = same line (watch spaces).
5. Do arithmetic on `Integer.parseInt(line)`.

### Worked answers (from your 28th exercise)
| Q | Output |
|---|---|
| 1 FruitFile | `Apple` ⏎ `Orange` ⏎ `Mango` (each on own line) |
| 2 AnimalFile | `Cat Dog Rabbit ` (one line, `print` with space) |
| 3 NameFile | file: Ali, Abu, then append Siti → reads Ali, Abu, Siti (check how loop prints) |
| 8 TotalFile | 70+80+90 → `Total: 240` |
| 9 ResultFile | `45 Fail` / `80 Pass` / `35 Fail` / `65 Pass` (pass ≥ 50) |
| 10 CityFile | `1. Kajang` / `2. Kuala Lumpur` / `3. Melaka` / `Total: 3` (count ends at 4, so `count - 1`) |

Other questions (4–7) in that file: use same method; re-trace yourself.

## Code patterns to recognise
```java
// Write (overwrite)
FileWriter fw = new FileWriter("data.txt");
fw.write("Hello\n"); fw.close();

// Append
FileWriter fw = new FileWriter("data.txt", true);

// Read lines
BufferedReader br = new BufferedReader(new FileReader("data.txt"));
String line;
while ((line = br.readLine()) != null) { System.out.println(line); }
br.close();

// Scanner
Scanner sc = new Scanner(new File("scores.txt"));
while (sc.hasNextInt()) total += sc.nextInt();

// Try-with-resources
try (BufferedReader br = new BufferedReader(new FileReader("in.txt"))) { ... }
catch (IOException e) { System.out.println("File Error"); }
```

---

# Q3 – ABSTRACT SUPERCLASS + 2 SUBCLASSES (OOP)

## Concepts
- **Encapsulation:** `private` instance variables + `public` getters/setters.
- **Abstract class:** `abstract class X`; cannot be instantiated (`new Room()` ✗); may contain abstract (no body) and normal methods.
- **Abstract method:** `public abstract double calculateCharges();` – no body; subclasses **must override** (else subclass must also be abstract).
- **Inheritance:** `class StandardRoom extends Room`.
- **Constructor:** same name as class, no return type (writing `void` makes it a normal method!). Not inherited. If superclass has only a parameterized constructor, subclass **must** call `super(args)` as the **first statement**, otherwise compile error.
- `this` = current object (resolves parameter/field name clash). `@Override` = annotation checking correct override.
- Constructor overloading: same name, different parameters.

## Full model answer (21 Dec – Hotel Room)
```java
// (a)(b)(c)(d) Room.java
public abstract class Room {
    private int roomNo;                 // private instance variables
    private int stayDuration;

    public Room(int roomNo, int stayDuration) {   // parameterized constructor
        this.roomNo = roomNo;
        this.stayDuration = stayDuration;
    }

    public int getRoomNo()              { return roomNo; }          // getters
    public int getStayDuration()        { return stayDuration; }
    public void setRoomNo(int roomNo)   { this.roomNo = roomNo; }   // setters
    public void setStayDuration(int stayDuration) { this.stayDuration = stayDuration; }

    public abstract double calculateCharges();                     // abstract method
}

// StandardRoom.java
public class StandardRoom extends Room {
    public StandardRoom(int roomNo, int stayDuration) {
        super(roomNo, stayDuration);                 // super keyword
    }
    @Override
    public double calculateCharges() {
        double total = 120 * getStayDuration();      // private → use getter
        return total + total * 0.08;                 // + 8% tax
    }
}

// DeluxeRoom.java
public class DeluxeRoom extends Room {
    public DeluxeRoom(int roomNo, int stayDuration) {
        super(roomNo, stayDuration);
    }
    @Override
    public double calculateCharges() {
        double total = 250 * getStayDuration();
        return total * 1.08;
    }
}
```
Tips: subclasses can't access `private` fields directly → use `getStayDuration()`. Each public class in its own file (or leave non-public in one file). Marks: class headers (3), private vars+constructor+super (10), getters/setters (4), abstract+override (8).

Optional test:
```java
public class Main {
    public static void main(String[] a) {
        Room r1 = new StandardRoom(101, 3);
        System.out.println(r1.calculateCharges());   // 120*3*1.08 = 388.8
    }
}
```

---

# Q4 – INTERFACE + ABSTRACT CLASS + POLYMORPHISM

## Concepts
- **Interface:** contract; methods implicitly `public abstract`; class uses `implements`; a class can implement **multiple** interfaces. Can't be instantiated; no constructors; variables are constants.
- **Abstract class vs interface**

| Abstract class | Interface |
|---|---|
| `extends` (only one) | `implements` (many) |
| can have constructors, fields, concrete methods | no constructors, constants only (default/static methods possible) |
| "is-a" with shared state | capability / contract |

- **Polymorphism:** "many forms" – a superclass (or interface) reference can point to subclass objects; the **overridden method of the actual object runs at runtime** (dynamic binding). Reference type decides what you can *call*; object type decides *which version runs*.
- Override ≠ overload. Override: same signature in subclass (runtime). Overload: same name, different params (compile time).

## Full model answer (24 Dec – Delivery)
```java
// (a) Interface – 2 marks
public interface Chargeable {
    double calculateCharge();            // implicitly public abstract
}

// (b) Abstract superclass – 4 marks
public abstract class Delivery {
    private String trackingNo;
    private double weight;

    public Delivery(String trackingNo, double weight) {
        this.trackingNo = trackingNo;
        this.weight = weight;
    }
    public String getTrackingNo() { return trackingNo; }
    public double getWeight()     { return weight; }

    public abstract double calculateCharge();
}

// (c) Subclasses – 12 marks
public class StandardDelivery extends Delivery implements Chargeable {
    public StandardDelivery(String trackingNo, double weight) {
        super(trackingNo, weight);
    }
    @Override
    public double calculateCharge() { return getWeight() * 5; }     // RM5/kg
}

public class ExpressDelivery extends Delivery implements Chargeable {
    public ExpressDelivery(String trackingNo, double weight) {
        super(trackingNo, weight);
    }
    @Override
    public double calculateCharge() { return getWeight() * 12; }    // RM12/kg
}

// (d) Polymorphism – 7 marks
public class DeliveryTest {
    public static void main(String[] args) {
        Delivery d1 = new StandardDelivery("SD001", 8);   // superclass reference
        Delivery d2 = new ExpressDelivery("ED001", 5);

        System.out.println(d1.getTrackingNo() + " charge: RM" + d1.calculateCharge()); // RM40.0
        System.out.println(d2.getTrackingNo() + " charge: RM" + d2.calculateCharge()); // RM60.0
    }
}
```
Optional array form: `Delivery[] list = { d1, d2 }; for (Delivery d : list) System.out.println(d.calculateCharge());`

Note: Since Delivery already declares `calculateCharge()` abstract and the subclasses implement Chargeable too, a single overriding method satisfies both.

---

# Quick-fire checklist
- [ ] Always `try`→`catch`(specific→general)→`finally`; know trace order.
- [ ] Array index range `0..length-1`; message `Index n out of bounds for length m`.
- [ ] `throw new X()` (body, object) vs `throws X` (signature, class).
- [ ] FileWriter overwrite vs append(true); readLine → null, read → -1; close or try-with-resources.
- [ ] Abstract: private vars → constructor → `super(...)` first line → getters/setters → abstract method → `@Override`.
- [ ] Interface `implements`; abstract class `extends`; `Superclass ref = new Subclass(...)`.
- [ ] Don't forget `public`, semicolons, `new`, return types; constructor has no return type.
- [ ] Do calculations: tax = `* 1.08`; rate × quantity.

# Other chapters (lower priority – not in the tips)
- Ch 1–2: OOP basics (class, object, attributes, methods, `new`). Ch 8–11: Swing GUI (JFrame, JButton, layouts), event handling (ActionListener, `actionPerformed`), combining OOP with GUI. Skim only if time remains.


---

# ADDENDUM – Missing parts added after full re-check

## A. Remaining 28th-exercise traces (Q3–Q7)
| Q | Reasoning | Output |
|---|---|---|
| 3 NameFile | write Ali, Abu → reopen with `true` (append) → Siti | `Ali` ⏎ `Abu` ⏎ `Siti` |
| 4 ColourFile | second `new FileWriter("colour.txt")` **without true overwrites** → only Green remains | `Green` |
| 5 CountFile | 4 lines read, count++ each | `Total: 4` |
| 6 SubjectFile | first=Java, second=Python; prints second then first | `Python` ⏎ `Java` |
| 7 NumberFile | writes 1..5 | `Number: 1` … `Number: 5` (5 lines) |
(Q1, 2, 3, 8, 9, 10 are in section Q2 above.) Trap: Q4 overwrite; Q2 uses `print` so output is on one line.

## B. Another past paper: 14 Dec 2026 (methods / overloading) – likely theory practice
**Given:** `public static void sumDouble(double x, double y){ System.out.println(x+y); return x+y; }`

- **(i) Potential error:** method is `void` but contains `return x + y;` → compile error ("incompatible types: unexpected return value"). Calling `sumDouble(5, 3)` is fine (ints auto-widen to double), but nothing can be returned.
  **Fix:** change return type to `double`: `public static double sumDouble(double x, double y){ return x + y; }` (and print in caller), or remove the `return`.
- **(ii) Overloading with varargs:**
```java
public static double sumDouble(double... numbers) {   // variable-length args
    double sum = 0;
    for (double n : numbers) sum += n;
    return sum;
}
// call: sumDouble(1.5, 2.5, 3.0);  sumDouble();
```
  (Varargs `double...` must be the last parameter; treated as an array.)
- **(iii) Encapsulation via methods:** data (private fields) is hidden and accessed only through public methods (getters/setters) which can validate input; method hides *how* the work is done – the caller only needs name + parameters; implementation can change without affecting callers.
- **(iv) Reusability:** write logic once, call many times:
```java
public static double calculateTax(double amount) { return amount * 0.08; }
// reused:
double t1 = calculateTax(100);
double t2 = calculateTax(250);
```
- **Overriding vs overloading (6M)**

| | Overloading | Overriding |
|---|---|---|
| Where | Same class (or inherited) | Subclass redefines superclass method |
| Signature | **Different** parameter list | **Same** name + parameters (return type same/covariant) |
| Binding | Compile time (static) | Runtime (dynamic) |
| Inheritance needed | No | Yes |
| Access modifier | Any | Cannot be more restrictive |
| Annotation | – | `@Override` |
- **Reason for overriding:** let a subclass give its own specific behaviour for an inherited method; enables runtime polymorphism and avoids rewriting the class.
- **Method that cannot be overridden:** `final` method; `static` method (it is *hidden*, not overridden); `private` method (not inherited); constructors.

## C. Encapsulation & access (Ch 3) – extra facts
- Encapsulation = private fields + public methods that validate (e.g., setter rejects negative age). Setter optional (read‑only attributes); getter need not exist for every field.
- Access table:

| Modifier | Same class | Same package | Subclass (other pkg) | Everywhere |
|---|---|---|---|---|
| private | ✔ | ✘ | ✘ | ✘ |
| (default) | ✔ | ✔ | ✘ | ✘ |
| protected | ✔ | ✔ | ✔ | ✘ |
| public | ✔ | ✔ | ✔ | ✔ |
- `final` field: assigned once (in constructor), no setter.
- Packages group related classes; `import` to use classes from another package.

## D. Inheritance (Ch 4) – extra facts
- `extends` = **is-a** (Car is a Vehicle). Composition = **has-a** (Car has an Engine). Java: single class inheritance only.
- Subclass inherits non-private members; it cannot access private ones directly (use getters / `super(...)`).
- `super(args)` must be the **first statement** in the subclass constructor; superclass constructor runs before the subclass body. If omitted, Java inserts `super()` – compile error if the parent has no no-arg constructor.
- `super.method()` calls the parent's version (e.g., `return super.header() + " — Sales";`).
- Override rules: same name & parameters, `@Override`, can't reduce visibility, can't override `final`/`static`/`private`.
- Example: `Employee e = new Manager(); e.annualBonus();` → runs Manager's version (3000).

## E. Polymorphism & abstraction (Ch 5) – extra facts
- **Upcasting:** `Vehicle b = new Car("C01");` – declared type controls *which methods you can call*; actual object decides *which overridden version runs*.
- Calling a subclass-only method via a superclass reference → compile error (need cast `((Car) b).openBoot()`).
- Abstract class: cannot instantiate; may have constructors (called via `super`), fields, normal + abstract methods. A class with an abstract method must itself be `abstract`.
- Interface use example: `Notifier n = new EmailNotifier(); n.send("hi");` – swap to `new SmsNotifier()` without changing other code.
- Polymorphic array/list: `Payable[] p = { new Invoice(), new Contractor() };` loop and call `calculatePay()`.
- Typical definition: "Polymorphism lets one reference type refer to objects of different subclasses so the same method call produces behaviour specific to the actual object."

## F. Constructors (from "All about constructors") – extra facts
- Default (compiler) constructor exists **only if you write no constructor**; once you write a parameterized one, `new Student()` no longer compiles unless you add a no‑arg one.
- Types: default/no‑arg, parameterized, overloaded (different param lists). `this(...)` calls another constructor in same class (first statement).
- Constructor vs method: name = class name, no return type, auto‑called on `new`, used to initialize; method: any name, has return type, called manually.
- Common mistake: `void Student(String name)` → NOT a constructor, just a method.
- `this.name = name;` needed when parameter name equals field name (otherwise parameter assigns to itself and field stays null/0).

## G. Quick intro chapters (Ch 1–2, 2.1)
- Class = blueprint, object = instance (`Student s = new Student();`). Instance variables (per object) vs local variables (inside method) vs `static` (shared by class).
- Parameter = in method definition; argument = value passed in call.
- `void` = returns nothing; otherwise `return` must match type.

## H. GUI chapters (8–11) – NOT in the teacher's tips (skim only)
- Swing: `JFrame`, `JPanel`, `JButton`, `JLabel`, `JTextField`; layouts `FlowLayout`, `BorderLayout`, `GridLayout`.
- Event handling: component → event object → listener. Implement `ActionListener`, override `actionPerformed(ActionEvent e)`, register with `button.addActionListener(this)`.
- Combining OOP with GUI: separate model classes (data/logic) from the GUI class that displays them.
