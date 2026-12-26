# TinyFence

TinyFence lets a parent choose which websites a child can open on a family Mac.

Each child gets their own Mac account. Only the websites you allow will open in Chrome, including each site’s subdomains and related domains. When they want a new site, they ask, and you answer from the parent account on the same Mac. A child account cannot open parent controls.

The current public download is the Mac app. Ubuntu, Windows, and phone products are not on this download page yet.

This repository is the public home for TinyFence. It holds the download page, the Mac disk image, and the place for families and the community to file requests and talk about the product.

- Download page: [https://soratakauchi.github.io/tinyfence-public/](https://soratakauchi.github.io/tinyfence-public/)
- How it works: [watch the walkthrough](https://soratakauchi.github.io/tinyfence-public/#watch)
- Security: [privacy and data transparency](https://soratakauchi.github.io/tinyfence-public/#security)
- Issues: [github.com/soratakauchi/tinyfence-public/issues](https://github.com/soratakauchi/tinyfence-public/issues)
- Discussions: [github.com/soratakauchi/tinyfence-public/discussions](https://github.com/soratakauchi/tinyfence-public/discussions)
- Core project: [TinyFence Core](https://github.com/users/soratakauchi/projects/1)
- Platforms project: [TinyFence Platforms](https://github.com/users/soratakauchi/projects/2)
- Security project: [TinyFence Security](https://github.com/users/soratakauchi/projects/3)

## Download

1. Install [Google Chrome](https://www.google.com/chrome/) if it is not already in Applications.
2. Open the [TinyFence download page](https://soratakauchi.github.io/tinyfence-public/), download [`TinyFence.dmg`](TinyFence.dmg), drag TinyFence to Applications, then open TinyFence.
3. If macOS blocked the download, right-click TinyFence and choose Open.
4. Confirm the disk image against [`SHA256SUMS`](SHA256SUMS). On the Mac, run `shasum -a 256 TinyFence.dmg` and match the result to that file.

Use an administrator account on an Intel or Apple silicon Mac running macOS 12 or newer. TinyFence includes its own runtime. Node, Xcode, Homebrew, and Command Line Tools are required only if you are building the app yourself.

Setup asks for Mac first-login defaults, the number of children, then each child’s name, password, and starting websites. If FileVault is on, setup asks for this Mac account password so each child can unlock the disk. After setup, parent controls open on this Mac.

If you cannot download the Mac app, [watch how TinyFence works](https://soratakauchi.github.io/tinyfence-public/#watch) and send comments from that page or in [Discussions](https://github.com/soratakauchi/tinyfence-public/discussions).

## Security

The [download page](https://soratakauchi.github.io/tinyfence-public/#security) has the public security promise. TinyFence keeps allow lists, website requests, and account passwords on the family Mac. There is no TinyFence cloud account. Remote notification will be optional, and a parent can leave it off. We aim to collect no family data on a public cloud except the minimum a chosen feature needs in order to work. The same section lists what stays on the Mac and what can leave it today.

## Roadmap

The [download page](https://soratakauchi.github.io/tinyfence-public/#roadmap) has the public roadmap. Mac is the current family download. The current download asks a child to use Chrome. The planned product lets a child use any browser, and unapproved websites stay closed. Ubuntu, then Windows, then phones come later, and only after a family can download and use that product. Later features include clearer parent and child pages, a parent view of child activity, approval from anywhere, and screen time by day and date. Account passwords stay on the family computer.

## Work tracks

TinyFence work is split into two public projects. Pick the lowest priority number first.

- [TinyFence Core](https://github.com/users/soratakauchi/projects/1): parent controls, child experience, edge cases, activity, approval from anywhere, and screen time.
- [TinyFence Platforms](https://github.com/users/soratakauchi/projects/2): make the current product market ready on Mac, Ubuntu, Windows, and phones, then bring later core features to each platform.
- [TinyFence Security](https://github.com/users/soratakauchi/projects/3): parent-only controls, closed unapproved sites, secret handling, and the same security bar on every platform.

A platform issue is done only when a family can download a finished installer, set it up, and use parent and child controls. Issues labeled `agent-ready` include the brief, acceptance checks, and constraints.

If a child can open a website the parent did not allow, or a child account can open parent controls, [report it privately](https://github.com/soratakauchi/tinyfence-public/security/advisories/new). Do not post bypass steps in a public issue.

## How to take part

Pick the form that matches the request. Search [open issues](https://github.com/soratakauchi/tinyfence-public/issues) and [existing discussions](https://github.com/soratakauchi/tinyfence-public/discussions) first so families can add to a thread that already exists.

| If you want to | Open |
| --- | --- |
| Report something that is broken | [Bug report](https://github.com/soratakauchi/tinyfence-public/issues/new?template=bug_report.yml) |
| Ask for a new capability | [Feature request](https://github.com/soratakauchi/tinyfence-public/issues/new?template=feature_request.yml) |
| Ask a question, share an idea, or talk with other families | [Discussions](https://github.com/soratakauchi/tinyfence-public/discussions) |

Use an issue when the request should be tracked to a yes, a no, or a later release. Use a discussion when you want conversation, setup help, or a first look at an idea.

Each form asks for **Kind** and a one-sentence **Summary**, then the fields needed to understand the request and carry it out. Fill every required field. First-time requests can follow the form as written.

Name the exact website address when a site stayed closed or opened. Approved sites are meant to include their subdomains and related domains, so `example.edu` and `www.example.edu` are worth checking together. On the current download, if a child opens another browser, TinyFence asks them to use Chrome. That page is expected behavior until the planned any-browser product ships.

If an idea is still taking shape, start in [Discussions](https://github.com/soratakauchi/tinyfence-public/discussions). Open a feature request once the wanted behavior is clear.

## Security reports

If a child can open a website the parent did not allow, or a child account can open parent controls, [report it privately](https://github.com/soratakauchi/tinyfence-public/security/advisories/new). Keep those details out of a public issue or discussion until a fix is published.

## Before you post

Write as a parent, teacher, or other adult who looks after a child’s Mac. Children can tell an adult what happened; an adult should file the request.

Keep the request about TinyFence. Leave these details out of public posts:

- Child, parent, or FileVault passwords
- Children’s full names, school names, or other personal details you would rather keep private
- Screenshots of a family Mac that show personal files, mail, or messages
- A working description of a way around the allow list

One request per issue or discussion. A website that stayed closed, a setup step that failed, and a new feature belong in separate threads.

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
- On the current download, Chrome is the allowed browser for the child. If a child opens another browser, TinyFence asks them to use Chrome.
- The planned product lets a child use any browser. Unapproved websites stay closed.
- Only websites the parent allowed will open, including that site’s subdomains and related domains. A child can ask for a new site. The parent allows or denies the request from parent controls on that Mac.
- Parent controls are for the parent account on that Mac. A child account cannot open them.
- Repair and uninstall are on the parent page. Uninstall leaves the child Mac accounts in place.
- The public download is the Mac disk image. Other platforms stay off this page until a family can download and use them.

## Releases

The current Mac download is `TinyFence.dmg` in this repository. The checksum is in `SHA256SUMS`. Newer builds replace those files on the [download page](https://soratakauchi.github.io/tinyfence-public/).
