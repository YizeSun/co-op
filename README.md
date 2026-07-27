# Co-op

[中文入口](README.zh-CN.md)

> Test one app. Help one developer. One per day.

Co-op is a small peer-testing community for iOS developers. Test one released app carefully and leave useful product feedback. If you have a released App Store app, you can offer it for testing too.

### [Join the community](https://github.com/YizeSun/co-op/issues/new?template=join.yml)

### [Find an app to test](https://github.com/YizeSun/co-op/issues?q=is%3Aissue%20is%3Aopen%20%22%5BOPEN%5D%22%20in%3Atitle)

### [Provide an App Store Link for Testing](https://github.com/YizeSun/co-op/issues/new?template=offer-app.yml)

## Three steps

1. Join the community and tell us about your testing setup.
2. If you have a released App Store app, offer it for testing.
3. Test one released app marked `[OPEN]` and submit specific feedback.

## How app tasks are created

Use the app-offer form to provide a live App Store link, a short description of the test, and one question you want answered. It does not upload source code, project files, builds, credentials, or private material. Maintainers review the link and may create an `[OPEN]` task from it.

## Pilot access

The pilot runs through GitHub Issues. You need a GitHub account to join, claim a test, and submit feedback; no separate Co-op account is required at this stage.

The pilot starts as a small peer-testing group for iOS developers. We aim to include up to ten people, onboarded in small waves so every task can be handled manually. The first wave has four people; later waves open after the previous group completes its initial tests.

## The daily rule

**Each person may claim one test per day and must finish it before claiming another.**

To claim a test, comment `I'd like to test this` on an `[OPEN]` issue. A maintainer will confirm the assignment and change the title to `[IN TESTING]`.

## What counts as useful feedback?

After testing, post this template as a comment on the same issue:

```text
Task completed:
What I liked:
What confused me:
My improvement suggestion:
Bugs found:
Device and OS:
```

Feedback may be negative. We review whether it is genuine, specific, and based on the requested test—not whether it praises the app.

## Current scope

The pilot currently accepts only:

- apps already released on the App Store;
- apps suitable for public use and feedback;
- apps without highly confidential features, sensitive data, or undisclosed trade secrets.

The pilot does not accept TestFlight-only, unreleased, NDA, private, or confidential projects. Never post an Apple Account email address, real name, internal document, source code, credential, or other private information in an issue.

## What this is not

- an App Store rating or review exchange;
- a download, ranking, or review manipulation service;
- professional outsourced QA;
- a place to share source code or design files.

No task may ask testers to leave an App Store rating or review.

## Task status

| Title | Meaning |
|---|---|
| `[OPEN]` | Waiting for a tester |
| `[IN TESTING]` | A tester has been assigned |
| `[AWAITING CONFIRMATION]` | Feedback has been submitted |
| `[DONE]` | The developer confirmed completion |

Participants normally only need to look for `[OPEN]` tasks. Maintainers manage status changes.

## Documentation

- [Community rules](RULES.md)
- [How to participate](CONTRIBUTING.md)
- [How to write useful feedback](docs/FEEDBACK_GUIDE.md)
- [Privacy, confidentiality, and IP](docs/PRIVACY_AND_IP.md)
- [What is public in Co-op](docs/DATA_VISIBILITY.md)
- [Moderation, reports, and appeals](docs/MODERATION.md)
- [Frequently asked questions](docs/FAQ.md)

By joining or participating in a task, you agree to follow the community rules.
