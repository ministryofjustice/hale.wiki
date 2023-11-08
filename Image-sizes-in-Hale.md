When an image is uploaded to the theme, WordPress generates five versions of the image with the following dimensions:

| Size            | Name         | Cropped | 
| --------------- | ------------ | ------- | 
| Original upload | full         | No      | 
| 150 × 150       | thumbnail    | Yes     | 
| 300 max         | medium       | No      | 
| 768 wide        | medium_large | No      | 
| 1024 max        | large        | No      | 
| 1366 × 683      | hero         | Yes     | 
| 1536 max        | 1536x1536    | No      | 
| 2048            | 2048x2048    | No      | 



These dimensions are generated for every image uploaded but if the image uploaded is smaller than any of these sizes, it will not be able to generate the image to that dimension. Generally, it is better to upload a larger image so it can be resized to cover all sizes.

We can add more sizes to this list however keep in mind the overhead of doing so as every image uploaded gets sized to that new size. So if possible it is better to use sizes we already have. Also, adding a new image size is not retroactive, so it will only apply to images added going forward from when the new size was introduced.