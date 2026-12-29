# CSE Student Portfolio

A single-page personal portfolio website for a CSE student at MGIT.

## Features
- Responsive layout with a mobile menu
- Light and dark themes, remembered where the browser allows it
- CSS-only artwork, hover effects and smooth scrolling
- Visible keyboard focus and reduced-motion support
- Optional sections that appear only when you add details

## Technologies used
HTML, CSS and JavaScript. No libraries or build tools.

## File structure
```
index.html   Website, styles and script
README.md    This guide
```

## Run locally
Extract the ZIP and open `index.html` in a browser.

## Customise
- **Details:** edit the `me` object inside the `<script>` tag. For example:
  ```js
  skills: ["First skill", "Second skill"],
  links: [{ label: "Email me", url: "mailto:you@example.com" }],
  ```
  The address above is only an example. Use your own public one.
- **Colours:** edit the variables under `COLOURS` at the top of the `<style>` tag.
- **Default text:** the HTML also holds default wording and the page description. Update these too, so they are right without JavaScript and in search results.

## Publish using GitHub
1. Create a new repository on GitHub.
2. Choose **Add file > Upload files**.
3. Upload `index.html` and `README.md` to the root, then commit.

## Deploy on Vercel
1. Sign in to Vercel with GitHub.
2. Choose **Add New > Project** and import the repository.
3. Select the **Other** framework preset, leave the build command empty, and click **Deploy**.
