Following is our tech stack. One main focus of the project is to keep it **as lean as possible** (alap). So, reuse existing libraries and tools and pick a new one only if needed.

# UI

- React
- NextJS
- Tailwind CSS
- Vite
- [SWR](https://swr.vercel.app/) (data fetching)

### Component Libraries

Use tailwind CSS as much as possible with [Flowbite](https://flowbite.com/docs/getting-started/introduction/) components as a starting point. But for simplicity, we can also use:

- [HeroUI](https://www.heroui.com/) (NextUI)
- [AntD](https://ant.design/) (to be replaced) 

> Avoid using Component libraries in the companion app, as the styles on the target page could override or break these. Tailwind allows us some ways to scope styling and resolve conflicts with the target page styles, which may or may not be implemented in these Component libraries.

### Components
- [@uiw/react-md-editor](https://uiwjs.github.io/react-md-editor/): Markdown editor
- [react-markdown](https://github.com/remarkjs/react-markdown): For rendering markdown
- [react-contexify](https://fkhadra.github.io/react-contexify/): Context menu (for adding annotations)
- [react-resizable-panels](https://github.com/bvaughn/react-resizable-panels): For displaying resizable editor on the target page
- [react-tooltip](https://react-tooltip.com/docs/getting-started): For tooltips


# Backend
- NodeJS + Express
- MongoDB

