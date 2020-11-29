PECS (aka Get and Put principle)

Take AY17/18 Sem 2 Final Part I 2. as an example:

* ```pieces.add(new Queen());``` (put)                  
Consider a storage box with all kinds of toys, which is ```List<? super ChessPiece>```. We can definitely **add** chess pieces “like Queen” into the storage box; however, we are not sure what we can **get** from the storage box (maybe even not a chess piece).

* ```ChessPiece p = pieces.remove(0);``` (get)              
Imagine here are some “Queen” chess pieces, which is ```List<? extends ChessPiece>```. From this declaration, we only know it’s a collection of a particular kind of chess pieces, but from the declaration, we don’t really know what is in it. If we can **get** from that list, we can definitely get a chess piece; however, we cannot **add** to it, since we might try to add a “King” into a bunch of “Queen”.

More Information: https://stackoverflow.com/questions/2723397/what-is-pecs-producer-extends-consumer-super