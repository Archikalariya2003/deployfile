# GitHub Pages Static Site

This project is a simple static website that is deployed using GitHub Pages. It consists of HTML, CSS, and JavaScript files that create a functional and visually appealing web page.

## Project Structure

```
github-pages-static-site
├── src
│   ├── index.html        # Main HTML document
│   ├── styles
│   │   └── main.css      # CSS styles for the website
│   └── scripts
│       └── main.js       # JavaScript code for interactivity
├── .github
│   └── workflows
│       └── deploy.yml    # GitHub Actions workflow for deployment
├── README.md             # Project documentation
└── package.json          # npm configuration file
```

## Getting Started

To get started with this project, follow these steps:

1. **Clone the Repository**
   Clone the repository to your local machine using:
   ```
   git clone https://github.com/your-username/github-pages-static-site.git
   ```

2. **Navigate to the Project Directory**
   ```
   cd github-pages-static-site
   ```

3. **Open the Project in Your Code Editor**
   Open the project in your preferred code editor to make changes.

4. **Modify the Files**
   - Edit `src/index.html` to change the content of the webpage.
   - Update `src/styles/main.css` to modify the styles.
   - Add interactivity in `src/scripts/main.js`.

5. **Deploy to GitHub Pages**
   Push your changes to the main branch. The GitHub Actions workflow defined in `.github/workflows/deploy.yml` will automatically deploy your site to GitHub Pages.

## License

This project is licensed under the MIT License. See the LICENSE file for more details.