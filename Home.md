# Scroll Accordion Animation

![](https://media.giphy.com/media/3o7527yenw2I4kwVi0/giphy.gif)

## Requirements

* Scroll Magic [__Link__](http://scrollmagic.io/)
* JQuery(Without a doubt)
* Maths :alien:

## Step 1

Create a child and parent component in HTML, the child component is the one with animation and the parent is twice the length of the viewport or more. We want to use Scroll magic to make the child stick to the parent's layout. 

This creates an effect that makes the user feel like his viewport is fixed, but the parent is in fact scrolling. The background color of the parent must be consistent.


```
<div class = "parent">
    <div class = "child" id = "child">
    </div>
</div>
```
<p align="center">
  <b>main.html</b><br>
</p>

```
.parent{
    width:100%;
    height:200vh;
    display: block;
}

.child{
    display:block;
    width:100%;
    float:left;
}
```
<p align="center">
  <b>style.css</b><br>
</p>

```
$(document).ready(function(){
    $("#child").stick_in_parent();
});
```
<p align="center">
  <b>bring_it_to_life.js</b><br>
</p>

## Step 2

