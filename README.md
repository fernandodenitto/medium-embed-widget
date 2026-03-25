# Medium Articles Embed Widget

A simple, lightweight JavaScript widget to dynamically display your latest Medium articles on any personal website or portfolio. No heavy dependencies, no backend, no complex build steps required.

## Features
- 🚀 **Zero Dependencies**: Pure vanilla JavaScript.
- 🔄 **Dynamic Fetching**: Automatically updates when you publish a new article.
- 🎨 **Easily Customizable**: Output HTML structure is simple and extremely easy to style with CSS.

## Getting Started

### 1. Include the HTML Container

Add the container element anywhere in your HTML page where you want the articles to appear:

```html
<div id="medium-articles-container">
    <p id="medium-articles-loading">Loading latest articles from Medium...</p>
</div>
```

### 2. Include the Script

At the bottom of your HTML `<body>` tag, include the Javascript file:

```html
<script src="medium-embed.js"></script>
```

### 3. Configuration

Open `medium-embed.js` and change the placeholder variables at the top of the file:

```javascript
// Replace with your Medium username (without the @)
const mediumUsername = 'YOUR_MEDIUM_USERNAME_HERE'; 

// Number of articles to display
const maxArticles = 3; 
```

## How it works
Medium does not provide a standard JSON API to retrieve articles. However, it does provide an RSS feed (`https://medium.com/feed/@username`). This widget uses [rss2json.com](https://rss2json.com/) to convert Medium's XML RSS feed into an easily parsable JSON format via a direct API call on the frontend.

## Customization
The Javascript loop dynamically injects HTML into the container. If you want to use utility classes such as TailwindCSS, you can simply edit the template literal inside the `.forEach` loop in `medium-embed.js`.

## License
MIT
