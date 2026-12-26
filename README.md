# TinyFence

TinyFence lets a parent choose which websites a child can open on a family Mac.

Each child gets their own Mac account. Only the websites you allow will open in Chrome. When they want a new site, they ask, and you answer from the parent account on the same Mac.

This repository is the public home for TinyFence. It holds the download page, the Mac disk image, and the place for families and the community to file requests and talk about the product.

- Download page: [https://soratakauchi.github.io/tinyfence-public/](https://soratakauchi.github.io/tinyfence-public/)
- Issues: [github.com/soratakauchi/tinyfence-public/issues](https://github.com/soratakauchi/tinyfence-public/issues)
- Discussions: [github.com/soratakauchi/tinyfence-public/discussions](https://github.com/soratakauchi/tinyfence-public/discussions)

## Download

1. Install [Google Chrome](https://www.google.com/chrome/) if it is not already in Applications.
2. Open the [TinyFence download page](https://soratakauchi.github.io/tinyfence-public/), download [`TinyFence.dmg`](TinyFence.dmg), drag TinyFence to Applications, then open TinyFence.
3. If macOS blocked the download, right-click TinyFence and choose Open.
4. Confirm the disk image against [`SHA256SUMS`](SHA256SUMS) if you want to check the file you downloaded.

Use an administrator account on an Intel or Apple silicon Mac running macOS 12 or newer. TinyFence includes its own runtime. Node, Xcode, Homebrew, and Command Line Tools are required only if you are building the app yourself.

Setup asks for Mac first-login defaults, the number of children, then each child’s name, password, and starting websites. If FileVault is on, setup asks for this Mac account password so each child can unlock the disk. After setup, parent controls open on this Mac.

## How to take part

Pick the place that matches the request. Search [open issues](https://github.com/soratakauchi/tinyfence-public/issues) and [existing discussions](https://github.com/soratakauchi/tinyfence-public/discussions) first so families can add to a thread that already exists.

| If you want to | Use |
| --- | --- |
| Report something that is broken | [Bug report](https://github.com/soratakauchi/tinyfence-public/issues/new?template=bug_report.yml) |
| Ask for a new capability | [Feature request](https://github.com/soratakauchi/tinyfence-public/issues/new?template=feature_request.yml) |
| Ask how TinyFence works on a family Mac | [Q&A discussion](https://github.com/soratakauchi/tinyfence-public/discussions/new?category=q-a) |
| Talk through an idea that is still forming | [Ideas discussion](https://github.com/soratakauchi/tinyfence-public/discussions/new?category=ideas) |
| Share how your family or school uses TinyFence | [Show and tell](https://github.com/soratakauchi/tinyfence-public/discussions/new?category=show-and-tell) |
| Talk about anything else around TinyFence | [General discussion](https://github.com/soratakauchi/tinyfence-public/discussions/new?category=general) |

Use an issue when the request should be tracked to a yes, a no, or a later release. Use a discussion when you want conversation, setup help, or a first look at an idea.

Blank issues are turned off so each request starts with the same useful questions.

## Before you post

Write as a parent, teacher, or other adult who looks after a child’s Mac. Children can tell an adult what happened; an adult should file the request.

Keep the request about TinyFence. Leave these details out of public posts:

- Child, parent, or FileVault passwords
- Children’s full names, school names, or other personal details you would rather keep private
- Screenshots of a family Mac that show personal files, mail, or messages
- A working description of a way around the allow list

One request per issue or discussion. A website that stayed closed, a setup step that failed, and a new feature belong in separate threads.

## Filing a bug report

A useful bug report lets someone else reproduce the problem on another Mac.

Include:

- Whether the Mac is Intel or Apple silicon
- The macOS version
- Whether the problem happened during setup, on a child account, or on the parent account
- The website or app involved
- What you expected TinyFence to do
- What actually happened
- The steps that lead to the problem, in order

If a site that you allowed stayed closed, or a site you did not allow opened, name the exact address. Approved sites are meant to include their subdomains and related domains, so `example.com` and `www.example.com` are worth checking together.

Chrome is the allowed browser. If a child opens another browser, TinyFence asks them to use Chrome. That page is expected behavior.

## Requesting a feature

Start with the family situation, then the change you want.

A strong feature request answers:

- Who needs this: a parent, a child, a teacher, or a household with several children
- What happens today
- What should happen instead
- How a parent would use it on the same Mac
- Whether it changes which websites a child can open

Ideas that are still taking shape can begin in [Ideas](https://github.com/soratakauchi/tinyfence-public/discussions/new?category=ideas). Move the idea to a feature request once the wanted behavior is clear.

## What happens to a request

Requests stay on GitHub so other families can find the answer later.

A request may be:

- Answered in the same thread
- Turned into a tracked issue
- Combined with an earlier request
- Kept open for a later release
- Closed when it sits outside what TinyFence is for

TinyFence is a Mac product for parent-chosen websites on a child’s own Mac account. Requests that keep that purpose in view are the ones most likely to shape the next release.

## Current product shape

These points help requesters describe a problem against the product as it works today:

- TinyFence runs on a family Mac. Intel and Apple silicon, macOS 12 or newer.
- Each child uses their own Mac account. The parent uses an administrator account on the same Mac.
- Chrome is the allowed browser for the child.
- Only websites the parent allowed will open. A child can ask for a new site. The parent allows or denies the request from parent controls on that Mac.
- Parent controls are for the parent account on that Mac.
- Repair and uninstall are on the parent page. Uninstall leaves the child Mac accounts in place.

## Security reports

If a child can open a website the parent did not allow, or a child account can open parent controls, [report it privately](https://github.com/soratakauchi/tinyfence-public/security/advisories/new). Keep the details out of a public issue or discussion until a fix is published.

## Releases

The current Mac download is `TinyFence.dmg` in this repository. The checksum is in `SHA256SUMS`. Newer builds replace those files on the [download page](https://soratakauchi.github.io/tinyfence-public/).
