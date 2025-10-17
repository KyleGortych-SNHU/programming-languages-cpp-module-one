# programming-languages-cpp-module-one
Programming languages class with C++ module 1.

## Basic Hello World in Java & C++

```java
// using javadoc style

/**
 * Simple Hello Wrold test for java
 *
 * @author Kyle Gortych
 * @since 9/7/25
 */

public class HelloWorld {
   public static void main(String[] args) {
       System.out.println("Hello World!");
   }
}
```

```cpp
#include <iostream>

// using Doxygen style

/**
 * @brief Simple Hello Wrold test for C++
 *
 * @author Kyle Gortych
 * @date 2025-09-07
 */

int main() {
  std::cout << "Hello World!";
  return 0;
}
```

Compile and run files

```sh
g++ hello.cpp -o hello && javac hello.java

./hello
Hello World!

java hello
Hello World!
```
