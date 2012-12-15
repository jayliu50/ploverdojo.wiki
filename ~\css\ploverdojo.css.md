This is the style sheet for the main landing page of Plover Dojo. 

<br />

File Dependencies
-----------------
### Files that this file needs
* None

### Files that need this file
* [[ ~\templates\ploverdojo.html ]]

<br />

Code Details
------------
We first create styles for all the topics. We select all elements with the `.` class selector 
```css
.topic {
}
```

Within that, we'll make each topic have a white partially-transparent background
```css
  background:rgba(255, 255, 255, 0.618); 
```

Then we'll put a border around each topic
```css
  border-color:black;
  border-style:solid;
  border-width:2px;
```

Specify font information
```css
  font-size:16px;
```

Add a little padding so the text doesn't feel so cramped
```css
  padding:16px;
```

Give them absolute positioning so we can move them around where ever we want
```css
  position:absolute;
```

And make sure to center our text
```css
  text-align:center;
```

Then we select each individual topic and position them where we want them to approximate the location in the concept map created by Mirabai and Mel Chua
```css
#[topic_id] {
  left:###px;
  top:###px;
}
```

<br />

Helpful Links
-------------
### CSS
* [w3schools' CSS Tutorials](http://www.w3schools.com/css/)
* [w3schools' CSS3 Tutorial](http://www.w3schools.com/css3/default.asp)
* [w3schools' CSS Reference](http://www.w3schools.com/cssref/default.asp)
* [Modernizr](http://modernizr.com/)

### Usability
* [Usability Guidelines](http://www.usability.gov/)