This is the main handler for our webapp. Our [app.yaml](https://github.com/cyanos/ploverdojo/wiki/~%5Capp.yaml) configuration file tells GAE to direct requests to [ploverdojo.appspot.com](http://ploverdojo.appspot.com/) to be handled by this file.

<br />

File Dependencies
-----------------
### Files that this file needs
* [[ ~\app.yaml ]]

### Files that need this file
* [[ ~\templates\ploverdojo.html ]]

<br />

Code Details
------------
### Import stuff we want
```python
import jinja2
import os
import webapp2
from google.appengine.api import users
```

We import `jinja2` so we can use the templating engine. We import `os` to do path manipulations and stuff.  [ `webapp2` ](https://developers.google.com/appengine/docs/python/gettingstartedpython27/usingwebapp) is required for GAE. We import [`users`](https://developers.google.com/appengine/docs/python/gettingstartedpython27/usingusers) to handle our user system.

### Get ready to use jinja templating
```python
template_directory = os.path.join(os.path.dirname(__file__), 'templates')
jinja_environment = jinja2.Environment(
    loader=jinja2.FileSystemLoader(template_directory), autoescape=True)
```

The first line stores the path where our templates are located. The second loads the jinja templating environment. `autoescape=True` will escape our html templates so the baddies can't inject malicious code through forms and such.

### Make a function that will simplify writing out a template
```python
def render_template(template, **template_values):
    """Renders the given template with the given template_values"""
    # retrieve the html template
    t = jinja_environment.get_template(template)

    # render the html template with th given dictionary
    return t.render(template_values)
```

<br />

Helpful Links
-------------
### Jinja2 Templating
* [ GAE's "Getting Started" tutorial ](https://developers.google.com/appengine/docs/python/gettingstartedpython27/templates)
* [ Official Jinja2 site ](http://jinja.pocoo.org/docs/)
* [ Wikipedia entry on Jinja (template engine) ](http://en.wikipedia.org/wiki/Jinja_(template_engine))

### Users Service
* [ GAE's "Getting Started" tutorial ](https://developers.google.com/appengine/docs/python/gettingstartedpython27/usingusers)
* [ The Users API reference ](https://developers.google.com/appengine/docs/python/users/)
