# Caf&eacute; WTF

An interactive digital menu with 74 items in 14 categories. Scroll to follow a takeaway cup from the first turn to the latte reveal, or choose **View menu** to skip directly to the food and drinks.

## Try the menu

Download [index.html](./index.html) and open it in a modern browser. The file includes its styling, animation and menu data, so it runs offline without installing anything.

- Switch between Full Menu, Drinks and Snacks.
- Search by name or ingredient, filter by dietary preference and jump to a category.
- Choose sizes and extras where available. The tray calculates the total in Indian rupees.
- Show the tray to a server. Orders stay on the device and clear on reload. There is no payment or order submission service.

## How it works

The standalone version uses HTML, CSS and JavaScript. Canvas 2D draws the rotating cup, printed label, coffee beans and latte art. Scroll position controls the camera angle and lid movement. The intro respects reduced-motion preferences.

## React source

[CafeWTF-ClassicNav.zip](./CafeWTF-ClassicNav.zip) contains the separate React and TypeScript project, including Vite, Tailwind CSS and GSAP. Extract the archive and open a terminal in the folder containing package.json. With Node.js and npm installed, run the following commands.

~~~sh
npm ci
npm run dev
~~~

Run npm run build to create a production build in dist. The React build has not been verified. Its interface differs from the standalone demo.

| File in the archive | Purpose |
| --- | --- |
| src/data/menu.ts | Menu categories, descriptions, prices and extras |
| src/components/StickyMenuNav.tsx | Search, dietary filters and category navigation |
| public/film.js | Cup rendering and scroll animation |
| public/film.css | Responsive intro styling |
| Offline.html | Standalone copy of the menu |

The standalone page contains its own copy of the data. Changes to React source files do not automatically update index.html.

## Credits

Adapted from the [original Cafe WTF menu by devansh025](https://github.com/devansh025/cafeWTF-menu). This version adds the cinematic intro and standalone menu experience.
