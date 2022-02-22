### Color checkers
Interactive online color contrast checker for foreground and background ratios.

- [Color contrast checker](https://webaim.org/resources/contrastchecker/) 
- [Link contrast checker](https://webaim.org/resources/linkcontrastchecker/)


### Accessibility Tree Viewers
The accessibility tree is based on the DOM and is the data model that assistive tech (such as screen readers) uses to interact with the page.

- [Firefox accessibility inspector](https://developer.mozilla.org/en-US/docs/Tools/Accessibility_inspector)
- [Full accessibility tree in Chrome dev tools](https://developer.chrome.com/blog/full-accessibility-tree/) 

### Browser accessibility checkers
- [Chrome Lighthouse](https://developers.google.com/web/tools/lighthouse)

### 3rd party accessibility checkers and browser extensions
Browser extensions evaluate the accessibility of a web page and shows results using icons and indicators, embedded onto the original page.

- [AXE](https://www.deque.com/axe/)
- [Wave](https://wave.webaim.org/extension/)
- [MS Accessibility insights](https://accessibilityinsights.io)

### Code validators
Code validators help ensure that the code is semantically correct. You can point it to a url, upload a file or paste code straight into it to validate.

- [W3C HTML validator](https://validator.w3.org)
- [W3C CSS validator](http://jigsaw.w3.org/css-validator/)
- [HTML_CodeSniffer (browser bookmarklet)](https://squizlabs.github.io/HTML_CodeSniffer/)

### Automated testing
These tools automatically test when you merge code and flags up issues.
- [Pa11y](https://pa11y.org)
    - Pa11y is a tool that makes a web request and evalutates the loaded page across a number of mechanical accessibility rules. It can alert on poor-contrast elements on the page, and ARIA or HTML spec violations that might affect screen readers. 
    - There are a variety of ways to run pa11y in CI, which of course is ideal for automated tools like this. We have experience on multiple projects with using [Cypress Audit](https://github.com/mfrachet/cypress-audit)
- [Cypress Audit](https://github.com/mfrachet/cypress-audit)
    - Cypress Audit is a [Cypress](https://www.cypress.io) plugin that makes it easy to run Pa11y (and Lighthouse) from inside a Cypress test.
    - This means that logging in to your app and configuring pages to have live data on them can be done using Cypress, a tool purpose built for interacting with apps, and pa11y just needs to be brought in for the accessibility evaluation. 
    - `cy.pa11y()` makes a separate request to the current page loaded in your cypress test and runs its evaluation against it. 
- [Axe dev tools](https://www.deque.com/axe/devtools/)
- [A11y storybook add-on](https://github.com/storybookjs/storybook/tree/next/addons/a11y) - React accessibility testing in Storybook


### Assistive technologies

- [NVDA (Windows)](https://www.nvaccess.org/download/)
- [JAWS (Windows)](https://www.freedomscientific.com/products/software/jaws/)
- [VoiceOver(Mac)](https://support.apple.com/en-gb/guide/voiceover/vo2682/mac)
- [Mac OS Zoom screen magnifier](https://support.apple.com/en-bn/guide/mac-help/mh40579/mac)
- [Dragon speech recognition](https://www.nuance.com/dragon.html)


### Useful guides

[How to allow full keyboard navigation in Mac OS browsers](https://www.a11yproject.com/posts/2017-12-29-macos-browser-keyboard-navigation/) - By default, Apple computers have an operating system (OS) level setting that limits the Tab key to "Text boxes and lists only". This guide shows how to change it.