#Reflection
##Audience and Design
My page was made towards people who are planning to travel to japan and want to see a more modern city. When I was making my layout of the website in figma I did not round the images trying to represent a more modern archetecture type look. In my figma I had lines on the corners of the images and the button on the hero image but when trying to implement it on the html and css, I could not get it to work out how I wanted it to so i ditched that idea.
##Flexbox and Grid
I used the flexbox on the box containing the interactive button and description on the hero image. I used flexbox here since the items stack on top of each other and I thought that position absolute is perfect for stacking them. I used grid on all of the other sections that have multiple elements needed to be put side by side or vertically since using fr is quicker and easier than moving them manually.
##Responsive behavior
```css
@media (max-width: 391px) {
    .index-nav{
    display: grid;
    }

    p{
      font-size: 24px !important; 
    }
```
I put the max-width at 391px because for some reason it did not change at 390px when I set the max-width to be 390px. In my p tag when I first set it just to 24px it did not change and when I looked at the inspect, it was crossed out. When I searched it up, the !important was able to put full priority to that specific value so I used it on all of the values that were overwritten.
##Accessibility
When I was making the text on the hero image, I was originaly using black text but it would be hard to read on certain words so I made it white but the background it the sky so the top words will become illegible. To fix this problem I did the same thing that I did on the FCZ reptile house figma and ended up putting a black box at 60% opacity with white text on top.
##Problem solving
One problem that I had was when I was making the media query for 390px, all of the images would be pushed to the left of the screen. I spent over 30 minuts trying to figure it out and it ended up being because the cards were not being sorted in rows but still in columns making everything else but the cards to be pushed to the side of the sreen while the cards still took up all of the space.