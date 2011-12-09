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



### Variables as objects ====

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
