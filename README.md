# Iframe Placer (Forty-Three Four)

A Google Tag Manager tag template that puts an iframe made with the Forty-Three Four builder on any website, without changing the website's code.

## How to use

1. Build your quiz, survey, banner or landing page in the builder and press **Generate**. Copy the iframe code.
2. In Google Tag Manager, create a new tag and choose **Iframe Placer (Forty-Three Four)**.
3. Fill in the three sections:
   - **1. Code**: paste the iframe code exactly as copied.
   - **2. Element**: type the class or ID of the element, for example `.promo-banner` or `#hero`, then choose what happens:
     - **Replace** the element with the iframe.
     - **Append**: add the iframe inside the element, at the end.
     - **Prepend**: add the iframe inside the element, at the start.
   - **3. Frequency**: tick the box to hide the iframe from visitors who already submitted it. This is remembered in the visitor's browser for 365 days. It works with iframes generated after this feature was added.
4. Choose a trigger (for example **All Pages**, or **DOM Ready**) and publish the container.

## Good to know

- The iframe height follows its content automatically.
- If the element is added to the page later (single-page sites), the tag waits for it for up to 10 seconds.
- The tag loads one small helper script from `https://fortythreefour.pages.dev/ftf-tag.js`. It does not collect or send any data.
- Visitors' answers go directly from their browser to the webhook address set in the builder. This tag never sees them.
- If your site uses a Content Security Policy, allow `https://fortythreefour.pages.dev` in `script-src`.

## License

Apache 2.0. Made by Forty-Three Four (Digital Pulse SRL).
