When an image is uploaded to the theme, WordPress generates several versions of the image with the following dimensions:

| Size            | Name         | Crops   | Added by |
| --------------- | ------------ | ------- | ----------- |
| Original upload | full         |         |             |
| 150 × 150       | thumbnail    | Yes     | WordPress   |
| 300             | medium       |         | WordPress   |
| 768 wide        | medium_large |         | WordPress   |
| 960 × 540       |              | Yes     | Hale (us)   |
| 1024            | large        |         | WordPress   |
| 1366 × 683      | hero         | Yes     | Hale (us)   |
| 1536            | 1536x1536    |         | WordPress   |
| 2048            | 2048x2048    |         | WordPress   |



These dimensions are generated for every image uploaded but if the image uploaded is smaller than any of these sizes, it will not be able to generate the image to that dimension. Generally, it is better to upload a larger image so it can be resized to cover all sizes.

We can add more sizes to this list however keep in mind the overhead of doing so as every image uploaded gets sized to that new size. So if possible it is better to use sizes we already have. Also, adding a new image size is not retroactive, so it will only apply to images added going forward from when the new size was introduced.