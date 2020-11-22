Pointers in Go are used to make your code more efficient. There is no pointer arithmetic in Go. 
Pointers pass variables by reference to other functions so that copies of the variables are not created in memory.

When not using pointers, variables are passed by value to other functions. This creates a copy of that variable in memory, resulting in duplication or redundancy. As long as we deal with primitive or light-weight objects in memory, passing by value is fine.

But for heavy-weight objects, you should use pass by references or "Pointers".
The difference is minor syntactically but gives huge performance benefits.


```go
package main

import (
	"fmt"
)

func main() {
	var firstName = "Ansu"

	var pfn *string = &firstName // without *
	changeName(pfn) // without * 

	fmt.Println("Final output:", firstName)
	fmt.Println(*pfn) // with * 
}

func changeName(name *string) { // without *
	*name = *name + " Miriam" // with *
}

```