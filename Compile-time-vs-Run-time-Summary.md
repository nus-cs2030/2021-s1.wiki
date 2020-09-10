|          | Compile-time                                                       | Run-time                                                  |
|----------|--------------------------------------------------------------------|-----------------------------------------------------------|
| Type     | Left hand side of the assignment,<br>fixed upon declaration        | Right hand side of the assignment,<br>vary as program runs|
| Binding  | Static                                                             | Dynamic                                                   |
| Control  | Restricts methods that can be called based on compile-time type    | Methods to invoke are determined during run-time          |
| Check for| Method overloading,<br> more specific method will be invoked       | Method overriding,<br> overridden method will never be invoked|                                         