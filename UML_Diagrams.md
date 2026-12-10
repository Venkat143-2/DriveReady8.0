# UML Diagrams: Use Case, Class Diagram and Relationships

> **LLD Part 3** · Draw it before you code it.
> Code samples are in **Python 3.12+**. Diagrams use **Mermaid**, which renders on GitHub, GitLab, VS Code (Markdown Preview Mermaid) and Notion.

---

## Contents

1. [Why UML](#1-why-uml)
2. [Types of UML diagrams](#2-types-of-uml-diagrams)
3. [Use case diagram: every symbol explained](#3-use-case-diagram-every-symbol-explained)
4. [«include» vs «extend»](#4-include-vs-extend)
5. [Class diagram: the class box](#5-class-diagram-the-class-box)
6. [Interfaces, abstract classes and enums](#6-interfaces-abstract-classes-and-enums)
7. [All six relationships](#7-all-six-relationships)
8. [Multiplicity](#8-multiplicity)
9. [Class diagram → database schema](#9-class-diagram--database-schema)
10. [Worked example: online order system](#10-worked-example-online-order-system)
11. [Interview questions](#11-interview-questions)
12. [Practice](#12-practice)
13. [Summary](#13-summary)

---

## 1. Why UML

Teams communicate through many channels: Teams, emails, chats, tickets, video calls. But software systems are complex.

| Problem | What happens |
| --- | --- |
| Explaining architecture in words | Nobody can *see* how the data flows |
| Even a good explanation | Is forgotten after a while |
| So people draw diagrams… | …but every developer uses **their own symbols** |
| Developer 1 draws a class as △, Developer 2 as ○ | Readers must learn each person's symbols before learning the system: **ambiguity** |

**The fix:** a standard that everyone agrees on.

> **UML (Unified Modelling Language)** is a standard set of symbols for drawing software, so every engineer reads a diagram the same way.

Think of road signs: a red octagon means *stop* in every city. UML is the road-sign standard for software.

---

## 2. Types of UML diagrams

![UML: structural vs behavioral overview](images/1_uml_structural_vs_behavioral.png)

```mermaid
flowchart TD
    UML["UML"]
    UML --> S["Structural<br/><i>What exists?</i>"]
    UML --> B["Behavioral<br/><i>What happens?</i>"]
    S --> S1["Class diagram ⭐"]
    S --> S2["Object diagram"]
    S --> S3["Package diagram"]
    S --> S4["Component diagram"]
    B --> B1["Use case diagram ⭐"]
    B --> B2["Sequence diagram"]
    B --> B3["Activity diagram"]
```

| Family | Answers | Describes | Examples |
| --- | --- | --- | --- |
| **Structural** | *What exists?* | The structure of the code: classes, packages, components | Class, Object, Package, Component |
| **Behavioral** | *What happens?* | Functionality: features and flows from input to output | Use case, Sequence, Activity |

⭐ = today's focus: **use case diagram**, **class diagram** and **schema design**.

---

## 3. Use case diagram: every symbol explained

A use case diagram answers: **who can do what with the system?** It is usually the first diagram in a design, because it fixes the requirements before anyone thinks about classes.

### 3.1 The symbols

| Symbol | Drawn as | Meaning | Rule |
| --- | --- | --- | --- |
| **System boundary** | Rectangle with the system's name | Everything inside is the system's job | Anything outside is not the system's responsibility |
| **Use case** | Oval | One functionality a user can complete | Always a **verb**: *Place order*, *Login* |
| **Actor** | Stick figure | A person **or another system** that uses the system | Always **outside** the boundary; a **role**, not a specific person |
| **Association** | Plain line, actor to oval | "This actor takes part in this use case" | One line per actor per use case |
| **«include»** | Dashed arrow, base → included | The base **always** runs this step | Mandatory |
| **«extend»** | Dashed arrow, extension → base | An **optional** variant or extra | Sometimes |
| **Generalization** | Solid line + hollow triangle | One actor or use case is a special kind of another | *Premium customer* is a *Customer* |

### 3.2 Is it a use case? The one-line test

> *Would a user open the app to do this, and walk away satisfied when it's done?*

| Candidate | Use case? | Why |
| --- | --- | --- |
| Login | ✅ | A goal users have (on almost every website) |
| Search videos (YouTube) | ✅ | A goal users have |
| Validate password | ❌ | An internal step **inside** Login |
| Database | ❌ | A thing, not an action |
| Student | ❌ | A person, so an **actor** |
| PhonePe payment API | ❌ | An external system, so an **actor** |

### 3.3 Real example: Swiggy

```mermaid
flowchart LR
    customer(["🧍 Customer"])
    gateway(["🏦 Payment gateway"])
    restaurant(["🧑‍🍳 Restaurant"])
    rider(["🛵 Rider"])

    subgraph swiggy["Swiggy (system boundary)"]
        direction TB
        search(["Search restaurants"])
        place(["Place order"])
        coupon(["Apply coupon"])
        pay(["Make payment"])
        track(["Track order"])
        rate(["Rate order"])
        accept(["Accept order"])
        deliver(["Deliver order"])
    end

    customer --- search
    customer --- place
    customer --- track
    customer --- rate
    place -. "«include»" .-> pay
    coupon -. "«extend»" .-> place
    pay --- gateway
    accept --- restaurant
    deliver --- rider
```

How to read each part:

- **System boundary: "Swiggy".** The Swiggy apps and servers. Cooking the food is **not** inside: the restaurant does that.
- **Use cases: the ovals.** Each one is a verb a user completes: *Place order*, *Track order*, *Rate order*.
- **Actors: the figures outside.**
  - **Customer** is the *primary* actor: they start most use cases.
  - **Restaurant** and **Rider** use the partner apps.
  - **Payment gateway** (like Razorpay) is a **system** acting as an actor.
- **Lines.** Read them aloud: *"A rider delivers orders."* The customer has 4 lines, so 4 things they can do.
- **«include».** Every order **always** needs a payment.
- **«extend».** Applying a coupon is **optional**.

> Actors are **roles**. Ravi can be a *Customer* today and a *Rider* tomorrow, and the diagram doesn't change.

### 3.4 Example from the notes: an online learning platform

```mermaid
flowchart LR
    instructor(["🧑‍🏫 Instructor"])
    student(["🧑‍🎓 Student"])
    admin(["🛡️ Admin"])

    subgraph lp["Learning platform"]
        direction TB
        login(["Login"])
        enroll(["Enroll in course"])
        watch(["Watch lecture"])
        solve(["Solve assignment"])
        upload(["Upload notes"])
        approve(["Approve instructor"])
    end

    instructor --- login
    instructor --- watch
    instructor --- upload
    student --- login
    student --- enroll
    student --- watch
    student --- solve
    admin --- login
    admin --- approve
```

Drawing order on a whiteboard: **1** the boundary and name → **2** use cases inside → **3** actors outside → **4** a line for each actor–use case pair. *Login* is shared by all three actors; *Approve instructor* belongs to the admin alone.

---

## 4. «include» vs «extend»

```mermaid
flowchart LR
    enroll(["Enroll in course"]) -. "«include»" .-> pay(["Make payment"])
    upi(["Pay via UPI"]) -. "«extend»" .-> pay
    coupon(["Apply coupon"]) -. "«extend»" .-> enroll
```

| | «include» | «extend» |
| --- | --- | --- |
| Meaning | The base **always** triggers it | **Optional** flavour or variant |
| Arrow direction | **Base → included** | **Extension → base** |
| Example | *Place order* → *Make payment* | *Pay via UPI* → *Make payment* |
| Analogy | Paying the fare when buying a train ticket | Choosing a lower berth or adding insurance |

More pairs:

| Pair | Relationship |
| --- | --- |
| Transfer money → Verify OTP | «include»: every transfer verifies the OTP |
| Book ticket → Select seats | «include»: you can't book without seats |
| Print receipt → Withdraw cash | «extend»: the ATM asks, and you may say no |
| Add tip → Place order | «extend»: optional |

### Use case vs scenario

- **Use case** = the goal: *Book ticket*.
- **Scenario** = one specific path through it:
  - Happy path: pick 2 seats, pay by UPI, get the ticket.
  - Alternate: seats taken, pick other seats.
  - Failure: payment fails, seats are released.

---

## 5. Class diagram: the class box

A class diagram represents the **classes in your code** as a diagram. In LLD problems and interviews, **draw before you code**.

- Draw only the **main entities**.
- Helper and utility classes come later, during implementation.

**How to find entities: pick out the nouns.**

> "A **student** enrols in a **course** and makes a **payment**; an **instructor** uploads **notes**."

Each noun is a candidate class. Verbs usually become methods.

### 5.1 Three compartments

![Basic class notation](images/2_basic_class_notation_student.png)

```mermaid
classDiagram
    class Student {
        -str name
        -str email
        -int age
        +enroll(course: Course) None
        +view_course(course: Course) None
    }
```

| Compartment | Holds | Format |
| --- | --- | --- |
| 1. Name | The class name | `Student` (italic if abstract) |
| 2. Attributes | Data | `visibility name: type` |
| 3. Methods | Behaviour | `visibility name(param: type): return_type` |

### 5.2 Visibility

| Symbol | Visibility | Python convention |
| --- | --- | --- |
| `+` | public | `self.age` |
| `-` | private | `self.__name` (name-mangled) |
| `#` | protected | `self._grade` (by convention) |
| `~` | package | (no Python equivalent) |

```python
class Course:
    def __init__(self, title: str):
        self.title = title


class Student:
    def __init__(self, name: str, email: str, age: int):
        self.__name = name        # -  private
        self.__email = email      # -  private
        self.age = age            # +  public

    def enroll(self, course: Course) -> None:      # + enroll(course: Course): None
        print(f"{self.__name} enrolled in {course.title}")

    def _grade(self) -> int:                         # # grade(): int
        return 90
```

> Python has no `private` keyword, but UML describes the **design**, not the language, so we still draw `-`, `#` and `+`.

---

## 6. Interfaces, abstract classes and enums

![Complete class diagram: course hierarchy](images/3_complete_class_diagram_course.png)

```mermaid
classDiagram
    class Payable {
        <<interface>>
        +pay(amount: float) bool
    }
    class Course {
        <<abstract>>
        -str title
        -CourseStatus status
        -int total_count
        +enroll(student: Student) None
        +play()* None
    }
    class CourseStatus {
        <<enumeration>>
        DRAFT
        PUBLISHED
        ARCHIVED
    }
    class LiveCourse {
        -datetime scheduled_at
        +start_live() None
    }
    class RecordedCourse {
        -int duration
        +play_recording() None
    }
    Payable <|.. Course : implements
    Course <|-- LiveCourse : extends
    Course <|-- RecordedCourse : extends
    Course --> CourseStatus : status
```

| Kind | How to draw it | Meaning |
| --- | --- | --- |
| Interface | `«interface»` above the name | A contract only: no code, can't be created |
| Abstract class | `«abstract»` and/or *italic* name | Can't be created; subclasses fill in the gaps |
| Abstract method | *italic* (Mermaid: `play()*`) | Must be overridden |
| Enum | `«enumeration»` | A fixed list of values |

```python
from abc import ABC, abstractmethod
from enum import Enum


class CourseStatus(Enum):              # «enumeration»
    DRAFT = 1
    PUBLISHED = 2
    ARCHIVED = 3


class Payable(ABC):                    # «interface»
    @abstractmethod
    def pay(self, amount: float) -> bool: ...


class Course(Payable, ABC):            # «abstract»
    def __init__(self, title: str):
        self.title = title
        self.status = CourseStatus.DRAFT

    def pay(self, amount: float) -> bool:
        print(f"Paid {amount} for {self.title}")
        return True

    @abstractmethod
    def play(self) -> None: ...        # abstract method


class RecordedCourse(Course):          # extends Course
    def __init__(self, title: str, duration: int):
        super().__init__(title)
        self.duration = duration

    def play(self) -> None:
        print(f"Playing {self.title} ({self.duration} min)")
```

---

## 7. All six relationships

![Relationship notation cheat sheet](images/4_relationship_notation_cheat_sheet.png)

### 7.1 The strength ladder

From weakest to strongest coupling:

```mermaid
flowchart LR
    D["Dependency<br/>uses for a moment"] --> A["Association<br/>knows / has a field"]
    A --> AG["Aggregation<br/>weak HAS-A"]
    AG --> C["Composition<br/>strong HAS-A"]
    C --> I["Inheritance / Realization<br/>IS-A"]
```

### 7.2 Cheat sheet

| # | Relationship | Read as | Notation | Mermaid | Example |
| --- | --- | --- | --- | --- | --- |
| 1 | **Inheritance** (generalization) | IS-A | solid line, hollow triangle ──▷ at parent | `Parent <\|-- Child` | Dove ──▷ Bird |
| 2 | **Realization** (implementation) | implements | dashed line, hollow triangle ┄┄▷ at interface | `Interface <\|.. Class` | Course ┄┄▷ Payable |
| 3 | **Association** | HAS-A / knows | solid line (optional arrow) ── or ──> | `A --> B` | Car ──> Driver |
| 4 | **Aggregation** | weak HAS-A: part lives alone | hollow diamond ◇── **on the whole** | `Whole o-- Part` | Team ◇── Player |
| 5 | **Composition** | strong HAS-A: part dies with whole | filled diamond ◆── **on the whole** | `Whole *-- Part` | House ◆── Room |
| 6 | **Dependency** | uses temporarily | dashed arrow ┄┄> | `A ..> B` | OrderService ┄┄> Logger |

```mermaid
classDiagram
    Bird <|-- Dove : inheritance
    Payable <|.. Course : realization
    Car --> Driver : association
    Team o-- Player : aggregation
    House *-- Room : composition
    OrderService ..> Logger : dependency
```

### 7.3 Inheritance: IS-A

> "A Dove **is a** Bird." Say it aloud. If it sounds wrong ("a Car is an Engine"), it isn't inheritance.

```python
class Bird:
    def eat(self):
        print(f"{type(self).__name__} eats")

class Dove(Bird):          # Dove IS-A Bird
    pass
```

### 7.4 Realization: implements an interface

The class promises to provide the interface's methods. It's drawn dashed because the interface gives no code, only a contract.

```python
class Course(Payable):     # Course implements Payable
    def pay(self, amount: float) -> bool: ...
```

### 7.5 Association: HAS-A / knows

One class holds a reference to another **as a field**. Both have independent lives.

```python
class Driver:
    def __init__(self, name: str):
        self.name = name

class Car:
    def __init__(self, driver: Driver):
        self.driver = driver           # stored field: association
```

### 7.6 Aggregation vs composition: the two strengths of HAS-A

```mermaid
classDiagram
    direction LR
    Team o-- "11..*" Player : aggregation
    House *-- "1..*" Room : composition
```

| | Aggregation (weak) | Composition (strong) |
| --- | --- | --- |
| Can the part exist alone? | ✅ Yes | ❌ No |
| Whole deleted → | parts survive | parts are destroyed too |
| Who creates the part? | usually **outside**, handed in | usually the **whole**, inside itself |
| Diamond | hollow ◇ on the whole | filled ◆ on the whole |
| Examples | Team–Player, University–Student, Playlist–Song | House–Room, Order–OrderLine, Document–Paragraph |
| In a database | `ON DELETE SET NULL` | `ON DELETE CASCADE` |

```python
class Player:
    def __init__(self, name: str):
        self.name = name

class Team:                                   # aggregation
    def __init__(self, players: list[Player]):
        self.players = players                # created OUTSIDE, handed in


class Room:
    def __init__(self, name: str):
        self.name = name

class House:                                  # composition
    def __init__(self):
        self.rooms = [Room("Kitchen"), Room("Bedroom")]   # created INSIDE


virat = Player("Virat")
team = Team([virat])
del team
print(virat.name, "still exists")             # aggregation: part survives
```

> **The deciding question:** *If the whole is deleted, does the part still make sense on its own?* Yes → aggregation. No → composition.

**Car and Engine?** It depends on the system, and saying so is the strong interview answer.

- **Car factory app:** an engine is built for one car and scrapped with it, so it's **composition**.
- **Garage app:** engines are removed and fitted into other cars, so it's **aggregation**.
- **Never inheritance:** a car is not an engine.

### 7.7 Dependency: uses temporarily

The weakest relationship. Class A **uses** class B only inside a method, as a **parameter**, a **local variable** or a **static call**, and never stores it as a field.

```python
class Logger:
    @staticmethod
    def log(msg: str) -> None:
        print("[LOG]", msg)

class Invoice:
    def __init__(self, amount: int):
        self.amount = amount

class OrderService:
    def checkout(self, order_id: int, invoice: Invoice) -> None:   # parameter → dependency
        Logger.log(f"checkout {order_id}")                         # static call → dependency
        print("Invoice amount:", invoice.amount)
```

```mermaid
classDiagram
    OrderService ..> Logger : uses
    OrderService ..> Invoice : uses
```

**Association or dependency? One question decides it.**

| Is it stored in `self.x`? | Relationship | Line |
| --- | --- | --- |
| Yes, kept for the object's life | Association (aggregation or composition) | solid |
| No, only a parameter, local or static call | Dependency | dashed arrow |

---

## 8. Multiplicity

Numbers on the ends of a line say **how many** objects take part.

| Notation | Meaning |
| --- | --- |
| `1` | exactly one |
| `0..1` | zero or one |
| `*` or `0..*` | zero or more |
| `1..*` | one or more |
| `11..15` | a range |

```mermaid
classDiagram
    direction LR
    Customer "1" --> "0..*" Order : places
    Order "1" *-- "1..*" OrderLine : contains
    OrderLine "0..*" --> "1" Product : refers to
```

Read it as: *one customer places zero or more orders; each order contains one or more lines; each line refers to exactly one product.*

---

## 9. Class diagram → database schema

- **Class diagram → code** (Python classes).
- **Schema diagram → tables** (SQL).

Draw the class diagram first. Then the schema is easy: **each entity becomes a table, and each relationship tells you where the foreign key goes.**

| Cardinality | Example | Foreign key goes… |
| --- | --- | --- |
| **1 : 1** | User – Profile | on **either** side (usually the dependent one) |
| **1 : m** | Customer – Order | on the **many** side: `order.customer_id` |
| **m : m** | Student – Course | in a **join table**: `student_course(student_id, course_id)` |

### Why many-to-many needs a join table

❌ **Bad:** a list squeezed into one cell.

```text
student
 id | name | courses
  1 | Asha | "10,20"      ← can't join, can't validate, nowhere to store the enrolment date
```

✅ **Good:** one row per enrolment.

```mermaid
erDiagram
    STUDENT ||--o{ STUDENT_COURSE : enrolls
    COURSE  ||--o{ STUDENT_COURSE : has
    STUDENT {
        int id PK
        string name
    }
    COURSE {
        int id PK
        string name
        int cost
    }
    STUDENT_COURSE {
        int student_id FK
        int course_id FK
        date enrolled_on
    }
```

```sql
CREATE TABLE student (
    id    INT PRIMARY KEY,
    name  VARCHAR(100)
);

CREATE TABLE course (
    id    INT PRIMARY KEY,
    name  VARCHAR(100),
    cost  INT
);

CREATE TABLE student_course (
    student_id   INT REFERENCES student(id),
    course_id    INT REFERENCES course(id),
    enrolled_on  DATE,
    PRIMARY KEY (student_id, course_id)
);
```

> **One m:m becomes two 1:m.** Data that belongs to the *pair* (enrolment date, quantity, price at purchase) lives in the join table.

**Crow's foot notation** (used in schema diagrams):

| Symbol | Meaning |
| --- | --- |
| `\|\|` | exactly one |
| `o\|` | zero or one |
| `}o` / `o{` | zero or many |
| `}\|` / `\|{` | one or many |

---

## 10. Worked example: online order system

> *A single class handles user validation, order creation, payment processing and sending confirmation messages.*
> 1. What is the design issue?
> 2. What is the relationship between OrderService and UserService, PaymentService and NotificationService?

### ❌ Before: a God class

```python
class OrderSystem:
    def place_order(self, user, cart):
        # 1. validate user
        if not user.get("email"):
            raise ValueError("invalid user")
        # 2. create order
        order = {"user": user["email"], "items": cart}
        # 3. process payment
        print("Charging card for", len(cart), "items")
        # 4. send confirmation
        print("SMS sent to", user["email"])
        return order

OrderSystem().place_order({"email": "asha@mail.com"}, ["Biryani"])
```

**Issue: Single Responsibility Principle violation.** One class has **four reasons to change**:

| Job | Who asks for changes |
| --- | --- |
| User validation | Auth / security team |
| Order creation | Order team |
| Payment processing | Payments team |
| Confirmations | Notifications team |

A new SMS template means editing, and retesting, the class that handles money. It's also tightly coupled: you can't test ordering without payment code running.

### ✅ After: one job per class

```mermaid
classDiagram
    direction LR
    class OrderService {
        -UserService user_service
        -PaymentService payment_service
        -NotificationService notification_service
        +place_order(user, cart) Order
    }
    class UserService {
        +validate(user) None
    }
    class PaymentService {
        +pay(order) bool
    }
    class NotificationService {
        +send(user, msg) None
    }
    OrderService o-- UserService
    OrderService o-- PaymentService
    OrderService o-- NotificationService
```

```python
class UserService:
    def validate(self, user: dict) -> None:
        if not user.get("email"):
            raise ValueError("invalid user")

class PaymentService:
    def pay(self, order: dict) -> bool:
        print("Charging for", len(order["items"]), "items")
        return True

class NotificationService:
    def send(self, user: dict, msg: str) -> None:
        print(f"SMS to {user['email']}: {msg}")


class OrderService:
    def __init__(self, users: UserService, payments: PaymentService, notifier: NotificationService):
        self.users = users              # stored fields → association (aggregation)
        self.payments = payments
        self.notifier = notifier

    def place_order(self, user: dict, cart: list) -> dict:
        self.users.validate(user)
        order = {"user": user["email"], "items": cart}
        self.payments.pay(order)
        self.notifier.send(user, "Order placed")
        return order


service = OrderService(UserService(), PaymentService(), NotificationService())
service.place_order({"email": "asha@mail.com"}, ["Biryani", "Coke"])
```

**Answer to Q2:** all three are **associations, specifically aggregation**.

- The services are created outside and injected through the constructor.
- They're stored as fields.
- They outlive `OrderService`.

If they were only passed into a method and never stored, it would be a **dependency**, drawn as a dashed arrow ┄┄>.

---

## 11. Interview questions

<details>
<summary><b>1. Use case vs scenario?</b></summary>

A use case is the goal (*Book ticket*). A scenario is one concrete path through it: the happy path, an alternate path or a failure path.
</details>

<details>
<summary><b>2. «include» vs «extend»?</b></summary>

Include = always (base → included). Extend = optional (extension → base).
</details>

<details>
<summary><b>3. Aggregation vs composition?</b></summary>

Both are HAS-A. Aggregation: the part can live without the whole (Team–Player). Composition: the part dies with the whole (House–Room). The diamond always sits on the whole: hollow for aggregation, filled for composition.
</details>

<details>
<summary><b>4. Association vs dependency?</b></summary>

Association: stored as a field for the object's lifetime (solid line). Dependency: used only temporarily inside a method (dashed arrow).
</details>

<details>
<summary><b>5. Inheritance vs realization?</b></summary>

Inheritance extends a class: solid line with a hollow triangle. Realization implements an interface: dashed line with a hollow triangle.
</details>

<details>
<summary><b>6. Where does the foreign key go in 1:m? In m:m?</b></summary>

1:m: on the many side. m:m: in a join table holding both keys.
</details>

<details>
<summary><b>7. Why draw the class diagram before the schema?</b></summary>

The entities become tables, and the relationships and multiplicities tell you where every foreign key and join table goes.
</details>

---

## 12. Practice

1. **BookMyShow use case diagram.** Actors: Customer, Theatre admin, Payment gateway. Include at least one «include» and one «extend».
2. **Splitwise class diagram.** *"A user creates a group, adds friends, and records expenses that are split among members."* Find the nouns and draw the boxes with visibility.
3. **Splitwise schema.** Which relationship needs a join table?
4. **Aggregation or composition?** Playlist–Song, Order–OrderLine, Department–Professor, Document–Paragraph. Justify each with the lifecycle question.
5. **Library system.** Draw all three diagrams for: *"Members (students or faculty) borrow books; students may borrow 3, faculty 10; every borrow sends an SMS; paying a late fine is optional when returning."*
6. **Homework.** Draw a sequence diagram and an activity diagram for *Borrow book*.

---

## 13. Summary

| Topic | Remember |
| --- | --- |
| Why UML | One standard visual language: no ambiguity |
| Types | Structural = what exists. Behavioral = what happens |
| Use case symbols | Boundary = system · oval = use case (verb) · stick figure = actor (outside) · line = who does what |
| «include» / «extend» | Always (base → step) / optional (variant → base) |
| Class box | Name · attributes · methods; `+` public, `-` private, `#` protected, `~` package |
| Special classes | «interface», «abstract» / *italic*, «enumeration» |
| Relationships | Dependency ┄> · Association ── · Aggregation ◇ · Composition ◆ · Inheritance ──▷ · Realization ┄▷ |
| Diamonds | Always on the **whole** |
| Schema | 1:1 either side · 1:m FK on the many side · m:m join table |
