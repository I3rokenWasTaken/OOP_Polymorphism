## Lab 9 – Java Interfaces

1. What is the difference between extends and implements?

`extends` is used when a class inherits from another class. `implements` is used when a class agrees to provide the methods required by an interface.

2. Why is Invoice not a subclass of Product? Why can both Book and Invoice implement Printable?

An Invoice is not a Product, so it should not extend Product. Both classes can implement Printable because they can both provide display text.

3. Why does Java reject first.calculatePrice() when first is declared as Printable?

Java rejects it because Printable does not contain a calculatePrice() method. The reference type only allows access to methods declared in that type.

4. How does the loop in DisplayService select the correct method for each object?

Java automatically calls the getDisplayText() method belonging to the actual object. This is runtime polymorphism.

5. What error did you observe when you removed the interface method from Invoice, and why?

Java showed an error because Invoice implements Printable but did not provide the required getDisplayText() method.

6. Why could you add Customer without modifying DisplayService?

Customer implements Printable, so it can be added to the existing ArrayList and displayed by DisplayService using the same method.