Welcome to the Notes

note 1
parameter is the variable in thhe function definition
argument is the value passed during a function call

differences between abstract and interface
-can have constructors
--cannot have constructors
-can have instance variables
--can have only constants

inheritance is a mechanim in java when one class acquires the properties and behaviours of another class
types of inheritance
-single inheritance - one class inherits one superclass
- multilevel inheritance - A class inherits from a class which in turn inherits from another class
-hierarchical inheritance - Multiple classes inherit from a single superclass

Association
A general relationship between two independent classes.
"Uses" relationship

Aggregation
A special form of association that represents a whole-part relationship.
"Has-a" relationship

Composition
A strong form of aggregation where the part cannot exist without the whole.
"Owns" relationship

base classes 
general blueprint for related classes

inheritance polymorphism - It allows an object to take on "many forms" by enabling a superclass reference variable to refer to an object of any of its subclasses. 

parametric polymorphism - allows you to execute  same code for any type


note 2
Cisco meraki 
-deploy devices, protocols, programs, etc., in the network.

The network level
- the main service providers are connected to the firewall
- the firewall is connected to three switches that control internet inbound and outbound traffic 
- where we have the cameras connected the switches 

note 3
Java notes 
Class can have variables or methods
- classes should be defined as a single entity
- variables in a class our instance varibles.
Class serves as a blueprint for an object 

objects
- to create an object you use the class name p1 = pokemon class()
- g

the tostring method comes with the object class.
- returns the string representation of the object 
Constructor overloading
- class can have more than one constructor with different param list

constructors
- the super is used when you want to call the parent class of a current object.
it is used in inheritance when a subclass wants to call the constructor of a parent class.

(this.) is used to specify that you are referring to the object's variable and not the constructors parameter.

interface
It’s a way to define what a class should do, without saying how it should do it.

constructor- used to initialize methods.
this. take the value the user passed and assign it to the objects own account number

final- indicates the methhod cannot be overridden by subclass.

polymorphism- a method can take different forms.
method overloading and method overriding 
encapsulation - binding of the method to a state (getter methods) and setters methods.

note 4
single responsiblity Principle - every java class must perform a single functionality

open-closed principle - entities like class, modules and functions should be open for extension and not modification

liskov Substitution Principle - any subclass should be able to be used in place of its superclass without causing errors or unexpected behaviour in the program.

interface Segregation Principle - to reduce the side effects of using larger interfaces by breaking application interfaces into smaller ones.

Dependancy Inversion Principle - high level modules should not depend on low level moudules but rather depend on abstraction.



They're marked final → meaning they’re set once (in the constructor) and cannot be changed later.

Each is an interface, not a concrete class — this is a key aspect of the Dependency Inversion Principle.The constructor takes implementations of the 3 interfaces as parameters.

This is constructor injection, allowing you to plug in any behavior you want:

e.g., FullTimeReportGenerator, FileSaver, EmailSenderThis method handles the full lifecycle of processing an employee report:

Generate the report using the provided generator

Save the report using the saver

Send the report to a provided email address using the sender

https://medium.com/@callista.m.azizah/crows-foot-erd-for-beginners-a-tutorial-1effc8a326c6
This link would help you to learn about database normalization.

https://www.datacamp.com/tutorial/normalization-in-sql
This would help to learn how to create ER diagrams
