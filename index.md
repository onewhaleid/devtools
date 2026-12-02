## Keyboard shortcuts

| Task                 | Shortcut                                               |
| -------------------- | ------------------------------------------------------ |
| Next tab             | <kbd>⌘ \| Ctrl</kbd> + <kbd>Pg Down</kbd>              |
| Previous tab         | <kbd>⌘ \| Ctrl</kbd> + <kbd>Pg Up</kbd>                |
| Re-open closed tab   | <kbd>⌘ \| Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>T</kbd> |
| Full-screen          | <kbd>F11</kbd>                                         |
| Back                 | <kbd>Option \| Alt</kbd> + <kbd><-</kbd>               |
| Forward              | <kbd>Option \| Alt</kbd> + <kbd>-></kbd>               |
| Open DevTools        | <kbd>⌘ \| Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>I</kbd> |
| Focus on address bar | <kbd>⌘ \| Ctrl</kbd> + <kbd>L</kbd>                    |

## Design mode

#### Problem:
You want to make a quick website mock-up without starting from scratch.

#### Solution:

Activate design mode by typing this command into the console:

```js
document.designMode='on'
```

<video width="80%" controls>
  <source src="assets/editmode.mp4" type="video/mp4">
</video>

## Remove page elements

#### Problem:
Page content is hidden behind a login screen.

#### Solution:
Delete all of the login screen elements using the DevTools Inspector tab:

<video width="80%" controls>
  <source src="assets/hide-pinterest.mp4" type="video/mp4">
</video>

## Extract images

#### Problem:
You want to open an image in a new tab, but you can't select it:

#### Solution:
Find the image in the DevTools Network tab.

<video width="80%" controls>
  <source src="assets/extract-image.mp4" type="video/mp4">
</video>

## Extract text

#### Problem:
You want to copy text but you can't select it:

#### Solution:
Find the text content by using the search tool in the DevTools Network tab.

<video width="80%" controls>
  <source src="assets/extract-text.mp4" type="video/mp4">
</video>

## Precise screenshots

#### Problem:
You want to take a screenshot of a page element without manually selecting a region:

#### Solution:
Use the screenshot tool (Firefox only).

<video width="80%" controls>
  <source src="assets/screenshots.mp4" type="video/mp4">
</video>

## Webscraping / API reverse engineering

#### Problem:
You want to write a script to automatically download data from a web page.

#### Solution:
Examine the HTTP headers in your request using the DevTools Network tab.

<video width="80%" controls>
  <source src="assets/webscraping.mp4" type="video/mp4">
</video>
