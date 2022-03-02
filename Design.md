# Framework

- [Bootstrap 4.5.x](https://getbootstrap.com/)

For this application, we are using **Bootstrap version 4.5** to align with our current Django lessons on the Full-Stack Frameworks module.

This will also allow us to utilize **django-crispy-forms** for cleaner forms.

---

# Color Scheme

*Palette*: **Primary Colors**

| `--p-orange` | `--p-blue` | `--p-grey` | `--p-navy` | `--p-red` |
| :---: | :---: | :---: | :---: | :---: |
| ![#E84610](https://gist.github.com/stefdworschak/ec2f954a65e065cdb5b1366c91db9cfd/raw/321e0476d55fd9ab7329657b785ff9eb5603f24d/e84610.png) | ![#009FE3](https://gist.github.com/stefdworschak/ec2f954a65e065cdb5b1366c91db9cfd/raw/321e0476d55fd9ab7329657b785ff9eb5603f24d/009fe3.png) | ![#4A4A4F](https://gist.github.com/stefdworschak/ec2f954a65e065cdb5b1366c91db9cfd/raw/321e0476d55fd9ab7329657b785ff9eb5603f24d/4a4a4f.png) | ![#445261](https://gist.github.com/stefdworschak/ec2f954a65e065cdb5b1366c91db9cfd/raw/321e0476d55fd9ab7329657b785ff9eb5603f24d/445261.png) | ![#D63649](https://gist.github.com/stefdworschak/ec2f954a65e065cdb5b1366c91db9cfd/raw/321e0476d55fd9ab7329657b785ff9eb5603f24d/d63649.png) |
| #E84610 | #009FE3 | #4A4A4F | #445261 | #D63649 |

*Palette*: **Secondary Colors**

| `--s-grey` | `--s-yellow` | `--s-pink` | `--s-teal` |
| :---: | :---: | :---: | :---: |
| ![#E6ECF0](https://gist.github.com/stefdworschak/ec2f954a65e065cdb5b1366c91db9cfd/raw/321e0476d55fd9ab7329657b785ff9eb5603f24d/e6ecf0.png) | ![#EFB920](https://gist.github.com/stefdworschak/ec2f954a65e065cdb5b1366c91db9cfd/raw/321e0476d55fd9ab7329657b785ff9eb5603f24d/efb920.png) | ![#FF5A60](https://gist.github.com/stefdworschak/ec2f954a65e065cdb5b1366c91db9cfd/raw/321e0476d55fd9ab7329657b785ff9eb5603f24d/ff5a60.png) | ![#23BBBB](https://gist.github.com/stefdworschak/ec2f954a65e065cdb5b1366c91db9cfd/raw/321e0476d55fd9ab7329657b785ff9eb5603f24d/23bbbb.png) |
| #E6ECF0 | #EFB920 | #FF5A60 | #23BBBB |

*Palette*: **Tertiary Colors**

| `--t-grey` |
| :---: |
| ![#E0E7FF](https://gist.github.com/stefdworschak/ec2f954a65e065cdb5b1366c91db9cfd/raw/321e0476d55fd9ab7329657b785ff9eb5603f24d/e0e7ff.png) |
| #E0E7FF |

**CSS Color `:root` Variables**

```css
:root {
    /* P = Primary | S = Secondary | T = Tertiary */
    --p-orange: #E84610;
    --p-blue: #009FE3;
    --p-grey: #4A4A4F;
    --p-navy: #445261;
    --p-red: #D63649;
    --s-grey: #E6ECF0;
    --s-yellow: #EFB920;
    --s-pink: #FF5A60;
    --s-teal: #23BBBB;
    --t-grey: #E0E7FF;
    --bg-grey: #F5F5F5;
}

/* How To Use CSS Root Variables */
element {
    color: var(--p-orange);
    background-color: var(--bg-grey);
}
```

---

# Icons

- [Font Awesome 5.14](https://fontawesome.com/)

Please be sure to use the Font Awesome version 5 icon set, not version 4.

Library of all Font Awesome version 5 [free icons](https://fontawesome.com/icons?d=gallery&m=free).

---

# Typography

- [Montserrat](https://fonts.google.com/specimen/Montserrat) : primary font-family, with `sans-serif` fallback.
- [Rubik](https://fonts.google.com/specimen/Rubik) : secondary font-family, with `sans-serif` fallback.

Both fonts above come from [Google Fonts](https://fonts.google.com/).