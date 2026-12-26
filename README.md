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

| If you want to | Use | Template |
| --- | --- | --- |
| Report something that is broken | [Bug report](https://github.com/soratakauchi/tinyfence-public/issues/new?template=bug_report.yml) | [Bug report](#bug-report) |
| Ask for a new capability | [Feature request](https://github.com/soratakauchi/tinyfence-public/issues/new?template=feature_request.yml) | [Feature request](#feature-request) |
| Ask how TinyFence works on a family Mac | [Q&A discussion](https://github.com/soratakauchi/tinyfence-public/discussions/new?category=q-a) | [Question](#question) |
| Talk through an idea that is still forming | [Ideas discussion](https://github.com/soratakauchi/tinyfence-public/discussions/new?category=ideas) | [Idea](#idea) |
| Share how your family or school uses TinyFence | [Show and tell](https://github.com/soratakauchi/tinyfence-public/discussions/new?category=show-and-tell) | [Show and tell](#show-and-tell) |
| Talk about anything else around TinyFence | [General discussion](https://github.com/soratakauchi/tinyfence-public/discussions/new?category=general) | [General](#general) |

Use an issue when the request should be tracked to a yes, a no, or a later release. Use a discussion when you want conversation, setup help, or a first look at an idea.

GitHub opens a form for each of these. The templates below use the same fields, so a first request can be drafted here and pasted if needed. Keep the field names. A reader can scan **Kind** and **Summary** and grasp the ask. An implementation pass can take the remaining fields as the work to fix or build.

Every request starts the same way:

```markdown
### Kind
bug | feature | question | idea | story | general

### Summary
One sentence that states the ask.
```

### Bug report

Use this when TinyFence did something other than what a parent or child needed.

Open the [bug report form](https://github.com/soratakauchi/tinyfence-public/issues/new?template=bug_report.yml), or copy this template:

```markdown
### Kind
bug

### Summary
The school site stayed closed after I allowed example.edu

### Mac
Apple silicon | Intel | Not sure

### macOS version
macOS 15.2

### Where this happened
Download or install | Setup | Child account | Parent controls | Uninstall or repair | Other

### Account
Parent | Child | Both | Not sure

### Website address
https://www.example.edu

### Expected
Chrome should open the school site.

### Actual
Chrome showed a blank page.

### Steps
1. Sign in to the child account
2. Open Chrome
3. Visit https://www.example.edu

### How often
Every time | Sometimes | Once | Not sure

### Error text
None shown
```

Fill **Summary** with the problem in one sentence. Name the exact website address when a site stayed closed or opened. Approved sites are meant to include their subdomains and related domains, so `example.edu` and `www.example.edu` are worth checking together.

If a child opens another browser, TinyFence asks them to use Chrome. That page is expected behavior.

If a child can open a website the parent did not allow, or a child account can open parent controls, use the [security report](#security-report) template in a private advisory.

### Feature request

Use this when the wanted behavior is clear enough to track and build.

Open the [feature request form](https://github.com/soratakauchi/tinyfence-public/issues/new?template=feature_request.yml), or copy this template:

```markdown
### Kind
feature

### Summary
Let a parent allow a site for one afternoon, then close it again

### Who needs this
Parent | Child | Teacher or other adult looking after a child’s Mac | Household with several children | Other

### What happens today
Once a site is allowed, it stays allowed until a parent removes it.

### What should happen
A parent can allow a site until a chosen time. After that time, the site stays closed again.

### Parent flow
1. Open parent controls
2. Allow the site
3. Choose how long it stays open

### Child flow
1. The child asks for the site
2. After the parent allows it, the child opens it in Chrome
3. After the chosen time, the site stays closed

### Allow-list impact
Yes | No | Not sure

### Acceptance
- A parent can allow a site for a chosen length of time
- The child can open that site in Chrome while it is allowed
- After the time ends, the site stays closed
- Other allowed sites keep working as before

### Out of scope
Remote approval from another device
```

Write **Acceptance** as checks a later build must pass. Those lines are the implementation brief.

If the idea is still taking shape, start with the [Idea](#idea) template in Discussions, then open a feature request once the wanted behavior is clear.

### Question

Use this when you need help using TinyFence on a family Mac.

Open a [Q&A discussion](https://github.com/soratakauchi/tinyfence-public/discussions/new?category=q-a), or copy this template:

```markdown
### Kind
question

### Summary
Where does a parent review a child’s website request?

### What I am trying to do
Answer a request after the child asks for a new site.

### What I already tried
I opened TinyFence on the parent account.

### Mac
Apple silicon | Intel | Not sure

### macOS version
macOS 15.2

### Account
Parent | Child | Both | Not sure
```

### Idea

Use this when the family situation is clear and the product change is still forming.

Open an [Ideas discussion](https://github.com/soratakauchi/tinyfence-public/discussions/new?category=ideas), or copy this template:

```markdown
### Kind
idea

### Summary
A calmer way for a child to wait after asking for a site

### Family situation
The child asks for a site, then keeps trying the address while waiting.

### Possible change
Show the child that the request is waiting, and what to do until a parent answers.

### Open questions
- Should the waiting page name the site?
- Should the child be able to cancel the request?
```

When the wanted behavior is clear, move it to a [feature request](#feature-request).

### Show and tell

Use this to share how a family, classroom, or household uses TinyFence.

Open a [Show and tell discussion](https://github.com/soratakauchi/tinyfence-public/discussions/new?category=show-and-tell), or copy this template:

```markdown
### Kind
story

### Summary
Two children share one Mac, each with their own website list

### Who uses TinyFence
A household with two children and one parent Mac account

### What works well
Each child signs in to their own account and opens only the sites on their list.

### What is still hard
Keeping the two lists in mind when a school site is added for one child
```

### General

Use this for community notes that are not a bug, feature, question, idea, or story.

Open a [General discussion](https://github.com/soratakauchi/tinyfence-public/discussions/new?category=general), or copy this template:

```markdown
### Kind
general

### Summary
A short note for other families setting up TinyFence

### Details
What you want other people to know, ask, or talk through.
```

### Security report

Use this when a child can open a website the parent did not allow, or a child account can open parent controls. File it as a [private advisory](https://github.com/soratakauchi/tinyfence-public/security/advisories/new). Keep these details out of a public issue or discussion until a fix is published.

```markdown
### Kind
security

### Summary
A child account opened a site that was not on the allow list

### Mac
Apple silicon | Intel | Not sure

### macOS version
macOS 15.2

### Account
Child

### Website address
https://www.example.com

### What the child could do
Describe the result. Leave out a working recipe for repeating it.

### What a parent had allowed
List the sites that were allowed for that child, using example names if needed.
```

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
- Chrome is the allowed browser for the child.
- Only websites the parent allowed will open. A child can ask for a new site. The parent allows or denies the request from parent controls on that Mac.
- Parent controls are for the parent account on that Mac.
- Repair and uninstall are on the parent page. Uninstall leaves the child Mac accounts in place.

## Releases

The current Mac download is `TinyFence.dmg` in this repository. The checksum is in `SHA256SUMS`. Newer builds replace those files on the [download page](https://soratakauchi.github.io/tinyfence-public/).
