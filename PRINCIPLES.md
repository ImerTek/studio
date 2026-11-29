# ImerTek principles

Each ImerTek app replaces an app that got worse by trying to earn money from its users. These
rules keep ImerTek apps from going the same way. A feature that breaks one of them doesn't ship,
however useful it is.

## 1. Free, and nothing to sell

- No price, no in-app purchases, no subscriptions and no tip jar.
- No ads, and no "pro" version that the free version nags you about.
- No prompts to rate the app, sign up, or try another product.

## 2. No accounts, no tracking

- Nothing to sign in to. The app works the moment it's installed.
- No analytics, crash-reporting or advertising SDKs, and no third-party code that phones home.
- The App Store privacy label is **Data Not Collected**. If an app ever couldn't say that
  truthfully, the feature that caused it is wrong.
- The studio website runs no analytics or trackers either.

## 3. On the device, and offline

- Your data stays in the app's own storage on your phone. It leaves only when you share or
  export it yourself.
- Everything the app does works without a network connection.
- Exports use ordinary formats (PDF, CSV, plain text), so your data is never stuck in the app.

## 4. One job, done well

- Each app does one thing, which you can describe in a sentence.
- Every new feature has to make that one thing better. If it doesn't, it belongs in a different
  app or nowhere.
- Use Apple's own frameworks before adding a dependency.

## 5. Accessible from the start

- VoiceOver labels on everything you can tap, and Dynamic Type for all text.
- These are part of a feature being finished, not a later clean-up.

## 6. Open by default

- An app's source is public under the MIT License, unless there is a reason to keep it private,
  and that reason is written down in its README.
- Every app has a page on the studio website with a description, privacy policy, support contact
  and a link to its source.

## 7. Honest about what the app is

- Never claim an app is approved, certified or endorsed by anyone it isn't.
- When an app is retired, say so plainly on its page and in its README, and tell users how to get
  their data out. See [APP_LIFECYCLE.md](APP_LIFECYCLE.md#retiring-an-app).
