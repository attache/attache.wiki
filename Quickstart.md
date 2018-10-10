# Getting Started

## Creating an Attache project

The best way to create a new attache project is to use the CLI. Attache can be used with any folder structure you choose, but the CLI generates a lot of boilerplate code for you to take advantage of.

To create a new project from the CLI, navigate to the directory you want to create the project within and run
```bash
attache new -n "[NAME OF YOUR PROJECT]"
```
The `-n` option provides the name of the project, and thus the name of the project's main context type. You can provide the name in snake or camel case. The CLI is smart enough to convert accordingly. When you use the CLI to generate a new project, you will see a folder created whose name is the snake-cased version of the argument passed to `-n`.

## The Todo application
To understand how to use Attache, let's walk through building a small Todo application.

### What's what

First, navigate to a directory inside your `GOPATH` (this is required, Attache isn't set up for modules yet).
Once you're in the directory you want to work from, run
```bash
attache new -n TodoApp
```
You should now see a folder called `todo_app` in the current directory. Let's switch into the new Attache project by running
```bash
cd todo_app
```
Now that we're in our project folder, let's take a look around. Run
```bash
ls -a
# You'll see these files and folders:
#
# .at-conf.json	main.go		secret		web
# .gitignore	models		views
```
What is all this? Well...

1. `.at-conf.json` is a configuration file used by the CLI. It should not be edited.
2. `.gitignore` is your default `gitignore` file. It only contains one entry, `secret`, at this time.
3. `main.go` is where your application is bootstrapped and started, as well as where your main context type is defined. We'll go into more detail later.
4. `models` is an empty directory, but it is where the CLI's `gen` command will generate models. We'll go into more detail later.
5. `secret` is a folder that is not tracked by git. It is safe to store secrets here such as database credentials, session keys, etc. By default, `secret` will contain `schema.sql`, `dev.env`, and `run.sh`.
6. `views` is the root directory for your application's views. It is where the CLI's `gen` command will generate view. We'll go into more detail later.
7. `web` is where the front-end of your application will live. Within `web` are 2 subfolders: `dist` and `src`. `src` has no special meaning to Attache - it is there for your convenience. It is recommended that you write any TypeScript, SASS/LESS, Coffeescript, etc. in this folder. `dist`, on the other hand, is the default directory from which your application will serve static files.

Now that we've taken a look around our project root, let's dive into `main.go` and have a look around. Open up `main.go` with your favorite text editor. You should see something like this:

```go
package main

import (
	"log"
	"net/http"

	// database drivers
	// (remove lines you don't need)
	_ "github.com/go-sql-driver/mysql" // MySQL
	_ "github.com/lib/pq"              // PostgreSQL
	_ "github.com/mattn/go-sqlite3"    // Sqlite3

	// attache
	"github.com/attache/attache"
)

type TodoApp struct {
	// required
	attache.BaseContext

	// capabilities
	attache.DefaultEnvironment
	attache.DefaultFileServer
	attache.DefaultViews
	// attache.DefaultDB // enable database connectivity
	// attache.DefaultSession // enable session storage
}

func (c *TodoApp) Init(w http.ResponseWriter, r *http.Request) {
	/* TODO: initialize context */
}

// GET /
func (c *TodoApp) GET_(w http.ResponseWriter, r *http.Request) {
	c.GET_Index(w, r)
}

// GET /index
func (c *TodoApp) GET_Index(w http.ResponseWriter, r *http.Request) {
	attache.RenderHTML(c, "index")
}

func main() {
	// bootstrap application for context type TodoApp
	app, err := attache.Bootstrap(&TodoApp{})
	if err != nil {
		log.Fatalln(err)
	}

	log.Fatalln(app.Run())
}
```

There's a lot going on here... let's break it down.

#### imports
```go
import (
	"log"
	"net/http"

	// database drivers
	// (remove lines you don't need)
	_ "github.com/go-sql-driver/mysql" // MySQL
	_ "github.com/lib/pq"              // PostgreSQL
	_ "github.com/mattn/go-sqlite3"    // Sqlite3

	// attache
	"github.com/attache/attache"
)
```
Nothing special here. Import `attache`, some database drivers (you can choose from any of the 3, or choose your own), and some core packages.

#### context type
```go
type TodoApp struct {
	// required
	attache.BaseContext

	// capabilities
	attache.DefaultEnvironment
	attache.DefaultFileServer
	attache.DefaultViews
	// attache.DefaultDB // enable database connectivity
	// attache.DefaultSession // enable session storage
}
```
Attache applications are build around your context type. A context type must implement the `attache.Context` interface, which requires that you embed `attache.BaseContext`. It is also required that `attache.BaseContext` be embedded as the first field in your context type, so the CLI generates it this way for you.

Next we have the default capability implementations. Capabilities are optional interfaces that a context type can implement, and each one enables additional functionality for your application. Here are the basics for each one:

1. `HasEnvironment`: auto-loads environment variables at application startup
2. `HasFileServer`: serves static files from a directory
3. `HasViews`: creates a view-cache based on a directory structure
4. `HasDB`: enables database connectivity for your application
5. `HasSession`: enables secure session storage for your application

Attache provides default implementations for each of these, meaning each can be enabled by embedding the default implementation into your context type. Here are the basics for each one:

1. `DefaultEnvironment`: loads environment variables from the file specified in the `ENV_FILE` environment variable, otherwise loads them from `secret/dev.env`
2. `DefaultFileServer`: mounts a static file server under `/web/*` that serves files from `web/dist`
3. `DefaultViews`: builds a view cache from the contents of `views`, as well as provides methods for interacting with this cache
4. `DefaultDB`: connects to a database using environment variables `DB_DRIVER` and `DB_DSN`, as well as provides methods for interacting with this database connection
5. `HasSession`: stores secure session cookies using the secret key stored in environment variable `SESSION_SECRET`

As you can see, the CLI enables `DefaultViews`, `DefaultEnvironment`, and `DefaultFileServer` for you. You can uncomment the remaining lines to enable `DefaultDB` and `DefaultSession` to get this functionality, as well.

Since we're building a Todo application, lets uncomment the line containing `attache.DefaultDB` to enable database connectivity.

#### `Init` method
```go
func (c *TodoApp) Init(w http.ResponseWriter, r *http.Request) {
	/* TODO: initialize context */
}
```

The `Init` method of your context type is called after a new context instance is initialized for each request. You can do whatever custom initialization you want from within this method. It can be empty, but it must be defined.

#### routing methods
```go
// GET /
func (c *TodoApp) GET_() {
	c.GET_Index()
}

// GET /index
func (c *TodoApp) GET_Index() {
	attache.RenderHTML(c, "index")
}
```
Routes are defined as methods on your context type. These methods must follow a naming convention:
- `GET_` methods will handle `GET` requests to the path derived from the method name, `POST_` will handle `POST` requests, etc...
- `ALL_` methods will handle requests for all HTTP methods
- `MOUNT_` methods can return an `http.Handler` which will be mounted under the path derived from the method name
- `GUARD_` methods will be used as middleware for any requests that contain the path segment derived from the method name
- `BEFORE_` or `AFTER_` methods will run immediately before or immediately after the handler for the path derived from the method name. These will only be registered if there is an actual handler defined for the same path
- `PROVIDE_` methods can return a value available for dependency injection. Attache provides some values to start with (like `http.ResponseWriter` and `*http.Request`). However, these are also available via methods on `attache.BaseContext`. We won't be using this feature for our TodoApp, but it is available.

The path for a given method is derived as follows:
1. The prefix (`GET_`, `POST_`, `GUARD_`, `MOUNT_`, etc...) is stripped from the method name
2. The remaining method name is stripped of all remaining `_` characters
3. The remaining method name (camel case) is converted to snake case
4. The remaining method name is converted to a path by replacing all `_` characters with `/`

Some examples:
- `GET_Index` handles GET requests for `/index`
- `ALL_SomeComplexPathname` handles all requests for `/some/complex/pathname`
- `MOUNT_My_custom_mount_path` mounts the returned `http.Handler` to `/mycustommountpath`
- `GUARD_API` will add middleware to `/api`
- `GET_SupportsACRONYMSWell` will handle GET requests for `/supports/acronyms/well`

The single drawback to this method of defining routes is that you cannot have dynamic path segments like `/users/:id`. Instead, you would need to use query parameters like `/users?id=:id`

The two routing methods defined by default in `main.go` are `GET_`, which handles GET requests to `/`, and `GET_Index`, which handles GET requests to `/index`

Inside the `GET_Index`, we have `attache.RenderHTML(c, "index")`. This will render the template within your `views` directory named `index.tpl`, using `c` (the instance of your context type) as the data. We'll talk in more detail about views and the view directory structure later on.

#### `main`
```go
func main() {
	// bootstrap application for context type TodoApp
	app, err := attache.Bootstrap(&TodoApp{})
	if err != nil {
		log.Fatalln(err)
	}

	log.Fatalln(app.Run())
}
```

The `main` function is where we bootstrap and start the application. We call `attache.Bootstrap` with an instance of our context type to build the application's routes and (optionally, if enabled via capabilities) initialize the database, build the view cache, load environment variables, etc...

The bootstrapping operation can fail if you've goofed up naming conventions, don't have the necessary environment variables defined for the default capabilities, the database can't be reached, etc. This method is where the heavy lifting is done to build the route tree and define handlers.

Finally, we call `app.Run`, which will listen on port 8080 for requests. You could also use `RunAt`, `RunWithServer`, or the TLS-enabled versions of all 3, `RunTLS`, `RunAtTLS`, and `RunWithServerTLS`.

Now that we've gone through `main.go`, let's continue examining our project's structure. We have the `models` folder, where `attache gen` will generate models. We have the `views` folder, where `attache gen` will generate views and where you can define your own views. We have `secret` which holds secret information we don't want leaking into a git repo by accident, and `web` where we define the frontend resources for our application.

There's not much to say about `models`, `secret`, or `web` at this point. Let's talk about `views`.

The `views` directory contains your set of server-rendered views. Let's take a look inside:
```bash
ls views
# You should see these files
#
# index.tpl	layout.tpl
```

`layout.tpl` is special - it is the layout in which all other views are rendered. These are just template files compatible with Go's `html/template`, so the `layout.tpl` file can define `block` templates that the views can implement. 

Right now, our `layout.tpl` contains
```html
<!DOCTYPE html>
<html>
    <head>
        <title>{{block "title" .}}TodoApp{{end}}</title>
        {{block "styles" .}}{{end}}
        {{block "scripts" .}}{{end}}
    </head>
    <body>
        {{block "body" .}}
        {{end}}
    </body>
</html>
```

As you can see, we define 3 optional `block` templates: "title", "styles", "scripts", and "body".
Now lets take a look at `index.tpl`

```html
{{define "title"}}Welcome{{end}}
{{define "styles"}}{{end}}
{{define "scripts"}}{{end}}
{{define "body"}}
Welcome to your Attache application!
{{end}}
```

As you can see (again), we're defining content for each of the `block` templates in `layout.tpl`.

The `views` directory can also contain subdirectories. Each subdirectory can define an additional `layout.tpl` which is rendered inside the `layout.tpl` of the parent directory. This nested structure can be as deep as you want.

When Attache builds a view cache from the `views` directory (or whatever directory you've configured via the `HasViews` interface's `CONFIG_Views` method), the views become available based on their name and position in the directory structure. `index.tpl`, for example, is available as `"index"`. If we have a subdirectory named `portal` containing a template called `home.tpl`, it is available in the view cache as `"portal.home"`. If we have a directory called `admin` inside the `portal` directory, and `admin` contains a view called `home.tpl`, it is available in the view cache as `"portal.admin.home"`. Get the idea?

Now that we've seen what's in our project directory, let's start building our Todo app.

### Setting up the database
In order to store our todo records, we need to have a database. For our purposes `sqlite3` will be fine. Let's start by initializing our database.

Run
```bash
sqlite3 secret/app.db
```
and create the following table
```sql
CREATE TABLE todo (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  title VARCHAR(40) NOT NULL,
  description VARCHAR(140) NOT NULL DEFAULT "");
```

Now that we've initialized the database, we need to tell our application how to connect.
Open up `secret/dev.env` in your favorite text editor and update it as follows:
```bash
DB_DRIVER=sqlite3
DB_DSN=secret/app.db
```
Don't forget, we were supposed to have uncommented the line for `attache.DefaultDB` in `main.go` earlier. This is what tells Attache that we want to connect to a database.

That's it. Now our application knows how to connect to our database.

### Generating models, views, and routes

All that's left to do is create the models, views, and routes for our Todo records. Or, if you like efficiency, we could generate them! To do so is pretty easy. Just run
```bash
attache gen -n Todo -f Title -f Description
# You should get the following output
#
# done. files created:
#	models/todo.go
#	todo_routes.go
#	views/todo/create.tpl
#	views/todo/update.tpl
#	views/todo/list.tpl
```

Wow... wait, that was easy. Let's see what that got us.

### Taking it for a test drive
Let's fire up our application and see it in action. Run
```bash
./secret/run.sh
```
If all goes well, we should see the route structure printed in our console, like so
```
======== ROUTES ========
/ [GET]
- /web/ (mounted)
- /todo [DELETE GET POST]
- - /todo/
- - - /todo/new [GET POST]
- - - /todo/list [GET]
- /index [GET]
========================
```

Now we can visit `localhost:8080`. We'll get a simple page with nothing but 
```
Welcome to your Attache application!
```
Our Todos live somewhere else. They live under `/todo`.

Lets start out by creating a new Todo. Visit `localhost:8080/todo/new`.
Enter some information and save. You'll now be redirected to `http://localhost:8080/todo?id=1` to view the newly created record.

We can view a list of all of our Todos by visiting `http://localhost:8080/todo/list`.

That's it. We've built a simple Todo application, just like that.

### What's next?

There's some stuff we didn't cover here, like the `attache.Record` API (what our models implement), the `attache.DefaultSession` capability, the full range of `attache.DB` features, etc.

These items are pretty well documented via [GoDoc](https://godoc.org/github.com/attache/attache).
You can also read the Attache source code and the Attache README. More wiki documentation will be coming soon.