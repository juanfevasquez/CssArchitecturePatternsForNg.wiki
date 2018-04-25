# Base Css Concepts

[Previous Chapter](https://github.com/juanfevasquez/CssArchitecturePatternsForNg/wiki/01-Intro-to-Css-Architecture-Patterns-for-Angular)

When you work with Angular, you have to take care of a lot of things.  You're dealing with life cycles, data, events, state change, forms, observables, etc.  Angular is huge and you don't want to add more complexity to the workflow.
Luckily for you, Angular handles css pretty well and luckily for any developer who doesn't understand a lot about css, css is pretty simple to work with because you can write bad css and still make it work.  You're even more lucky when you don't have any time at all and you just need a css-ready library that solves it all.  We have lots of options: ngxBootstrap, Material, MUI, etc.

It seems we are pretty lucky because it seems we don't need to worry about css since:
- It's easy to use.
- Write bad css and it still works.
- There are dozens of libraries that do everything for you.
- Angular solves the issue about encapsulating css.

**Why then...* is working with css such a pain?

It is a pain specially when your client is strict about how her brand is exposed on the web.  When the client provides guidelines on how the app should look, interact and feel, giving a plus on the visual experience, your plan to use a 3rd party framework goes down the toilet.  And your bad css starts presenting issues because it doesn't look ok in Firefox or Safari.  And Angular doesn't seem to solve the encapsulation issues because there's an !important statement on the global styles.

What can we do then?

The solution is to understand some concepts about css and then understand how Angular works with css.  This way we can use the libraries, frameworks and tools available in a very efficient way.  On top of this knowledge we add naming conventions and some way of organizing your css, and you end up with a very solid architecture for your css, turning your style management into a strength of your project.

Our main concept to learn is specificity:

## CSS Specificity.  

Have you ever wondered how css makes the decision on what styles to apply when there are different declarations pointing to the same object?

Let's see the following piece of html (you can check the [pen here](https://codepen.io/juanfevasquez/pen/BxoLzR) *spoiler alert though):
```html
<ul class="menu-list">
  <li class="menu-item">
    <a class="link active">Home</a>
  </li>
  <li class="menu-item">
    <a class="link">Services</a>
  </li>
  <li class="menu-item">
    <a class="link">Contact</a>
  </li>
</ul>
```
We want to add some color to our .active link, and we have the following declarations.  Which one wins?
```css
.menu-list .menu-item .active {
  color: green;
}

.menu-list li a.active {
  color: red;
}

.menu-list li.menu-item a.active {
  color: grey;
}

ul.menu-list a.active {
  color: orange;
}
```

You don't know the answer yet?  Don't worry, you'll understand why the color for the .active link will become **grey**

When there are different declarations pointing to the same element, css has a decision to make. Css starts adding "points" to how we declared the selector.

- For every type selector (any tag, like a, div, p, span) or ::pseudo-element it will give 1 point to the declaration.
- For every class selector (.active) or attribute selector, it will give 10 points to the declaration.
- For every id selector (#id), it will give 100 points, nice!
- For every style added inline (style="{color: red;}"), it will give an impressive 1000 points!

Now play for a bit and check how many points are per declaration on our previous example.  You'll see that the one that uses color: grey has the highest score: 32 (3 class selectors + 2 type selectors = 32 total points).  That's css specificity!!

## Cascading & Inheritance

Not every decision css makes about what style to apply is based sorely on specificity.  There are more things here.
One is Cascading.  Cascading is a concept completely related to how you write your css, meaning, the further down a declaration is in your stylesheet, the stronger it becomes.  
And Inheritance means that if I had previously added some styles to a particular element, these won't disappear.  They will be part of the element forever because they start to inherit **everything** you throw at them.

Let's check cascading in action from the same [codepen](https://codepen.io/juanfevasquez/pen/BxoLzR) I created





[Next Chapter](https://github.com/juanfevasquez/CssArchitecturePatternsForNg/wiki/03-Naming-Conventions)