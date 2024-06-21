##### Table of Contents  
[About template system](#about)  
[About Twig](#twig)  
[First steps](#first-steps)  
[Additional features Twig](#functions-twig)  
[Models and Twig](#functions-twig)  
[Mixins](#mixins)  

<a name="about"><h2>About template system</h2></a>
WebSpace Engine uses a compiling engine as a template language [Twig](https://twig.symfony.com).

The template is split into two parts:
1. `theme` - design themes containing template texts;
2. `resource` - template resources (styles, scripts, pictures, fonts, etc.).

The general idea of WSE template: Twig allows you to divide HTML into several parts (for example, such as `header`, `sidebar` and `footer`) in the master template, select some parts (eg `main`), and later replace them other templates, inheriting from the main 

<a name="twig"><h2>About Twig</h2></a>
Twig syntax is easy to learn:
- `{# ... #}` - comment
- `{{ ... }}` - print the value of a variable
- `{% ... %}` - commands

Example of commands: 
- assignments
```twig
{% set foo = 'bar' %}
```
- condition `if`
```twig
{% if i is defined and i == 1%} ... {% endif %}
```
-  cycle `for|foreach`
```twig
{% for i in 0..10 %} ... {% endfor %}
```

An example of some key features Twig:
```twig
{% extends "main.twig" %}
{% block navigation %}
    <ul id="navigation">
    {% for item in navigation %}
        <li>
            <a href="{{ item.href }}">
                {% if item.level == 2 %}&nbsp;&nbsp;{% endif %}
                {{ item.caption|upper }}
            </a>
        </li>
    {% endfor %}
    </ul>
{% endblock navigation %}
```

<a name="first-steps"><h2>First steps</h2></a>

1. Create a new folder in the `/theme` directory (for example,` my-theme`);
2. Create the main template file in the folder `/theme/my-theme/` (by default, `main.twig`);
3. The first line is recommended to extend [layout.twig](layout.twig):
```twig
{% extends 'layout.twig' %}
```

4. Further in the `head` block you can specify the tags `meta`, `link` and others:
```twig
{% extends 'layout.twig' %}

{% block head %}
    <link rel="stylesheet" href="/default/css/style.css">
{% endblock %}
```

5. Further, in the `body` block or in the` bodyinner` block, the content of the page is indicated:
```twig
{% extends 'layout.twig' %}

{% block head %}
    <link rel="stylesheet" href="/default/css/style.css">
{% endblock %}

{% block body %}
    <body>
        <h1>Hello world!</h1>
    </body>
{% endblock %}
```

6. Connect another template file:
**header.twig** (_create file!_)
```twig
<header>
    Header here!
</header>
```

**main.twig**
```twig
{% extends 'layout.twig' %}

{% block head %}
    <link rel="stylesheet" href="/default/css/style.css">
{% endblock %}

{% block body %}
    <body>
        {% include 'header.twig' %}

        <h1>Hello world!</h1>
    </body>
{% endblock %}
```

7. Site pages use a separate template file, which must inherit from the main template file (or implement its own template):
**page.twig** (_create file!_)
```twig
{% extends 'main.twig' %}

{% block title %}My page | {{ parent() }}{% endblock %}

{% block content %}
    <p>My awesome page text</p>
{% endblock %}
```

**main.twig**
```twig
{% extends 'layout.twig' %}

{% block head %}
    <link rel="stylesheet" href="/default/css/style.css">
{% endblock %}

{% block body %}
    <body>
        {% include 'header.twig' %}

        {% block content %}
            <h1>Hello world!</h1>
        {% endblock %}
    </body>
{% endblock %}
```
_Notice the added lines `{% block content %}` and `{% endblock %}`._

Now, when you open the main page of the site, you will see `Hello world!`,
And on the secondary page there will be the text `My awesome page text`.

A real example template is available here: [main.twig](https://github.com/0x12f/platform/blob/master/theme/default/main.twig).

<a name="functions-twig"><h2>Additional features Twig</h2></a>
See [Additional filters Twig](Additional-filters-Twig)  
See [Additional features Twig](Additional-features-Twig)  

<a name="models-twig"><h2>Models and Twig</h2></a>
См. [Models and Twig](Models-and-Twig)

<a name="mixins"><h2>Mixins</h2></a>
Additional templates containing narrow functionality to facilitate work.

| Name.                                  | Description                                  |
|----------------------------------------|----------------------------------------------|
| [adbd.twig](mixin-adbd.twig)           | AdBlock Detector                             |
| [catalog.twig](mixin-catalog.twig)     | Catalog: categories, products and cart       |
| [form.twig](mixin-form.twig)           | Bootstrap input field                        |
| [img.twig](mixin-img.twig)             | Img HTML Tag Constructor (Lazy Load)         |
| [picture.twig](mixin-picture.twig)     | Picture HTML Tag Constructor                 |
| [recaptcha.twig](mixin-recaptcha.twig) | Recaptcha layer script for forms             |
| [gallery.twig](mixin-gallery.twig)     | OwlCarousel with FancyBox gallery            |
| [quiz.twig](mixin-quiz.twig)           | Quiz template                                |

Connecting impurities:
```twig
{% include 'mixin/catalog.twig' %}
```