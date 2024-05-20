# Coding Standard for Cake Studio Site Project


## Introduction 
Coding standards help ensure that code is consistent, readable, and maintainable across a project. We will follow the Java(SpringBoot) & HTML coding standards so that we all are able to understand the code while we will doing individually. A coding standard serves as a guideline for the entire team to follow in order to understand the code.
## Coding Standards (Java[SpringBoot]):
## Class-Level Javadoc Comments:

`/**`
` * The AdminController class handles all admin-related HTTP requests.`
` * It provides endpoints for managing categories and products.`
` */ `
## Method-Level Javadoc Comments:

`/**`
`* Handles the GET request for the admin home page.`
`* @return the name of the admin home view`
` */`
## Consistent Naming Conventions: 
`public static String uploadDir = System.getProperty("user.dir") + "/src/main/resources/static/productImages";`

## Dependency Injection: 
The `@Autowired` annotation is used to inject dependencies.<br> 
`@Autowired`<br> 
`CategoryService categoryService;`<br> 
`@Autowired ` <br> 
`ProductService productService;`
## Request Mapping Annotations: 
The use of `@GetMapping` and `@PostMapping` annotations to map HTTP requests to specific handler methods is evident. 

`@GetMapping("/admin")`<br> 
`public String adminHome() {` <br> 
  `  return "adminHome";` <br> 
`}`
## Use of Model Attribute: 
The code uses `@ModelAttribute` and Model to pass data between the controller and the view, adhering to the `MVC` pattern.

`@GetMapping("/admin/categories")`<br>
`public String getCat(Model model) {`<br> 
   ` model.addAttribute("categories", categoryService.getAllCategory());`<br> 
   ` return "categories";`<br> 
`}`
## Error Handling and Redirects:
The code includes basic error handling and redirects to appropriate pages, enhancing the user experience.
`@GetMapping("/admin/categories/update/{id}")`<br> 
`public String updateCat(@PathVariable int id, Model model) { `<br> 
   ` Optional<Category> category `



## Coding Standards (HTML):

### Naming Conventions:
### Doctype:
Always use the minimal, version-less doctype.
#### Example:

`<!doctype html>`

### Validation:
All HTML pages should be checked against the W3C validator to ensure that the markup is correct.

### Self-closing Elements:
All tags must be properly closed. For tags that are self-closing, the forward slash should have one space preceding it.

Example:

`<br />`

### Attributes and Tags:
All tags and attributes must be written in lowercase.

#### Example:

`<img src="image.png">`

### Quotes:
All attributes must have a value, and must use double or single quotes.

#### Example:

`<a href="https://www.html.com">Hello HTML!</a>`

### Indentation:
Use tabs and not spaces. Closing blocks should match the same indentation level as the opening block.

#### Example:

`<div class="myDiv">    `
`<h2>Heading</h2>    `
`<p>Paragraph</p> `
`</div>`

### Comments
It may be more useful to add a comment to the closing tag.

#### Example:

`<div class="jumbotron text-center">`
    `<!-- Content -->`
`</div>`

### Semantic HTML: 
HTML elements are used according to their semantic meaning.
### Example: 
`<nav> <!-- Navigation -->`
`<div> <!-- Container -->`
`<ul> <!-- Unordered List -->`
`<li> <!-- List Item -->`



