How do Processee's features compare with Processing?
I'm glad you asked.
The tables below show [Processing functions](http://processingjs.org/reference/) and their equivalents in Processee, if implemented.

**Program**

Processing | Processee
-----------|----------
`setup` | `processee.setup`
`draw` | `processee.everyFrame`
`loop` | 
`noLoop` | 

**Primitives**

Processing | Processee
-----------|----------
`rect` | `@drawRect` or `@drawSquare`
`ellipse` | `@drawEllipse` or `@drawCircle`
`rectMode` | Not implemented by design
`ellipseMode` | Not implemented by design
`line` | `@drawLine` or `@drawLinesBetween`
`triangle` | `@drawTriangle`
`point` | 
`arc` | 
`quad` | 
`box` | No 3D capability yet
`sphere` | No 3D capability yet
`bezier` | 
`curve` | 

**Canvas**

Processing | Processee
-----------|----------
`fill` | `@fillColor =`
`stroke` | `@strokeColor =`
`background` | `@canvasBackground =`
`size` | `@canvasSize =`
`alpha` | `@transparency =`
`colorMode` | Not implemented by design

**Transforms**

Processing | Processee
-----------|----------
`translate` | `@at`
`rotate` | `@rotatedBy`
`scale` | `@zoom =`
`pushMatrix` and `popMatrix` | Not implemented by design

**Images**

Processing | Processee
-----------|----------
`loadImage` | `@loadImage`
`requestImage` | 
`image` | `@drawImage`
`createImage` | `@makeNewImage`
`imageMode` | Not implemented by design
`loadPixels` | Not implemented by design
`pixels[]` | `@getImagePixel` and `@setImagePixel`
`updatePixels` | Not needed
`set` | `@setImagePixel` if an image is loaded
`get` | `@getImagePixel` if an image is loaded
`blend` | 
`copy` | 
`filter` | `@forEachPixelOf` with your own functions

**Input**

Processing | Processee
-----------|----------
`mouseX` | `@mouse.x`
`mouseY` | `@mouse.y`
`pmouseX` | `@mouse.x` inside an `onMouseMove` event
`pmouseY` | `@mouse.y` inside an `onMouseMove` event
`mouseMoved` | `onMouseMove`
`mouseClicked` | `onClick`
`mouseDragged` | 
`mousePressed` | 
`mouseReleased` | 

**Text**

Processing | Processee
-----------|----------
`text` | 
`textFont` | 
`loadFont` | 
`textMode` | 
`textSize` | 
`textWidth` | 
`textAlign` | 
