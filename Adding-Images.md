#### 1. Add image to /image folder

#### 2. Create d3 object

In sections.js, go to function `setupVIis()`

Create a d3 object in the form:
- Be sure to replace the two instances of "example-image" with a unique name corresponding to your image
- Be sure to replace the href link to the name of your image file

```javascript
    g.append('svg:image')
      .attr('class', 'title example-image highlight') //Change <example-image> to a unique name
      .attr('x', width / 3)
      .attr('y', 0)
      .attr("width", width/2)
      .attr("height", height/1.5)
      .attr("xlink:href", "images/example.jpg");

    g.selectAll('.example-image') // This is how the image is called (based on the unique name)
      .attr('opacity', 0);
```

#### 3. Create an activation function

in `sections.js` setupSections()

Create an activation function in the form

`activateFunctions[1] = showExampleImage;` 

The itterator, in this case 1, should be the latest number

#### 4. Create the fading effects based on the activation function

```javascript
  function showExampleImage() {
    // Remove opacity of previous object (user scrolling down)
    g.selectAll('.openvis-title')
      .transition()
      .duration(0)
      .attr('opacity', 0);

    // Remove opacity of next object (user scrolling up)
    g.selectAll('.well-image')
      .transition()
      .duration(0)
      .attr('opacity', 0);

    // Show Image we want to show
    g.selectAll('.example-image')
      .transition()
      .duration(600)
      .attr('opacity', 1.0);
  }
  }

```
