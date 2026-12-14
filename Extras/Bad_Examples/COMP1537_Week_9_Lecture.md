---
tags:
  - BCIT
  - CST
  - COMP1537
Date Created: 2026-11-05 09:59
---
# Listening for Events
```
element.addEventListeneer("click", myFunction);
```

# Creating and Adding
Create:
```
const x = document.createElement("tag"); //Note, this line alone doesn't add it to the DOM
x.innerText = "Lorem Ipsum...";
main.appendChild(x)
```

Add:
```
parent.appendChild(childNode);
parent.prependChild(childNode);
referenceNode.after(newNode);
referenceNode.before(newNode);
```
Note, the "Nodes" should be made using the `document.createElement()`.

# Remove, Hide, and Show
```
element.remove()
element.style.display = "block";
element.style.display = "none"; //This CSS property will NOT reserve whitespace, visually the same with .remove()
element.style.visibility = "hidden";
```
jQuery has `show`, `hide`, and `toggle` to change the visibility.

# Traversing the DOM
```
element.parentNode; //Element's direct parent
element.chilren[nodnumber]; //Note, zero based index. if we have [1], it will give the next element.
element.firstElementChild; //first child element
element.lastElementChild; //last child element
element.nextElementSibling; //adjacent sibling
element.previousElementSibling;
```

# Fetch API
```
fetch("https://api.example.com/data")
	.then(response => response.json()) //fulfil is promise is triggerred
	
```

## Demo
```JS
fetch (
	"https:// API LINK GOES HERE"
).then((results1) => { //response from server is stored into a new variable, results1
	return results1.json(); //.json() is a built-in method and returns json for us (but returns another promise!)
})
.then((results2) => { //so we call .then() again for the newly returned promise from .json() and store into results2
	console.log(results2);
	for (const element of results.data.movies) {
		const aMovieElement = document.createElement("div");
		aMovieElement.innerHTML = 
		<img src="$(element.medium_cover_page)" alt=""/>
		$(element.title))
		$(element.year))
	}
})
.catch((error) => { // use if promise is unfulfilled
// note, this .catch() when written this way catches any errors from both .then() calls
	console.log(error);
})
```

```JS
main.innterHTML = ``; // will basically just clear all the HTML. Use at the top to "refresh" everything.
```