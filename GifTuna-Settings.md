## Output Options

### Dimensions
The output dimensions for the gif. The default is to match the source input.

### Lock Aspect
This will scale the output size proportionally, and maintain the aspect of the source video.

### FPS
The desired frame-rate of the exported gif. The default is to match the source input.

## Dither Options
### Dither
This turns bayer dithering on or off altogether. 

### Dither Grid
Sets the scale of the dither pattern (how much of the crosshatch pattern is visible). A low value means more visible pattern for less banding, and higher value means less visible pattern at the cost of more banding.

[[Palette Mode|palette-mode]] 
### Palette Mode
`Full`
Compute full frame histograms for the entire file.

`Frame Difference`
Compute histograms only for the part that differs from previous frame. This might be relevant to give more importance to the moving part of your input if the background is static.

### Changing Rectangle
When enabled, only the changing rectangle will be reprocessed. This is similar to GIF cropping/offsetting compression mechanism. This option can be useful for speed if only a part of the image is changing, and has use cases such as limiting the scope of the error diffusal dither to the rectangle that bounds the moving scene (it leads to more deterministic output if the scene doesn’t change much, and as a result less moving noise and better GIF compression).
