# forage

A personal book library: a Go server that serves an installable web app (PWA) and its API. The app is the only interface. It's built for an iPhone and works offline, syncing with the server when it can.

## Develop

Needs Go.

```
make            # fmt, vet, test, build ./forage-server
make run        # local server on :8091 with API key "dev", serving the app from disk
make deploy     # test, back up the live database, upload, swap, restart and verify
```

`make help` lists the other targets. `CLAUDE.md` describes the code, `PRODUCT.md` and `DESIGN.md` what the app is for and how it looks, and `BACKUP_PLAN.md` how the data is protected.

Split out of [kit](https://github.com/jeffdc/kit) with its history.
