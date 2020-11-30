Original Discussion [Link](https://github.com/nus-cs2030/2021-s1/issues/180)

Optional Javadocs API: https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/util/Optional.html

# Description
I personally felt that the descriptions are pretty cryptic and hard to understand, so much so that it was easier for me to understand by reading OpenJDK's source code. So I hope this ELI5 might be useful for others like me.

Official description of Optional.map:
> If a value is present, returns an Optional describing (as if by ofNullable(T)) the result of applying the given mapping function to the value, otherwise returns an empty Optional.

Official description of Optional.flatMap:
> If a value is present, returns the result of applying the given Optional-bearing mapping function to the value, otherwise returns an empty Optional.

ELI5 description of Optional.map:
> Let us have `Optional<MyClass> myOp`.
`myOp.map` is meant to take in a function that does not return an Optional.
If there is a value inside the myOp, apply the function to the value.
Since we do not know if the result of the function will *chibabom or not, we wrap the result in an Optional for safety.
If there is no value inside the myOp, we return and empty Optional.

ELI5 description of Optional.flatMap:

> Let us have `Optional<MyClass> myOp`.
`myOp.flatMap` is meant to take in a function that already returns an Optional.
As a matter of fact, it will not compile if the mapper function does not return an Optional.
If there is a value inside the myOp, apply the function to the value.
Since we know that the function already returns an Optional, there is no fear that it will *chibabom.
Therefore wrapping the result in another Optional is redundant, and we can return it directly.
If there is no value inside the myOp, we return and empty Optional.

*chibabom = explode, 爆炸, null value, invalid value, throw error

## Topic: 
Optional, Optional.map, Optional.flatMap

## Screenshots (if any): 
OpenJDK's Optional.map and Optional.flatMap source code:
![image](https://user-images.githubusercontent.com/13763067/95670837-e8aaca00-0bc2-11eb-9769-7142a25bd229.png)


Comic Representation:
![flatMap_vs_map](https://user-images.githubusercontent.com/13763067/100538627-d4eb1e00-326b-11eb-8f10-67a5120ffdd8.png)