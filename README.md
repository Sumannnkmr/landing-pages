# Vedic Sadhana: The Bhagavad Gita Retold

A premium, interactive book landing page for *The Bhagavad Gita Retold* by Om Swami, built as a *Shopify Online Store 2.0* theme package (Liquid sections, JSON template, vanilla CSS and JS).

*Design preview:* https://sumannnkmr.github.io/landing-pages/
The preview is a static layout demo with a sample product and a mock cart. It is not a live Shopify store.

## Features
- *Cinematic hero* with a 3D book that follows the pointer, floats gently, and opens its cover on click
- *Story section* with interactive theme tabs and scroll-triggered reveals
- *Highlight cards* with staggered reveals and 3D hover tilt
- *Dummy flipbook preview* with real 3D page turns, driven by buttons, arrow keys, swipe or clicking a page
- *Author section* with an editable photo, biography and link to the official site
- *Purchase section* driven by the Shopify product: variants, dynamic price, live availability, quantity, Add to Cart (/cart/add.js), Buy Now (redirects to checkout), loading and error states, and a sold-out state
- *Cart drawer* and live bag count, plus a sticky purchase bar synced with the main product section
- *Accessible FAQ accordion* with smooth open and close
- *SEO*: semantic HTML, one H1, structured data (Book, Product, Breadcrumb, Organization), responsive images with lazy loading
- *Accessibility and performance*: keyboard support, visible focus states, prefers-reduced-motion respected, no external libraries

## Structure

assets/      gita-landing.css, gita-landing.js, images
sections/    gita-header, hero, story, highlights, preview,
             author, purchase, sticky-cart, faq, footer
snippets/    gita-seo-schema.liquid
templates/   page.gita-landing.json
index.html   static design preview (GitHub Pages)


## Installation
1. Duplicate your live theme in Shopify (Online Store > Themes), then choose Edit code.
2. Upload everything in assets/, and add the files from sections/, snippets/ and templates/.
3. Create the book product, add a page, and set its template to gita-landing.
4. In the theme editor, choose the book product in the Hero, Purchase and Sticky cart sections.
5. Add the cover, author photo, biography and FAQ answers.

## Notes and limitations
- Not yet tested on a live Shopify store. The QA checklist has not been completed.
- The cover, sample pages, biography and highlight text are *placeholders* awaiting authorised content. No book text or author claims are invented.
- Your theme's own header and footer will also appear on this page unless hidden for this template.
- Product structured data is output by the purchase section. Remove one copy if your theme or an app already adds it.
- Check that you have permission to publish the author photo before making the repository public.

## Author
Built by Suman Kumar Chaudhary.
