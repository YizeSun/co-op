# How to Write Useful Feedback

Useful feedback does not need to be long, but it must tell the developer what happened and why it matters.

## Minimum template

Copy this template into a comment on the test issue:

```text
Task completed:
What I liked:
What confused me:
My improvement suggestion:
Bugs found:
Device and OS:
```

## Example of useful feedback

```text
Task completed: Yes. I registered, created a project, and shared its link.
What I liked: Project creation took only two steps, and the button labels were clear.
What confused me: After opening the share sheet, I could not tell whether the link had been copied.
My improvement suggestion: Show a short "Copied" confirmation after copying the link.
Bugs found: The first tap on Share did nothing; the second worked.
Device and OS: iPhone 16 Pro, iOS 26.4, English.
```

## Example of invalid feedback

```text
Looks great, no issues, five stars.
```

This does not show what was tested or help the developer locate a problem, so it does not count as a completed test.

## Reporting a bug

When reporting a bug, include:

1. what you did;
2. what you expected;
3. what actually happened;
4. whether it happened again;
5. your device and OS version.

Screenshots can help, but remove names, email addresses, physical addresses, personal photos, and other private data before uploading.
