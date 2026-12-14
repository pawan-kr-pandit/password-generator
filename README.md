# Password Generator

Generate passwords in the browser with the Web Crypto API, adjustable length, selectable character groups and clipboard support.

![Password Generator interface](./password-generator-screenshot.png)

## Run locally

```bash
git clone https://github.com/pawan-kr-pandit/password-generator.git
cd password-generator
```

Open [index.html](index.html) in a browser from the downloaded folder. No build step is required.

## How it works

`generatePassword()` takes one character from each selected group, fills the remaining positions from the combined pool and shuffles the result. `secureRandomInt()` uses `crypto.getRandomValues()` with rejection sampling. The meter reports checklist coverage only.

See [script.js](script.js) for the logic and [style.css](style.css) for the layout.

## Try it

1. Select digits only and generate a result. Check its length and confirm it contains only digits.
2. Select multiple groups. Confirm each appears at least once.
3. Clear all groups and generate again. The app should clear the output and ask for a character type.

If copying fails, select the output and copy manually.

[License](LICENSE)
