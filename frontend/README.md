# halo frontend

This folder holds the dashboard's interface, a React app built with Vite. The
[main README](../README.md#try-it) shows how to run it together with the backend.

Both test suites need a browser. Download it once, from this folder:

```sh
node .yarn/releases/yarn-*.cjs playwright install chromium
```

Then run the tests from the root of the repository:

```sh
just test   # unit and component tests, and the backend's tests
just e2e    # starts the dev server and opens the page in Chromium
```
