### Store accepted domains

When the user clicks "Continue" in the modal, the external link domain is saved in localStorage under the "sog_accepted_domains" key.
This is done in the addAcceptedDomain(domain) function:

- getAcceptedDomains() reads the current array of accepted domains from localStorage.
- If the domain is missing, it is added and saved as JSON again in localStorage.

### Read accepted domains to skip the modal

When a user clicks an external link, the script checks if the domain is stored in localStorage.
If it is, the user is automatically redirected without displaying the modal.

### Summary

The storage is local and only in the user's browser, so each user and browser will have their own list of accepted domains. It is not stored in the server database or in cookies, but in local web storage (localStorage).
