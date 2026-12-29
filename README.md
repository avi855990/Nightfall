# Nightfall

Nightfall gives Chrome pages a dark background and adjusts text, links, and controls. Choose **Ink** for true black, **Slate** for blue-gray, or **Warm** for softer tones. Nightfall works independently of each website’s saved theme.

[Download Nightfall 1.3.0](./Nightfall.zip?raw=true) · [Privacy policy](./PRIVACY.md) · [Source](./Nightfall/)

![Nightfall in Slate](./01-Slate.png)

<details>
<summary>Compare Warm with the original page</summary>

![Nightfall in Warm](./02-Warm.png)
![Page with original colors](./03-Original.png)

</details>

## Install in desktop Chrome

1. Download and extract **Nightfall.zip**. Keep the Nightfall folder in a permanent location.
2. Open `chrome://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and select the **Nightfall** folder containing `manifest.json`.
4. Nightfall also starts on eligible tabs you already have open, without refreshing them. From Chrome’s Extensions menu, pin Nightfall for quick access.

Chrome’s [guide to loading an unpacked extension](https://developer.chrome.com/docs/extensions/get-started/tutorial/hello-world#load-unpacked) includes screenshots.

This manual installation starts in Auto with Slate. For updates, replace the extension files in the same folder and click **Reload** on Nightfall’s card at `chrome://extensions`.

## Using Nightfall

If a page looks wrong, open Nightfall and select **Original**. The change takes effect without reloading the page and applies to that hostname in other tabs. Different subdomains can have separate rules.

- **Auto** checks the colors that appear on the page, including when a site offers Light, Dark or System settings. It keeps the site’s saved choice intact and adjusts light sections and text in existing dark themes. When a tab becomes visible, Nightfall checks its colors again. It corrects light surfaces and low-contrast text individually.
- **Dark** requests the full color adjustment even on dark sites. Where a site manages or locks the CSS engine, Nightfall applies its own temporary color rules instead. Both modes respect system forced colors.
- **Original** leaves the site’s appearance alone. Select **Auto** or reset the entry under **Site exceptions** to forget that preference.

The **Dark mode** switch pauses or resumes Nightfall everywhere. **Slate**, **Ink**, and **Warm** change the global palette. Choose **Ink** for pure black main backgrounds, including on sites with their own dark themes. Cards, buttons and images may retain distinct colors.

## Access and compatibility

Nightfall runs on ordinary HTTP and HTTPS pages, including eligible embedded frames. Chrome may warn that it can read and change site data because it needs page access to inspect and apply styles. It uses local storage for settings. Chrome’s scripting and site permissions allow it to start on already-open web pages without reloading them. It saves the global switch, palette, and explicit hostname exceptions in Chrome’s local extension storage. It has no analytics, account, or external service. The color engine may request stylesheets referenced by the page when the browser cannot read their rules directly.

Nightfall adds temporary styles and color properties. It avoids whole-page inversion and leaves photo and video pixels alone. Some sites may briefly show their default colors during loading. Custom editors, diagrams, transparent graphics, embedded documents, and pages with inaccessible stylesheets can still have contrast issues. Auto checks a sample and cannot verify every element. Use **Original** on these sites or when exact colors matter.

Chrome internal pages, the Chrome Web Store, the built-in PDF viewer and local files are outside this extension’s scope. To uninstall, use **Remove** at `chrome://extensions` and reload open tabs.

## Credits

The bundled CSS engine is adapted from [Dark Reader 4.9.135](https://www.npmjs.com/package/darkreader/v/4.9.135). Its MIT license is included in [vendor/LICENSE.txt](./Nightfall/vendor/LICENSE.txt). This build omits the page script proxy, messaging shim, image analysis, PDF overlay, website storage cache and competing-theme removal. It tracks generated elements and cleans up temporary inline properties.
