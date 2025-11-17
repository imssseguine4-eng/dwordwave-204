
# FlowPress Deals - Static Blog

This is a fully responsive, static HTML and CSS blog website created to showcase weekly supermarket deals. It is designed to be lightweight, SEO-friendly, and easy to deploy on various free hosting platforms.

## Features

- **Pure HTML & CSS:** No JavaScript, frameworks, or external libraries (except Google Fonts).
- **Responsive Design:** Mobile-first layout using CSS Grid and Flexbox for optimal viewing on all devices.
- **SEO Optimized:** Semantic HTML, unique meta tags for each page, and keyword-rich content.
- **Multi-Page Structure:** Includes a homepage, sub-pages for offers, about, and contact, plus category and individual article pages.
- **Clean & Modern UI:** A professional and clean design with a consistent user experience across all pages.

## File Structure

- `index.html`: The main homepage.
- `offers.html`, `about.html`, `contact.html`: Core sub-pages.
- `[supermarket-name].html`: Category pages that list articles for a specific supermarket.
- `[supermarket-name]-article-[number].html`: Individual blog article pages.
- `styles.css`: A single stylesheet containing all the styling rules for the entire website.

## Deployment

This static website can be deployed for free on a variety of platforms. Here are instructions for some popular choices:

### Netlify
1.  Sign up or log in to [Netlify](https://www.netlify.com/).
2.  Drag and drop the entire project folder into the Netlify dashboard's "Sites" section.
3.  Your site will be deployed automatically with a random URL, which you can customize.

### Vercel
1.  Sign up or log in to [Vercel](https://vercel.com/).
2.  Install the Vercel CLI: `npm i -g vercel`.
3.  Navigate to the project directory in your terminal and run the `vercel` command.
4.  Follow the prompts to deploy your site.

### GitHub Pages
1.  Create a new repository on [GitHub](https://github.com/).
2.  Upload all the project files to the repository.
3.  Go to the repository's "Settings" tab.
4.  Scroll down to the "GitHub Pages" section.
5.  Select the `main` (or `master`) branch as the source and click "Save".
6.  Your site will be available at `https://<your-username>.github.io/<repository-name>/`.

### Surge.sh
1.  Install the Surge CLI: `npm install --global surge`.
2.  Navigate to the project directory in your terminal.
3.  Run the `surge` command.
4.  Follow the prompts to log in/create an account and deploy your site.

## Customization

- **Styling:** All colors, fonts, and layout properties can be modified in `styles.css`.
- **Content:** Edit the HTML files directly to change text, images, or links.
- **Adding Articles:** To add a new article, create a new HTML file using one of the existing article pages as a template. Then, add a link to it from the relevant category page and potentially the homepage.
