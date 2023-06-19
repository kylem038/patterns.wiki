# Proxy Pattern

Helps with controlling interaction with specific objects. Can be used to customize the way we get or set values within an object. 
Instead of interacting with the original object we use a "proxy" and interact with that object instead. 

An example in JS is:

```
const person = {
  name: "John Doe",
  age: 42,
  nationality: "American",
};
 
const personProxy = new Proxy(person, {});
```
The empty object at the second arg is the "handler". In the handler we can define specific methods to act on the object. The most common are "get" and "set". 

Here is an example of how we could define those methods:
```
const personProxy = new Proxy(person, {
  get: (obj, prop) => {
    console.log(`The value of ${prop} is ${obj[prop]}`);
  },
  set: (obj, prop, value) => {
    console.log(`Changed ${prop} from ${obj[prop]} to ${value}`);
    obj[prop] = value;
  },
});
```
A proxy's first use case is for **validation**. You can use the proxy to check that a certain value exists, or if data is of a certain type when trying to set a property. 

Example:
```
set: (obj, prop, value) => {
    if (prop === "age" && typeof value !== "number") {
      console.log(`Sorry, you can only pass numeric values for age.`);
    } else if (prop === "name" && value.length < 2) {
      console.log(`You need to provide a valid name.`);
    } else {
      console.log(`Changed ${prop} from ${obj[prop]} to ${value}.`);
      obj[prop] = value;
    }
    return true;
  }
```

***

## Reflect

JS supports the "Reflect" object for making it easier to update the target object. Originally we set properties by using the bracket notation. Instead we can use the Reflect object. "The methods on the Reflect object have the same name as the methods on the handler object."

Example:
```
const personProxy = new Proxy(person, {
  get: (obj, prop) => {
    console.log(`The value of ${prop} is ${Reflect.get(obj, prop)}`);
  },
  set: (obj, prop, value) => {
    console.log(`Changed ${prop} from ${obj[prop]} to ${value}`);
    Reflect.set(obj, prop, value);
  },
});
```

***
## Tradeoffs

Pros

The proxy pattern is a great way to add additional functionality when interacting with objects. It can help with validation, formatting, notification and debugging. 

Cons

It can add performance overhead especially when functionality begins to interact with a large number of objects. Think of it as running the handler on _every_ object you're interacting with. You should not use proxies when performance is critical. 