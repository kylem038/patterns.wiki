# Factory Pattern
In the most basic terms the factory pattern is a function that creates objects that does not make use of the "new" keyword. The main benefit of the factory comes when we need to start creating complex and configurable objects. 

A very basic example of the factory pattern:
```
const createUser = ({ firstName, lastName, email }) => ({
  firstName,
  lastName,
  email,
  fullName() {
    return `${this.firstName} ${this.lastName}`;
  },
});
```

The pros of this approach is we now have one function that can easily create any object we need. (In our example we have a way to configure and create a User). 

The cons of the approach is it's not the _most_ memory efficient way of doing this. If performance is a concern it may be better to instantiate a class of User and create instances of the User instead. 

```
class User {
  constructor(firstName, lastName, email) {
    this.firstName = firstName;
    this.lastName = lastName;
    this.email = email;
  }
 
  fullName() {
    return `${this.firstName} ${this.lastName}`;
  }
}
 
const user1 = new User({
  firstName: "John",
  lastName: "Doe",
  email: "john@doe.com",
});
```