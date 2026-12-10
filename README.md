# StaticBox for OpenAmer

Run a staging check in Chrome from OpenAmer, then find the same browser tabs in a later session. A check returns the page title, HTTP status, console errors, failed requests, broken images, and layout overflow.

## Install

1. [Start a StaticBox trial](https://staticbox.co/start?ref=openamer_plugin) or open an existing box. Under **Connect agent**, create a key for OpenAmer.
2. Install and enable the plugin. Enter the key at the install prompt.

```sh
openamer plugins install staticbox-co/openamer-plugin-staticbox --enable
```

Open a new OpenAmer session and ask:

> Use StaticBox to check https://example.com/ and report the page title, HTTP status, and any page problems.

In a later session, ask OpenAmer to list the open StaticBox tabs. Look for **Example Domain**. For regular staging checks, dedicate a box to the workflow so it can open a page without interrupting a browser you are using.

The plugin reads `STATICBOX_API_KEY` from OpenAmer’s profile and calls the StaticBox HTTPS API. Use it on pages you operate or have permission to test. The trial lasts seven days with no card required. Keeping a box after the trial costs $5 per month. [StaticBox docs](https://staticbox.co/docs)
