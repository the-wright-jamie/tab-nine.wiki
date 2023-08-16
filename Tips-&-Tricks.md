Use the navigation bar on the right to help you navigate this document → → →

# Contributing Tips

_**We are accepting user-written tips!**_

Do you have a tip that you think should be in here, or would be useful to others? Submit your tip ([written in valid GitHub Markdown](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)) in an [issue](https://github.com/the-wright-jamie/tab-nine/issues) and you will be credited for your contribution! As a note, you should write the raw markdown in a [code block](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet#code-and-syntax-highlighting) so that it can be easily copied and pasted in here. See tips written by [@the-wright-jamie](https://github.com/the-wright-jamie) for examples of how tips should be written.

All kinds of tips are welcome, be it cool CSS hacks or hidden features. Please note, however, that this is not a layout/ricing show case - [you should use the Show and Tell discussion board for that](https://github.com/the-wright-jamie/tab-nine/discussions/categories/show-and-tell). If you do have something interesting that you would like to help others reproduce, you should post part of your riced build. Just don't post it all along side a config/CSS dump.

# Using your chosen accent color
by [@the-wright-jamie](https://github.com/the-wright-jamie)

The accent colour that you pick in the system settings for Tab Nine is available to be used in the custom CSS. In order to make use of it, use `var(--accent-color)` in place of a color. 

For example, the following

```css
.Digital {
    background-color: #00000077;
    border-radius: 100px;
    border: 1px solid #ffffff77;
    color: var(--accent-color); 
    height: 5em;
    width: 12em;
    backdrop-filter: blur(20px);
    font-family: DS-Digital;
    font-size: 120%;
}

.Digital h1 {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    filter: drop-shadow(0 0 1rem var(--accent-color));
}
```

will produce a digital clock effect like this:

<img width="397" alt="image" src="https://github.com/the-wright-jamie/tab-nine/assets/121819290/e6e9959a-f6c5-4c6f-8f02-363d7348cac8">

(requires [this](https://www.dafont.com/ds-digital.font) font)

# Set font family discreetly from browser font
by [@the-wright-jamie](https://github.com/the-wright-jamie)

Sometimes, you may want to have Tab Nine's UI be different from the sans-serif font you have set in your browser settings. If so, all you have to do is put the following at the top of your custom CSS:

```css
* {
    font-family: "Comic Sans";
}
```

Change the font family to whatever font you want that you have installed on your system. Google Fonts, and other similar systems, are also supported (this is standard CSS, so whatever you can do with that, you can do with this).

**_More tips coming soon!_**

Please feel free to contribute your own tips using the method described above!