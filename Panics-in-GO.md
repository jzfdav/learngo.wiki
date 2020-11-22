```go
package main

import (
	"fmt"
)

func main() {
	startApp()
}

func startApp() {
	startDB()
}

func startDB() {
	fmt.Println("Starting web server")
	// attempt to start DB
	// retry n times if failed
	panic("DB cannot be started")
	// fmt.Println("Web server started")
}

```