* prerequisite: HTML, CSS, JS
* select and append methods of d3 object
```
d3.select('body').append('p').text('Hello World');
```
* style method to apply css styles
```
d3.select("body")
  .append('p')
  .style("color", "red")
  .text('Hello World');
```
* attr() function used to manipulate attribute of an element
```

```

* we need to use a container (SVG) for drawing element(shapes)

### Basic SVG Shapes
```
var canvas = d3.select('body')
              .append('svg')
              .attr("width", 700)
              .attr("height", 500)
              .style("background", "#ededed");

var circle = canvas.append("circle")
              .attr("cx", 100)
              .attr("cy", 100)
              .attr("r", 75)
              .attr("fill", "red");

var rect = canvas.append("rect")
            .attr("width", 100)
            .attr("height", 50);

var line = canvas.append("line")
            .attr("x1", 100)
            .attr("y1", 20)
            .attr("x2", 10)
            .attr("y2", 400)
            .attr("stroke", "green")
            .attr("stroke-width", 5);
```

### Visualizing Data
* take an array var = [20, 30, 50, 110]
* we drawing a bar chart using this data.
```
var dataArr = [20, 30, 50, 60]; //data

var canvas = d3.select('body')
              .append('svg')
              .attr("width", 700)
              .attr("height", 500)
              .style("background", "#ededed");

var bars = canvas.selectAll('rect') //select empty rect
            .data(dataArr) //fill data
            .enter() // for each data
              .append('rect')  //append a rect
              .attr("width", function(d) {return d * 10}) //adding attributes
              .attr("height", 50)
              .attr("y", function(d, i) {return i * 100});
```

### Scales
* d3.scale.linear() 
* in d3 v4 - d3.sclaeLinear()
```
var dataArr = [20, 30, 50, 600];

var width = 700;
var height = 500;

var scaleWidth = d3.scaleLinear()
                  .domain([0, 600]) //min and max value of data
                  .range([0, width]); //range of container

var canvas = d3.select('body')
              .append('svg')
              .attr("width", width)
              .attr("height", height)
              .style("background", "#ededed");

var bars = canvas.selectAll('rect')
            .data(dataArr)
            .enter()
              .append('rect')
              .attr("width", function(d) {return scaleWidth(d)})
              .attr("height", 50)
              .attr('fill', 'red')
              .attr("y", function(d, i) {return i * 100});
```