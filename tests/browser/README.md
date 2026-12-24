# Browser tests

From the repository root, use Node.js 26 and run these commands. The tests load the built carousel and its stylesheet.

```sh
npm ci
npm run build:package
npx playwright install chromium firefox webkit
npm run test:browser
```

The suite runs in all three browsers by default. To narrow a run, set `CAROUSEL_BROWSERS` to a comma-separated list such as `chromium,webkit`. Set `CAROUSEL_BROWSER_CHANNEL=chrome` to use your installed Chrome for Chromium tests.
