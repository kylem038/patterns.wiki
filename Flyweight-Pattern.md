# Flyweight Pattern
When our application needs to create a lot of objects that share similar properties the flyweight pattern becomes useful. Say our application is for a library and maintains a list of books. More often than not the library will have more than just 1 book of the same type in stock. Rather than duplicating the object for the same book we can use the flyweight pattern to create a constructor for those books.

Many books have a unique identifier ("isbn") so when adding a new book we can do the following checks:
```
class Book {
  constructor(title, author, isbn) {
    this.title = title;
    this.author = author;
    this.isbn = isbn;
  }
}

const books = new Map();
 
const createBook = (title, author, isbn) => {
  const existingBook = books.has(isbn);
 
  if (existingBook) {
    return books.get(isbn);
  }
 
  const book = new Book(title, author, isbn);
  books.set(isbn, book);
 
  return book;
};
``` 
First our `createBook` function will check if it already exists in our list of books. If it does we do not want to create a new instance of a book, we simply return the existing entry for that book.

If the book doesn't already exist we create a new instance of the book and set that in our list.

At this point we're able to create a book and check if it exists already, but we haven't covered the case of adding multiples of the same book.

To cover this case we'll create an `addBook` function. This will build on the `createBook` function by either returning the existing copy of a book, or the new instance of a book which does not exist. 

```
const bookList = [];
 
const addBook = (title, author, isbn, availability, sales) => {
  const book = {
    ...createBook(title, author, isbn),
    sales,
    availability,
    isbn,
  };
 
  bookList.push(book);
  return book;
};
```
Here we create a book object which will spread out the object returned from `createBook` as well as any additional properties we need. The main goal here is that the instance of a Book is only created when a new book is added, otherwise we reuse the existing instance of a book. For example if we added many of the same book:

```
addBook("Harry Potter", "JK Rowling", "AB123", false, 100);
addBook("Harry Potter", "JK Rowling", "AB123", true, 50);
addBook("To Kill a Mockingbird", "Harper Lee", "CD345", true, 10);
addBook("To Kill a Mockingbird", "Harper Lee", "CD345", false, 20);
addBook("The Great Gatsby", "F. Scott Fitzgerald", "EF567", false, 20);
```
The result is that we have 3 instances of a Book, but 5 copies of a Book. 

## Use cases
The flyweight pattern is great for managing a huge number of objects that can quickly start eating up memory and reducing performance. This has become a less common pattern as hardware becomes more advanced. Additionally JS can also solve this problem a bit easier with "prototypical inheritance". 
