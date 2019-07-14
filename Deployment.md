## Netlify

You can easily deploy the built front-end to Netlify, just globally install the Netlify CLI:

```bash
npm install -g netlify-cli
```

and add the following commands into the `"scripts"` object in the `package.json`:

```json
    "prenetlify": "npm run cleanup && npm run build:client",
    "netlify": "netlify deploy --prod --dir ./dist/static",
```

Now you can use `npm run netlify` to rebuild the front-end and deploy it to Netlify. **However** note that Netlify can't host the backend, so any pages that rely on making requests to your Express server won't work.