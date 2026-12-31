# Tally Week

A weekly training log that installs on an iPhone Home Screen (or a Mac Dock) and runs full screen, like an app.
Log gym, classes, runs, food, rest, your own meds and caffeine per day, Monday to Sunday, with a year view, patterns and Kev,
a grumpy kettlebell whose mood follows your week.

No App Store, no account with anyone but GitHub, and no server. Your log is one file in a private GitHub repository
that only you can open.

## Just trying it

Open **https://samhardidge-afk.github.io/tally-week/** and tap **Not now** on the sync box. (Its other buttons are for Sam's own log.) Everything you log is
kept in that browser on that device only. Nothing is sent anywhere. To keep your days across devices, set up your own
log below (your days on that device come with you).

## Use it yourself

You need a free GitHub account. This takes about five minutes, all in a browser, and you never install anything.

### 1. Make your private log

Open this link while signed in to GitHub:
**[github.com/new?name=tally-week-data&visibility=private](https://github.com/new?name=tally-week-data&visibility=private&owner=%40me&description=My+Tally+Week+log)**

The name `tally-week-data` and **Private** are already filled in. Scroll down and click **Create repository**.
Leave it empty: the app writes the file itself on the first sync.

### 2. Make a key

Open this link:
**[Make a Tally Week key](https://github.com/settings/personal-access-tokens/new?name=Tally+Week&description=Lets+Tally+Week+read+and+write+my+tally-week-data+log&expires_in=366&contents=write)**

It opens GitHub's **New fine-grained personal access token** page with the name, a one-year expiry and the
**Contents: Read and write** permission already filled in. You only pick the repository:

1. Under **Repository access**, choose **Only select repositories**.
2. In the **Select repositories** dropdown, pick **tally-week-data**.
3. Click **Generate token** at the bottom, and copy the key it shows (it starts with `github_pat_`).
   GitHub shows it only once, so save it in your password manager.

The key can only read and write that one repository. It can't touch anything else in your account.

### 3. Connect the app

1. Open **https://samhardidge-afk.github.io/tally-week/** on your phone in Safari.
2. Tap the **More** button (three dots) next to the address bar, then **Share**. Scroll down and tap
   **Add to Home Screen** (if it isn't there, tap **Edit Actions** at the bottom and add it). Leave **Open as Web App**
   on, tap **Add**, then open Tally Week from the Home Screen. On older iPhones the Share button is right in the bottom bar.
3. In the sync box, tap **Use my own log**, type your GitHub username (not your email), paste the key and tap **Connect**.

Do step 3 once in each place you use it: each Home Screen or Dock app keeps its own copy of the key.
On a Mac, open the link in Safari and choose **File**, then **Add to Dock**.

When the key runs out after a year, the app shows **Reconnect**: make a new key with the same link and paste it in.

### Your own copy (optional)

Steps 1 to 3 use Sam's copy of the app with your own log. Your log stays yours, but the app's code updates whenever
Sam changes it. If you'd rather run your own copy:

1. On this page, click **Fork** in the top-right corner, then **Create fork**.
2. In your fork, click **Settings**, then **Pages** in the sidebar. Under **Build and deployment**, under **Source**,
   choose **Deploy from a branch**, pick `main` and `/ (root)`, and click **Save**. After a minute your copy is at
   `https://<your username>.github.io/tally-week/`.
3. Do steps 1 and 2 above, then open your own link and paste the key. Your copy finds your log by itself, so there's no
   username to type.

To get later updates, open your fork, click **Sync fork**, then **Update branch**.

GitHub Pages on a free account needs the fork to be public. That's fine: the fork holds only the app's code, never
your log.

## How it works

- **App:** plain HTML, CSS and JavaScript in `index.html`, with `manifest.webmanifest` and `sw.js` so it installs and
  opens offline. No build step.
- **Your log:** never stored in the app's repository. Each device saves to its own storage first, then syncs one
  `data.json` in `<your username>/tally-week-data` through the GitHub API. Changes from different devices are merged
  day by day.
- **Your key:** kept only in that device's app storage and sent only to `api.github.com`.

Quick-log links: add `#log-gym`, `#log-class`, `#log-run`, `#log-food` or `#log-today` to the app's address to open
today's entry directly (handy for a Shortcuts button).

## Licence

MIT. See `LICENSE`.
