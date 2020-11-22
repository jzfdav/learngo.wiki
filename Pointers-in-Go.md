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