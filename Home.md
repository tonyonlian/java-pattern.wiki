# 设计模式

什么是设计模式，为什么要学习设计模式，怎么学习设计模式

设计模式本质是面向对象设计的原则的实际应用，是对类的封闭，继承，多态，以及类的关联关系，组合关关系的充分理解。是前人程序设计过程中总结的通用的编程范式。

* 可以提高程序员的思维模式
* 程序设计标准化，代码编制更加工程化，提高软件编程的效率
* 使设计的代码可重用性高，可读性强，可靠性高，灵活性好，可维护性强

设计模式可以使用软件设计原则做为指导，使用UML做为程序设计工具进行学习践行。

设计模式可分为三大类模式，创建型模式、结构型模式、行为型模式。这三大类模式分别是解决程序设计中什么问题呢？创建模式是用来描述“怎样创建对象”，主要特点将对象创建与使用分离。结构型模式用于描述如何将类或对象按照某种布局组队成更大的结构。 行为模式用于描述类或对象之间怎样协作共同完成单个对象无法完成的的任务。

# 工具-UML图

## 类的UML表示 

在UML图中，类使用类名、属性、方法和带有矩形框表示。如下图，类名为BankAccount(银行账户），属性为 owner(开户人)，balance(账户余额），方法为存款方法 deposit(amount)、取款方法 withdrawal(amount)。

```mermaid
classDiagram
    class BankAccount{
       + String owner 
       - BigDecimal balance
       +deposit(amount)  void
       +withdrawal(amount) BigDecimal
    }

```

可见性
*  \+ public 
*    \- private 
*    \# protected 
*    ~ package/internal

~ 表示 <> ，eg: List\~Integer\~ position  List\<Integer\>  
\* 表示 Abstract eg: someAbstractMethod()* or someAbstractMethod() int*  abstrac someAbstracMethod()  
\$ 表示 static eg: someStaticMethod()$ or someStaticMethod() String$

属性的表示： 可见性 名称 :类型 [= 缺省值]  
方法的表示： 可见性 名称(参数列表) :[返回类型]

> 注意：  
> 1.中括号中的内容表示是可选的  
> 2.也有将类型放在变量名前面，返回值类型放在方法名前面  

##  类的关系

### 关联关系(Association)

关联关系是对象间的一种引用关系。用于表示一类对象与另一类对象之前的关系，关联又可以分为单向关联，双向关联，自关联。

1. 单向关联

```mermaid
classDiagram
    class Customer{
       - Address address 
    }

    class Address
    Customer --> Address


```


2. 双向关联

```mermaid
classDiagram
    class Customer{
      - List<Product> products
    }
    class Product{
      - Customer customer
    }
    Customer -- Product

```



3. 自关联

```mermaid
classDiagram
   class Node{
     - Node subNode
   }
   Node --> Node

```

### 聚合关系(Aggregation)

```mermaid
classDiagram
  class University{
      - List<Teacher> teas
  }
  class Teacher{
      - String name
      + teach() void
  }

  University o-- Teacher


```

### 组合关系(Composition)

```mermaid

classDiagram
   class Head{
      -Mouth mouth
   }
   class Mouth{
      +eat() void
   }

   Head *-- Mouth

```

### 依赖关系(Dependency)

依赖关系是一种使用关系，是对象间耦合最弱的一种关系，是临时性关系。代码某个类通过局部变更，方法参数，或对静态访求的调用来访问另一个类（被依赖类）的功能访求完成一些职责。  
UML图使用虚线表示，箭头指向被依赖的类 

```mermaid
classDiagram
   class Driver{
       - String name
       +drive(Car car) void
   }
   class Car{
       +move() void
   }

   Driver ..> Car
```

### 继承关系(Inheritance)

```mermaid
classDiagram
  class Person{
     -String name
     -int age
     +speak() void
  }

  class Student{
     -String stuNo
     +study() void
  }

  class Teacher{
     -String teaNo
     +teach() void

  }

  Teacher --|> Person
  Student --|> Person
```

### 实现关系(Realization)

```mermaid

classDiagram
   class Vehicle{
      <<inteface>>
      +move() void
   }

   class Car{
      +move() void
   }

   class Ship{
      +move() void
   }

   Ship ..|> Vehicle
   Car ..|> Vehicle


```

# 指导-软件设计原则

## 开闭原则 [Open Closed Principle, OCP] 

由勃兰特.梅耶（Bertrand Meyer)提出，他在1988年的著作《面向对象软件构造》中提出：软件实体应对扩展开放，对修改关闭（Software entities should be open for extension,but closed for modification)

**对扩展开放，对修改关闭**  开闭原则是编程中的基础,最重要的设计原则。一个软件实体，如类、模块和函数应该对扩展开放，对修改关闭。用抽象构建框架，用实现扩展细节。当软件需求变体时，尽量通过扩展软件实体的行为来实现变化，而不是通过修改已有的代码来实现变化。编程中遵循其它原则，以及使用设计模式的目的是遵循开闭原则。

【EXAMPLE】

```mermaid

classDiagram
   class ICource{
      <<interface>>
       +getName() String
       +getPrice() Double
       +getType() Integer
  }
  
  class EnglishCourde {
      - String name
      - Double price
      - Integer type
      + EnglishCourde(name,price,type)
      +getName() String
      +getPrice() Double
      +getType() Integer
  }

   class SaleEnglishCourse {
      - String name
      - Double price
      - Integer type
      + SaleEnglishCourse (name,price,type)
      +getPrice() Double
     
  }

  ICource <|.. EnglishCourde 
  EnglishCourde <|-- SaleEnglishCourse 
   


  




```

## 里氏代换原则 [Liskov Substitution Principle， LSP]

里氏替换原则是关于继承的一个原则，遵循里氏替换原则能更好的发挥继承作用，里氏替换原则是早在1988年，由麻省理工学院的一位姓里的女士（Barbara Liskov)提出来的。
里氏替换原则：任何基类可以出现的地方，子类一定可以出现。也就是说，子类可以扩展父类的功能，但不能改变父类原有的功能。子类继承父类时，除了增加新的方法完成新的功能外，尽量不要重写父类方法。
 
子类可以实现父类的抽象方法，但不能覆盖父类的非抽象方法

子类可以有自己的个性

【EXAMPLE】

```mermaid
classDiagram
   class Rectangle{
      - double length
      - double width
      + setLength(double length) void
      + getLength() double
      + setWidth(double width)
      + getWidth() double
   }

   class Square{
     + setWidth(double width) void
     + setLength(double length) void

   }

   class RectangleDemo{
      + prize(Rectangle rectangle) void
      + printLengthAndWidth(Rectangle rectangele) void
   }

```



## 依赖倒转原则
## 接口隔离原则
## 迪类特法则
## 合成复用原则

# 模式

## 创建型模式

## 结构型模式

## 行为型模式







 