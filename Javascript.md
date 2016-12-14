## WIP: this section

Running Javascript commands

```ruby
# Return the entire URL (of the current page)
a0.exec.script 'return location.href'
# Get the HTML content of the current document
a0.exec.script 'return document.documentElement.innerHTML'
# Scroll the document by 100px vertically
a0.exec.script "window.scrollBy(0,100)"
```
