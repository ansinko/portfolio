# andrej.meliska.sk

My personal portfolio: who I am, what I build and the projects I am proud of, from school work to Steward, my personal operating system.

**Live:** https://andrej.meliska.sk/

## Highlights

- Interactive hero with a 3D globe (`react-three-fiber`, `three-globe`) and spotlight and meteor effects.
- Bento grid layout and browser-style project showcases.
- Slovak and English versions with a language toggle (custom context, no i18n library).
- Light and dark theme via `next-themes`, smooth animations with Motion.
- Fully static, deployed on Vercel.

## Tech stack

Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS, Motion, three.js with `@react-three/fiber` and `drei`, Lottie, ESLint and Prettier.

## Run locally

```bash
npm install
npm run dev      # http://localhost:3000
npm run build
```

## Structure

```
app/          layout, page and providers
components/   Hero, Grid, Steward, SchoolWork, ProgrammingLanguages, Footer
components/ui reusable UI pieces (BentoGrid, Globe, FloatingNav, ProjectCard, ...)
contexts/     language context
data/         content and translations
```

---

Get in touch on [LinkedIn](https://www.linkedin.com/in/andrej-meli%C5%A1ka-15278026b/).
