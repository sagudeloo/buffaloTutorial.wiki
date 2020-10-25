# Buffalo tutorial

In this tutorial we are going to build a basic application to understand the basics of Buffalo

## Step 1: set up the project

Buffalo have a command to initialize a new project, all buffalo projects needs to be in the $GOPATH directory

Syntax:

`buffalo new [name]`

For this tutorial we are going to call the project "tutorial"

Example:

`buffalo new tutorial`

After finish the execution your have an structure like this

```textile
tutorial/
├── actions
├── assets
├── config
├── database.yml
├── Dockerfile
├── fixtures
├── go.mod
├── go.sum
├── grifts
├── inflections.json
├── locales
├── main.go
├── migrations
├── models
├── node_modules
├── package.json
├── postcss.config.js
├── public
├── README.md
├── templates
├── tmp
├── webpack.config.js
└── yarn.lock
```

Before start up the project we need set up the project database, but buffalo do this for us

`buffalo pop create -a`

pop is the ORM of buffalo, that help with the creation, an interaction with our database,

Now we can start up the server using `buffalo dev`, to look it you can write 127.0.0.1:3000 in your browser, if you didn't have problems in the process then the page has to seen like this

![](/home/sagudeloo/Projects/buffaloTutorial.wiki/image1.png)

## Step 2: create a resource

Buffalo helps us to develop a web application and also it helps to implement MVC (Model-View-Controller) as a desing pattern.

For the next step we are going to create a CRUD using a buffalo resource generator.

Syntax:

`buffalo generate resource [name]`

Example: 

`buffalo generate resource experience title description`

This command help to create the corresponding Model, View and Controller to each entity in our software. The element after the resource name will be created as attributes of this resource

After finish the command execution in your project will be created the next files

```
templates/experiences/
actions/experiences.go
actions/experiences_test.go
locales/experiences.en-us.yaml
models/experience.go
models/experience_test.go
migrations/20201024031012_create_experiences.up.fizz
migrations/20201024031012_create_experiences.down.fizz
```

Also that command will create a the reference for routing the resource controllers in `actions/app.go`

After setting up the resource we need to use the migration tool to make the changes in the database.

Syntax:

`buffalo db migrate up`

This command will create the tables in your database schema that your resources needs

Now we can start the server again and your page has to seen like this

![](GIF1.gif)

## Step 3: Customize a resource

Now we are going to customize the resource template.

You can customize the template to render whatever you want, but now we are going to modify how to show the experiences.

In buffalo you can use any bootstrap class to give the style to your page

A table isn't  the best layout to show your experience, then we will replace it with a card for each experience.

The code of the table is written in `templates/experiences/index.plush.html`, then there is where we need to do the modifications.

With the next code we will show cards instead of a table, but we need fill the card with the data from the table

```html
<div class="row row-cols-1 row-cols-md-2">
  <%= for (experience) in experiences { %>
    <div class="col mb-4">
      <div class="card h-100 shadow p-3 mb-5 bg-white rounded">
        <div class="card-body mh-100">
          <h5 class="card-title"><%= experience.Title %></h5>
          <p class="card-text"><%= experience.Description %></p>
          <div class="btn-group align-self-end" role="group">
            <%= linkTo(experiencePath({ experience_id: experience.ID }), {class: "btn btn-info", body: "View"}) %>
            <%= linkTo(editExperiencePath({ experience_id: experience.ID }), {class: "btn btn-warning", body: "Edit"}) %>
            <%= linkTo(experiencePath({ experience_id: experience.ID }), {class: "btn btn-danger", "data-method": "DELETE", "data-confirm": "Are you sure?", body: "Destroy"}) %>
          </div>  
        </div>
      </div>
    </div>
  <% } %>
</div>
```

![](GIF3.gif)

and if you didn't have any error your page has to seen like this

![GIF2.gif](GIF2.gif)

## Step 3: Adding a partial HTML element

In buffalo you can add a partial HTML code to your template, the partial HTML are defined in `templates/` and the name started with underscore "_"

To make the example we are going to add a jumbotron component from bootstrap.

First we need to create the file `templates/_jumbotron.plush.html` and there use the next code

```html
<div class="jumbotron jumbotron-fluid">
    <div class="container container-fluid text-center">
        <h1 class="display-4">Your Name</h1>
        <p class="lead">Your Profession</p>
    </div>
</div>
```

you will replace your data in "Your Name" an "Your Profession".

After create the partial component we need insert it in the body of our application template with the next line `<%= partial("jumbotron.html") %>`

![](GIF4.gif)

## Step 4: Redirect a page

Maybe you are thinking Why is the index page so strange?  but we can modify the index page too, it is like modify the experience page.

Currently we don't use the index page, then we are going to redirect this to the experience page, we can do it modifying `actions/home.go`, we are going to replace the return statement with the next line `return c.Render(http.StatusOK, r.HTML("index.html"))`

![](GIF5.gif)

## Finish

If you nailed it in every step then your page will have to be seen kind of this

![](GIF6.gif)
