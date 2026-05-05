1. Browser Processing (URL → Rendered Page)

When a user clicks a bio link:

The browser sends a request to the server using the URL.
The server responds with HTML, CSS, and other files.
The browser parses HTML to build the structure (DOM).
Then it applies CSS to style the elements (CSSOM).
Finally, it combines both and renders the page visually.

 HTML = Structure (content)
 CSS = Design (appearance)



2. Semantic HTML + Responsive CSS + Media Queries
Semantic HTML (like <header>, <section>) improves structure and readability.
Responsive CSS ensures flexible layouts using %, flexbox, grid.
Media Queries adjust layout for different screen sizes.

 Together they ensure:

Clean structure
Device compatibility
Better user experience



3. Importance of Accessibility

Accessibility ensures everyone can use your site:

Alt text helps visually impaired users (screen readers).
Headings (<h1>-<h6>) create logical structure.
Improves SEO and usability.

 Even small sites must be inclusive and user-friendly.



4. Version Control Benefits

Version control (like Git):

Tracks changes in code
Allows rollback to previous versions
Prevents errors during updates
Supports teamwork

 Makes updates safe and manageable.



5. Separation of HTML & CSS
HTML handles structure
CSS handles design

Benefits:

Easy maintenance
Reusable styles
Cleaner code

 Avoid mixing (no inline CSS)



6. Static Site → React App

A static site can evolve into React:

Convert HTML into components
Add state and interactivity
Fetch dynamic data via APIs

 Result:

Faster UI
Dynamic content
Better scalability