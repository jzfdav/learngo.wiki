```go
package main

func main() {
	i := []int{10, 20, 30, 40}
	for id, el := range i {
		println(id, el)
	}

	names := map[string]string{"Ansu": "Miriam", "Judy": "Ann"}

	for f, l := range names {
		println(f, l)
	}
}
```