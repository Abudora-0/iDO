# iDO

**English** | [اردو](README.ur.md) | [हिन्दी](README.hi.md) | [العربية](README.ar.md) | [Español](README.es.md)

A todo list that looks like a page from a paper planner. Tasks have a priority and an optional due date, and everything stays in your browser.

**Live demo:** https://ido-it.vercel.app/

## Features

- Mark each task Urgent, Soon or Whenever
- Set a due date with the built-in date picker. Overdue tasks are flagged
- Switch between Everything, To do and Done, or search the page
- Drag tasks into a new order with a mouse
- Undo a deletion for a few seconds after you make it
- Tear out all finished tasks at once
- Export the list to a `.json` file and import it again. Importing adds to your current list
- Press `/` to jump to the input and `Esc` to cancel an edit

## Built with

React 18, Vite, Tailwind CSS 3 and uuid.

## Run it locally

```bash
npm install
npm run dev      # development server
npm run build    # production build
```

## Good to know

Tasks are stored in `localStorage` under `ido-todos-v2`. There is no server, so clearing your browser data erases the list. Export it first if you want to keep it.

## Contributing and security

Read [CONTRIBUTING.md](CONTRIBUTING.md) and the [code of conduct](CODE_OF_CONDUCT.md) before opening a pull request. Report security problems privately, as described in [SECURITY.md](SECURITY.md).

## License

All rights reserved. The code is public so you can read it, but you may not copy, change, redistribute or sell it without written permission. See [LICENSE](LICENSE).
