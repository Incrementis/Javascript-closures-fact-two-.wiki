# Welcome to the Javascript-closures-fact-two- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript-Repositories">project!</a></sub>

[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-closures-fact-one-/wiki)|
[NEXT PROJECT  :arrow_forward: ](https://github.com/Incrementis/Javascript-closures-fact-three-/wiki)
***

Closures are not supported in all programming languages, but they are in Javascript. It seems to understand them, it is necessary to look at three facts about closures.

This is the second one and the others can be found here:

* [Fact One](https://github.com/Incrementis/Javascript-closures-fact-one-)
* [Fact Three](https://github.com/Incrementis/Javascript-closures-fact-three-)

Fact two says that a variable which is defined in an outer function can be refered and ultimately used by inner functions even after the outer function has already returned. For example

```javascript
function anyOutsideFunction()
{
    var varOutside = "Hello";

    function anyInsideFunction(anyVariable)
    {
        return varOutside + " " + anyVariable;
    }

    return anyInsideFunction;
}

var Hello = anyOutsideFunction();

console.log(Hello("World!"));//Outputs "Hello World!"
```

## Content
The user interaction part should look like the content as seen below by starting "**index.html**" in a web browser.

![ERROR: No image found!](https://github.com/Incrementis/Javascript-closures-fact-two-/blob/master/wiki_images/Figure1.jpg)

The essential part of the program relevant to fact two is found in "**closures.js**".

The colored areas are just for a better readability in the wiki and are not part of the content. To use the project just download the files and execute "**index.html**". Note that all files should be placed in the same folder so that the functionality of the code is guaranteed.
