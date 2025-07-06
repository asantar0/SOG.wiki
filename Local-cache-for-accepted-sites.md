### Store accepted domains

When the user clicks "Continue" in the modal, the external link domain is saved in localStorage under the "sog_accepted_domains" key.
This is done in the addAcceptedDomain(domain) function:

- getAcceptedDomains() reads the current array of accepted domains from localStorage.
- If the domain is missing, it is added and saved as JSON again in localStorage.

### Read accepted domains to skip the modal

When a user clicks an external link, the script checks if the domain is stored in localStorage.
If it is, the user is automatically redirected without displaying the modal.

### How to check cached sites in browser
1. Right-click the page and choose "Inspect" or press F12.
2. In the top bar of the development panel, click the "Application" tab.
3. In the left sidebar, go to Storage > Local Storage.
4. Click on the domain of the website you're visiting.

In the main section, you'll see a table with keys and values. There, you'll find, for example, a key like:

`sog_accepted_domains`

with a value of type:

`["example.com", "site.com"]`


### Summary

The storage is local and only in the user's browser, so each user and browser will have their own list of accepted domains. It is not stored in the server database or in cookies, but in local web storage (localStorage).
