# Self-troubleshooting
```
🚧 This page is work-in-progress. Expect more guides to be added in the future!
```
If any issues occur while using cobalt, you can fix many of them yourself. This document aims to provide guides on how to fix most complicated of them.  
Use wiki navigation on right to jump between solutions.  

## How to fix clipboard pasting in Firefox
You can fix this issue by changing a single preference in `about:config`.

### Steps to enable clipboard functionality:
1. Go to `about:config`:  

   ![Screenshot showing about:config entered into address bar](https://github.com/wukko/cobalt/assets/71202418/9ad78612-a372-4949-aeac-99dfc41e273c)  

2. If asked, read what Firefox has to say and press "Accept the Risk and Continue".  
 ⚠ Tinkering with other preferences may break your browser. **Do not** edit them unless you know what you're doing.   

   ![Screenshot showing about:config security warning that reads: "Proceed with caution. Changing advanced configuration preferences can impact Firefox performance or security." Lower there's a pre-checked checkbox that says: "Warn me when I attempt to access these preferences". Lowest element is a blue button that says "Accept the Risk and Continue"](https://github.com/wukko/cobalt/assets/71202418/02328729-dbfe-4ea4-b2ca-7bcf1998c2ca)  

3. Search for `dom.events.asyncClipboard.readText`  

   ![Screenshot showing "dom.events.asyncClipboard.readText" entered into search on about:config page](https://github.com/wukko/cobalt/assets/71202418/7c7f7e3c-6a6a-40df-8436-277489e72e0b)

4. Press the toggle button on very right.  

   ![Screenshot showing "dom.events.asyncClipboard.readText" preference on about:config page with highlighted toggle button on very right](https://github.com/wukko/cobalt/assets/71202418/b45db18e-f4bf-4f1c-9a8c-f13a63a21335)

5. "false" should change to "true".  

   ![Screenshot showing "dom.events.asyncClipboard.readText" preference on about:config page, this one with "true" text highlighted](https://github.com/wukko/cobalt/assets/71202418/4869b4ff-8385-4cd3-ae59-aa2e03a58b5f)

6. Go back to cobalt, reload the page, press `paste and download` button again. This time it works! Enjoy simpler downloading experience :)
