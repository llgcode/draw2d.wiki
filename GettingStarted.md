## Getting Started
see http://code.google.com/p/draw2d/source/browse/cmd/gettingStarted.go

Writing to a png file

```go
package main

import (
        "bufio"
        "fmt"
        "log"
        "os"

        "github/llgcode/draw2d"
        "image"
        "image/png"
)

func saveToPngFile(filePath string, m image.Image) error {
    // Create the file
        f, err := os.Create(filePath)
        if err != nil {
                return err
        }
        defer f.Close()
        // Create Writer from file
        b := bufio.NewWriter(f)
        // Write the image into the buffer
        err = png.Encode(b, m)
        if err != nil {
                return err
        }
        err = b.Flush()
        if err != nil {
                return err
        }
        return nil
}

func main() {
        i := image.NewRGBA(image.Rect(0, 0, 200, 200))
        gc := draw2d.NewGraphicContext(i)
        gc.MoveTo(10.0, 10.0)
        gc.LineTo(100.0, 10.0)
        gc.Stroke()
        filePath := "TestPath.png"
        saveToPngFile(filePath, i)
        fmt.Printf("Wrote %s OK.\n", filePath)
}


```

# Where to go next #
Now you are ready to start using the draw2d package. Go to [Samples](Samples.md) or [GettingStartedGUI](GettingStartedGUI.md).
