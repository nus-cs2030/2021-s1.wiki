### Question 1 Polymorphism
```
1
5
3
4
```

```
3
1
3
1
```

```
5
3
1
3
```

### Question 2 Stack and Heap 
``` 
Account a1 = new Account("James");
Account a2 = new Account("William");
Transaction t = new Transaction(a1, a2, 37.3);
Bank b = new Bank();
b.doTransfer(t);
```
```
Addressee a = new Addressee("John". "13 Computing Drive");
Parcel p = new Parcel(a);
Courier c = new Courier(p);
Depot d = new Depot();
d.outForDelivery(c);
```

```
Library lib = new Library();
Book bk = new Book("Book Title", "Sam");
Borrower br = new Borrower("John", 1234);
lib.loanBook(bk, br)
```