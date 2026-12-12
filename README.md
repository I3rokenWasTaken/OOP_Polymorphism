# Lab 9 — Polymorphism

### 1. What is the difference between the reference type and the object type in `Product p = new Book(...)`?

The reference type is `Product`, while the object type is `Book`. The reference type determines which methods can be called, and the object type determines which overridden method runs.

### 2. Why does `p.getAuthor()` fail to compile when `p` refers to a Book?

It fails because `getAuthor()` belongs to the `Book` class, not the `Product` class. The reference type is `Product`, so Java does not allow me to call that method.

### 3. Why does `product.calculatePrice()` return different results for different products in the same loop?

Each subclass overrides `calculatePrice()` with a different discount. Java chooses the correct method depending on the actual object.

### 4. What is the purpose of `@Override` and how does it help detect mistakes?

`@Override` tells Java that I am overriding a method from the parent class. It helps detect mistakes by showing a compiler error if the method does not match.

### 5. Why did ProductService not need to change when Electronics was introduced?

Because `ProductService` works with the parent class `Product`. Since `Electronics` extends `Product`, it can be added without changing the service.

### Debugger

I used the debugger to look at the `item` variable. First, it referred to a Book object. After stepping over the assignment, it referred to a Software object. The reference type stayed Product, but the runtime object changed.