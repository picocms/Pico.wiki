I had no issues with PICOCMS until I needed to put `onmousedown` in `img`. Try as I might, nothing worked. It was an intractable problem. I was about to resort to Javascript when I realized that I could do it using TWIG. What’s more, once I started doing this, I realized I could avoid putting HTML into my Markdown files!

A big win!

## What are we making?

Technically, what we are creating is a macro language inside Twig. Could we not use Twig macros? From what I understand (noob at Twig!) the answer is no. Twig macros are designed to work in Twig. I want the macros to work inside our Markdown files.

The goal is to have our Markdown file evaluated by Twig and make substitutions when it encounters our macros.

## How complex are these macros?

Basically, they are stupid simple. Quite literally, we replace all the macros with the target text. For example:

    [img_url] assets/2018/IMG_4026.jpg [img_text] Baby Nine-Banded Armadillo (Dasypus novemcinctus) [/img]

Those things with the square brackets are my macros. When they are evaluated they turn into the following:

    <figure id="myImg" onmousedown="zoomImageClick(this)"><img class="modal-content" alt="" src="assets/2018/IMG_4026.jpg"><figcaption>Baby Nine-Banded Armadillo (Dasypus novemcinctus)</figcaption></figure>

The goal in all of this was to allow users to click on my images and zoom them up into bigger pictures. As well as spit out a nice looking caption. This was nigh impossible using markdown. Doing it in HTML was just ugly.

## Okay, you’ve got me interested - what do I do?

This is the cool part: very little.

Let’s start with your **index.twig** file. The idea is that we want to substitute our macro labels with the HTML code (or whatever you want, really).

    {# ==== Do macro Substitution - macros are in our theme config YAML ==== #}
    {% for macro_name, macro_value in config.yourwebsite_macros %}**`
        {% set content = content|replace({(macro_name):  (macro_value)}) %}
    {% endfor %}

    {# ==== Display our content like normal ==== #}
    <div id="main">
        <div class="container">
            {{ content }}
         </div>
    </div>


## Part Two: YAML file that contains our website macros

Remember that config directory that contained that config.yml file? You can have more than one configuration file. And since they are YAML files, everything can be structured (which is what I did). So, create a file named `yourwebsite.yml` and put the following in it:

    yourwebsite_macros:
        '[img_url]':        '<figure id="myImg" onmousedown="zoomImageClick(this)"><img class="modal-content" alt="" src="'
        '[img_text]':       '"><figcaption>'
        '[/img]':           '</figcaption></figure>'

This creates three different macros. They are used as follows:

`[img_url] pico_url [img_text] Hello World [/img]`

## But wait… oh, never mind that was it!

These are macros without any form of parameters (basically simple substitution). It’s simple substitution that makes my creation of pages easier. The best part? It looks far better than the lines upon lines of HTML.
