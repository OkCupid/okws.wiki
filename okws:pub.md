# The OKWS "Pub" Language

The OKWS publishing system is a way for programmers to separate their C++ code and their HTML, and to keep the HTML on the file system where it's most convenient to manage.  There are two sides to this system, then:

  * **C++ bindings** - in your OKWS services, you'll use these to read HTML templates off the file system, parse them, and publish them.  
  * **The templates themselves** - OKWS templates look a lot like HTML, JS, CSS, or whatever else you're trying to publish, but with some important differences and enhancements.

The first half of this document covers the template language (its enhancements), and the second half covers the C++ bindings.

## Template Language

### Understading HTML Mode and Pub Mode

All the text in your pub documents can be classified into two regions. We say those regions are in _HTML Mode_ and _Pub Mode_.  HTML mode is where you find normal HTML and variable substitution.  Pub mode is where you find all advanced pub logic.

_Pub Mode_ is activated with the `{% .. %}` closing markers.  For example:

```html
This is some normal text
{% 
     include("somefile1.html")
     include("somefile2.html")
%}
```

Inside pub mode, some commands -- covered later in detail -- switch back into HTML mode, using the double curly brace markers.

```python
{%
   if(x==1) {{ This is some normal text }}
   include("somefile.html")
%}
```

The HTML mode inside the double curly braces is just as powerful as the top-level HTML mode. So it, too, can switch back into Pub Mode, with yet another `{% .. %}` region.  You can nest arbitrarily deep:

```ruby 
{%
    if(x==1) {{
         This text will be output if x == 1.
         {%  if (y==1) {{ This text will be output if x == 1 and y == 1. }} %}         
    }}
    include("somefile.html")
%}
```

### Variable Substitution

Inside HTML Mode,

   %{X}

is interpreted as a variable that should be resolved at runtime. A practical example:

```html
Welcome home, %{screenname}. You're %{age} years old.
```

Inside Pub mode, variables should not be wrapped in `%{}`.

```python
{%
    if (age > 18) {{ You're an adult because you're %{age} years old. }}
%}
```
 

Variables can be set either in the C++ side of things -- passed along in calls to pub -- or elsewhere in the HTML templates, which we'll get to in a little while.

### Variables as objects

In earlier versions of pub, a template var could only be resolved to a _string_, an _integer_, a _float_, or _NULL_ (when unset).  However, in pub3 a var may be any of those things, or an _array_ of other vars, or a _dictionary_ of key-value pairs, where the key is a string, and the value is another var.  Those familiar with JavaScript Object Notation or Python should be at home with this kind of object representation:

```python
user : {
     name : "maxwell",
     age : 22,
     emails : ["supermax@maxk.org", "submin@maxk.org"],
     pi : 3.14
}
```

In pub3 `%{user}` might very well be an object such as the one above.  If you try to print `%{user}` in your HTML, Pub will output object notation as exampled above.  However, most likely you'll want to use the components, like so:

```html
Hi, %{user.name}, welcome back.  
Your primary email address is %{user.emails[0]}.  
On your world, pi is ${user.pi}.
```

With associative arrays, you can use either dot notation or array notation:
  
   Hi, %{user["name"]}, a.k.a., %{user.name}.

Later in this doc we'll cover looping (iterating) over arrays.

### Including Other Templates

Templates can include each other much like the old Server-Side Includes (SSIs) of yore.  The syntax is:

```python
{% include (<filename> [, dictionary assignments ]) %}
```

Here's a simple example:

```python
{% include("header.html") %}
```

And here's an example that sets a var in the included file:

```python
{% include("header.html", { bodystyle : "old-fashioned" }) %}
```

Inside header.html, we might see something like this:

```html
<body class="%{bodystyle}">
```

What's going on here?  The `include` command asks the runtime system to suck in the file `subfile.html` (in the same directory as the current template) and while so doing, to substitute all instances of `%{bodystyle}` for ``old-fashioned'' in the included template.  Of course, templates can be nested, and there are checks at runtime to make sure there are no circular inclusions.  Note it's possible to have assignments of the form:

```python
{% include("subfile.html", { "X" : "some%{foo}bar" }) %} 
```
 
That is, the _value_ half of a name-value pair can have interesting resolutions in it too. Also useful, the filename of the include can also be dynamic:

