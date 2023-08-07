**Index**

- [Using your accent color](#using-your-accent-color)

# Using your accent color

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

# More tips coming soon