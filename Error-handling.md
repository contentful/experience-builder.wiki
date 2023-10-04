## Troubleshooting connection error

After the preview URL is set up, the experience builder canvas might display a “Your website refused to connect” message.

<img width="801" alt="Screenshot 2023-10-04 at 13 39 46" src="https://github.com/contentful/experience-builder/assets/30434146/c47180f2-a4ef-4d5a-9a2e-d05721bd1bc4">

This can happen if:
* Your project server is not running
* Your project is running on the wrong port
* Your preview URL is wrongly configured
* Your website has a strict security configuration (Security Header or Content Security Policy (CSP)), which prevents other websites from embedding it. 

To troubleshoot this:
* Ensure that the project is running and on the correct port.
* Confirm if your preview URL is rightly configured
* Reach out to your dev or security team to modify your website security configuration.​​