```python
{% include("subfile.%{LANG}.html", { "X" : "some%{foo}bar" }) %} 
```

This is useful, for instance, when displaying pages in different languages based on user preferences, etc.

### Conditionals

#### The ''If'' Statement

Pub supports the ``if`` statement, which expects a series of conditionals and then output. It's best thought of as a series of if, else, else, etc. statements:

```python
   {% if (cond1) {{ output1 }}
      elif   (cond2) {{ output2 }}
      elif   (cond3) {{ output3 }}
      ...etc. 
      else {{ output4 }}
     %}
```

As soon as a condition is met, the appropriate pub code is executed, and the `if` statement ends. Here's an example:

```python
   {% if   (user.age < 18) {{ Major burns, minor! }}
      elif (user.age < 22) {{ Welcome to college. }}
      elif (user.age < 30) {{ Get a job! }}
      elif (user.age > 65) {{ Relax... }}
      else {{ You're working for the man. }} %}
```

A default case (collected with ''true'' above) is not necessary.

Boolean logic is supported in conditionals:

```python
{% if (user.age < 18 && user.gender == "female") {{ Jailbait! }} %}
```

Boolean operators can be strung together, and order of operation can be controlled through parentheses:

```python
{% if ( (a < 12 && b >= 10) || c == "foo") {{ Awesome. }} %}
```

Vars that are NULL (i.e., they haven't been set or failed a lookup) will fail comparisons and make messy warnings.  You *can* test  whether a variable is null without generating a warning:

```python
{% if (isnull(A)) {{ "A" is not set. }} %}
```

#### Double Curly Braces or Single Curly Braces in Conditionals

Double curly braces switch you back to HTML mode:

```python
{% if (is_logged_in) 
   {{ You are logged in!!! }} %}
```
Single curly braces keep you in Pub Mode:

```python  
{% if (is_logged_in) {
      include("logged_in_header.html") 
   } %}
```
Of course you can still switch modes inside either:

```python
{% if (is_logged_in) 
   {{ You are logged in!!! 
         {% include ("logged_in_header.html") %}
   }} %}
```

### Declaring Variables with `globals {}`

You can update or create a var within a template with the ''globals'' construct.

```python
{% globals { <assignment1> [,<assignment2>, <assignment3>,... } %}
```

For example, to set a `site_url` var:

```python
{% globals { site_url : "http://www.okcupid.com" } %}
```

This sets two different vars, `age` and `screenname`, in one call:

```python
{% globals { age : 10, screenname : "Dr. Who" } %}
```

And, since variables can be much more complex than just floats, integers, and strings, you might be wondering how to set a big object.  It looks like like the object notation at the top of this page, with a set around it:

```python
{% globals { 
     user : {
        name : "maxwell",
        age : 22,
        emails : ["supermax@maxk.org", "submin@maxk.org"],
        pi : 3.14
     }
%}
```

You can make right-hand assignments that are objects, too.

```python
{% globals {
      old-fashioned : {
         color : "cornsilk",
         font-size : "2.0em"
     }
   globals {
       user : {
          name : "maxwell",
          age : 22,
          template : old-fashioned
      }
%}
```

Strings can be expanded at run-time:

```python
{% globals { 
      user : {
         name : "Maxwell",
         usa_address : "%{street}\n%{city}, %{state} %{zip}"
     }
%}
```

### Looping

The most powerful addition to pub is the shift from simple scalar vars to full-blown objects. An OKWS service can provide a complicated object or array of objects as a var, and pub can handle it nicely.  For example, let's say a `var %{buddies}` has been populated with the following data, in object notation:

```python
buddies : [
    {name : "Adam", age : "20", gender : "m" },
    {name : "Bill", age : "24", gender : "m" },
    {name : "Caty", age : "25", gender : "f" },
    {name : "Debb", age : "26", gender : "f" }
]
```

We can print a nicely formatted list of them like so:

```python
{% for (buddy, buddies) {{
      <li>%{buddy.name} is online. 
          {% if (buddy.gender == "m") {{ <a href="#">Send him a message</a> }}
             else                     {{ <a href="#">Send her a message</a> }}
          %}
       </li>
   }}
%}
```
