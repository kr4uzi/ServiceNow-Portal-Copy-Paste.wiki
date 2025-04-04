Note: As of Vancouver, the Service Portal has built-in support for Drag & Drop as well as Copy & Paste of attachments when clicking the clipboard/attachment icon.

As this popup-solution is more intuitive to users, this application is opt-in:\
Please add the following "Page Specific CSS" to all relevant Portal Pages:
```css
body {
  --pcp-enabled: true;
}
```
Note: Copy & Paste is not working with Firefox and Internet Explorer because those browsers do not give access to the files in the clipboard.