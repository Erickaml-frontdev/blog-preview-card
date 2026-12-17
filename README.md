# Frontend Mentor - Blog preview card

This is a solution to the [Blog preview card challenge on Frontend Mentor]. Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

### Screenshot

![](./src/images/blog-preview-card-mobile.png)
![](./src/images/blog-preview-card-desktop.png)


### Links

- Solution URL: [Blog preview card solution](https://www.frontendmentor.io/solutions/blog-preview-card-with-semantic-html-and-flexbox-1d1V6k4UxI)
- Live Site URL: [Blog preview card on Netlify](https://pj-blog-preview-card.netlify.app/)
- Repository URL: [blog-preview-card on GitHub](https://github.com/Erickaml-frontdev/blog-preview-card)



### Built with

- Semantic HTML5 markup, with an article element and a time element for the publication date
- CSS custom properties are not used yet; colours are written directly in the stylesheet
- Flexbox for centring the card and aligning the author row
- Mobile-first thinking with a fluid card width (width: 100% and max-width: 384px)
- Figtree font from Google Fonts
- A solid offset box shadow and a hover transition on the title


### What I learned

This was my weekly HTML/CSS exercise, and my second Frontend Mentor challenge after the QR code component.
The hardest part for me was putting the right CSS properties on the right elements, and getting the spacing right. I sometimes applied a property to the parent when it belonged to the child, or the other way around, and I had to slow down and think about which element actually needed the margin, padding or gap.
I also learned that a gap value needs a unit, like gap: 12px, otherwise the browser simply ignores it, and that a fixed min-width on the card can make it overflow on very small screens.


```css
.container {
  width: 100%;
  max-width: 384px;
  background: rgb(255, 255, 255);
  border: 1px solid #000;
  border-radius: 20px;
  padding: 24px;
  box-shadow: 8px 8px 0 #000;
}
```


### Continued development

I want to keep practising spacing and layout decisions, and start using CSS custom properties for colours so my stylesheets stay easier to maintain. I also want to check hover and focus states more carefully on interactive elements.


### Useful resources

- [Scrimba Frontend Developer Career Path](https://scrimba.com/) - The path I am following to learn HTML, CSS, JavaScript, and accessibility, module by module.
- [MDN Web Docs](https://developer.mozilla.org/fr/) - My reference when I need to check how a CSS property or an HTML element really works.



## Author

- Github - [@Erickaml-frontdev](https://github.com/Erickaml-frontdev)
- Frontend Mentor - [@Erickaml-frontdev](https://www.frontendmentor.io/profile/Erickaml-frontdev)


## Acknowledgments

Thanks to the Scrimba Frontend Developer Career Path for the foundations, and to the Frontend Mentor community for the challenge and feedback. 
