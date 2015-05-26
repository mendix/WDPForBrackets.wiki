# Hacking the plugin

Within the following documentation you will learn how the plugin is setup from a technical perspective.
We will dive into the way we have organized our code and how we expect participants to also extend the plugin if they wish to help in the development.

Lets u start with the directory structure and where we believe what should be placed in:


* ![assets](https://github.com/mendix/WDPForBrackets/blob/master/assets/folder.png) assets
* ![css](https://github.com/mendix/WDPForBrackets/blob/master/assets/folder.png) css
* ![extension](https://github.com/mendix/WDPForBrackets/blob/master/assets/folder.png) extension
* ![fonts](https://github.com/mendix/WDPForBrackets/blob/master/assets/folder.png) fonts
* ![img](https://github.com/mendix/WDPForBrackets/blob/master/assets/folder.png) img
* ![lib](https://github.com/mendix/WDPForBrackets/blob/master/assets/folder.png) lib
* ![node](https://github.com/mendix/WDPForBrackets/blob/master/assets/folder.png) node
* ![node_modules](https://github.com/mendix/WDPForBrackets/blob/master/assets/folder.png) node_modules
* ![snippets](https://github.com/mendix/WDPForBrackets/blob/master/assets/folder.png) snippets
* ![main](https://github.com/mendix/WDPForBrackets/blob/master/assets/brackets.png) main.js
* ![package](https://github.com/mendix/WDPForBrackets/blob/master/assets/brackets.png) package.json
* ![README](https://github.com/mendix/WDPForBrackets/blob/master/assets/brackets.png) README.md

## ![assets](https://github.com/mendix/WDPForBrackets/blob/master/assets/folder.png) assets

The assets folder is for images that are used inside our documentation you can add anything you need as long as it compliments the common goal to make it easier to find out how the plugin is working.

## * ![css](https://github.com/mendix/WDPForBrackets/blob/master/assets/folder.png) css

Our plugin is build up by HTML / JavaScript and CSS. All CSS that is used for the plugin is placed in this directory. You can find the font-awesome.css and main.css file in this directory. The font-awesome file is used for loading font-awesome. An external CSS library that gives some nice glyph icons that can be used in buttons and interface components. We use it inside the plugin for a number of buttons.


The file main.css contains CSS that create the panels and buttons of our plugin.
