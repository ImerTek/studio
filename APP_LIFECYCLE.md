# App lifecycle

Checklists for the three points in an ImerTek app's life where something is easy to forget.

## Starting an app

- [ ] The app's job fits in one sentence, and none of the [principles](PRINCIPLES.md) stands in
      its way.
- [ ] Create a repo in the ImerTek GitHub organization: a short lowercase name, public, MIT
      `LICENSE`.
- [ ] Write a `CLAUDE.md` from
      [shared-docs' template](https://github.com/CuWilliams/shared-docs/blob/main/meta/CLAUDE_MD_TEMPLATE.md).
      Say in it whether Claude may run the tests.
- [ ] Use the house defaults for an Xcode project unless there is a reason not to: SwiftUI,
      SwiftData, iOS 18 minimum, Swift 5 language mode, `SWIFT_DEFAULT_ACTOR_ISOLATION = MainActor`,
      Swift Testing. Keep logic with no UI in a local Swift package that imports only Foundation,
      so it can be tested without a simulator.
- [ ] Code taken from another ImerTek or CuWilliams repo arrives in one commit that names where it
      came from. Once a **second** app needs the same code, move it to a shared package rather
      than keeping two copies.
- [ ] Add the app to the table in this repo's [README](README.md).

## Releasing an app

- [ ] The app's page on the studio website is live, with a description, screenshots, the privacy
      policy (from [the template](PRIVACY_POLICY_TEMPLATE.md)), a support contact and a source
      link. App Store Connect needs the privacy and support URLs before it will accept a
      submission.
- [ ] App Store privacy label: **Data Not Collected**. Check that it's true: no third-party SDKs,
      no network calls you didn't write.
- [ ] Price: free. No in-app purchases set up.
- [ ] A short TestFlight run in the household on real devices, including VoiceOver and the
      largest Dynamic Type size.
- [ ] Tag the release in the repo and add it to the app's changelog.

## Retiring an app

Learned from retiring GFPriceChecker in November and December 2026.

- [ ] Tell users plainly: a note at the top of the README and on the app's web page saying it's
      no longer developed, and how to export their data before the last build stops working.
      TestFlight builds expire after 90 days.
- [ ] Remove the app from sale in App Store Connect, or let the last TestFlight build expire.
- [ ] If the app had **its own domain**, remove the GitHub Pages custom domain (and the `CNAME`
      file) *in the week before* the domain lapses. Do it earlier and the site goes dark early.
      Do it later, and a lapsed domain still pointing at GitHub Pages can be taken over by someone
      else. Apps that live on the studio site avoid this.
- [ ] Archive the GitHub repo. It becomes read-only, stays public, and can be unarchived if it's
      ever needed again.
- [ ] Mark the app as retired in this repo's [README](README.md), and in any shared documents
      that describe it.
