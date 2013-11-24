We used some keywords in comments to identify certain code sections. They all start with _odr_.

#### odr start/end

All modified Refine code is enclosed in these comments:

```

// odr start

// odr end

```

#### odr new

New classes added in Refine namespace are marked with 

```

/** 
   odr new
*/

```

#### odr comment

Comments that were already in Refine and have been changed or added are marked with

```
/**  
   odr comment
*/
```

todo find & replace odr javadoc with odr comment



#### Nullable values

To mark nullable variables we used the @Nullable tag from from JSR-305.  [Latest IDEs](https://blogs.oracle.com/geertjan/entry/netbeans_ide_7_3_knows) can recognize the tag and warn about unchecked null usage. Wherever possible we also marked Refine nullable fields. We consider all the objects as non null unless marked otherwise. todo how to configure default value?

Example usage:

```
@Nullable String s;
```

#### odr dirty 

Not-so-clean code is marked with 

```

// odr dirty

```

#### odr data

Java requires writing tons of useless getters and setters. [Project Lombok](http://projectlombok.org/index.html) with @Data annotations allows avoiding all such boilerplate, so you can write just the field names and have Java compiler generate the getters and setters. Seems black magic, but it is pure Java and doesn't require a custom compiler. Still, Lombok is quite experimental and [can break refactoring](https://code.google.com/p/projectlombok/issues/detail?id=451) in IDEs such as Netbeans 7.4, so for now we only mark in the code @Data candidate classes with simple comments as

```

// odr data

```

In the future we might consider switching to proper Lombok tags.

#### odr todo


