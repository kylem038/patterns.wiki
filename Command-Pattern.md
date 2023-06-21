# Command Pattern
The goal of the command pattern is to decouple methods called from the objects that call them. 

We could start with a class that has a variety of methods for handling certain functionality. 

```
class OrderManager() {
  constructor() {
    this.orders = []
  }
 
  placeOrder(order, id) {
    this.orders.push(id)
    return `You have successfully ordered ${order} (${id})`;
  }
 
  trackOrder(id) {
    return `Your order ${id} will arrive in 20 minutes.`
  }
 
  cancelOrder(id) {
    this.orders = this.orders.filter(order => order.id !== id)
    return `You have canceled your order ${id}`
  }
}
```

To abstract away the methods on the class we can instead use an `execute` method. This method will execute any commands given to it. 

```
class OrderManager {
  constructor() {
    this.orders = [];
  }
 
  execute(command, ...args) {
    return command.execute(this.orders, ...args);
  }
}
```

Finally we want to define the commands we had but in a way that the execute can consume them. 

```
class Command {
  constructor(execute) {
    this.execute = execute;
  }
}
 
function PlaceOrderCommand(order, id) {
  return new Command((orders) => {
    orders.push(id);
    return `You have successfully ordered ${order} (${id})`;
  });
}
 
function CancelOrderCommand(id) {
  return new Command((orders) => {
    orders = orders.filter((order) => order.id !== id);
    return `You have canceled your order ${id}`;
  });
}
 
function TrackOrderCommand(id) {
  return new Command(() => `Your order ${id} will arrive in 20 minutes.`);
}
```

This moves all the commands we could give to that object to their own object, effective decoupling them. Now we can do things like:
```
manager.execute(new PlaceOrderCommand("Pad Thai", "1234"));
manager.execute(new TrackOrderCommand("1234"));
manager.execute(new CancelOrderCommand("1234"));
```

## Tradeoffs
PROS: Beyond decoupling the methods from the overall object, the Command pattern can be useful for queueing commands that should be executed at a specific time. 

CONS: This pattern should only be used in very specific scenarios as it adds a lot of boilerplate to the code. 