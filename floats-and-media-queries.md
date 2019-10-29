floats unlike absolute positioning would style the target so that text would flow naturally around it depending on its direction.

Float syntax

element{
float:right/left;
}

to make divs appear side by side we can use the float style on them and they would stack next to each other given that the side of the parent container is big enough to contain them both side by side. If not they will appear as "block" display.


Media queries are used to define a specific view to the user based on the media device they are using. for example: mobile phone display would be 480px-767px.

media queries syntax

@media (max-width 480px){} // for mobile phone display.

And then whichever CSS that are in the curly braces will apply only when specific screen size is met.