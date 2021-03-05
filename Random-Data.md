```
package main

import (
        "crypto/rand"
        "fmt"
        "io/ioutil"
)

func main() {
        ioutil.WriteFile("random-test-file", []byte(randomString(536870912)), 0644)
}

func randomString(bytesize int) string {
        randomBytes := make([]byte, bytesize)
        rand.Read(randomBytes)
        randomString := fmt.Sprintf("%X", randomBytes)
        return randomString
}
```