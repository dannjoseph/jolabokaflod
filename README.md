# 📚 Jólabókaflóð – Family Christmas Book Exchange

A simple, festive, anonymous book exchange generator inspired by the Icelandic Christmas tradition of Jólabókaflóð (Christmas Book Flood).

This application is designed for our family to exchange books on Christmas Eve without revealing everyone's assignments or relying on third-party gift exchange services.

## 🎄 Event Details

- **Event:** Family Jólabókaflóð
- **Date:** December 24, 2026
- **Participants:** Denise, Jeffrey, Lisa, Jordan and Julia
- **Gift budget:** Unlimited
- **Gifts per person:** Two books

## 📖 Exchange Rules

- Each participant randomly draws two different people.
- Nobody can draw themselves.
- Everyone gives two books and receives two books.
- Participants should only reveal their own assignments.
- All assignments remain consistent throughout the exchange.

## ✨ Features

- One shareable link for the entire family.
- Consistent randomized assignments.
- No organizer dashboard revealing assignments.
- No accounts, passwords or registration.
- No email addresses or phone numbers required.
- No database, cookies or local storage.
- No external libraries or dependencies.
- Mobile-friendly design.
- Festive green and gold Christmas theme.
- Free hosting through GitHub Pages.

## 🚀 Installation and Hosting

This application is a standalone website built using HTML, CSS and JavaScript.

### GitHub Pages Setup

1. Create a GitHub repository named `jolabokaflod`.
2. Set the repository visibility to Public for standard free GitHub Pages hosting.
3. Upload the `index.html` file to the root of the repository.
4. Open the repository's **Settings**.
5. Navigate to **Pages**.
6. Under **Build and deployment**, select **Deploy from a branch**.
7. Select the `main` branch.
8. Select `/ (root)` as the folder.
9. Click **Save**.
10. Wait for GitHub Pages to publish the website.

The website will be available at:

`https://YOUR-USERNAME.github.io/jolabokaflod/`

Replace `YOUR-USERNAME` with your GitHub username.

## 🎁 How to Organize the Exchange

1. Open the published website.
2. Click **Create family link**.
3. Click **Copy family link**.
4. Save the generated link somewhere safe.
5. Share the exact same link with all five participants.

The organizer does not need to view any assignments when creating the exchange.

**Important:** Only generate one family link. Creating another link may produce a different set of assignments.

## 👤 Participant Instructions

1. Open the shared family link.
2. Select your own name.
3. Confirm your identity.
4. Reveal your two secret book recipients.
5. Purchase a book for each recipient.
6. Click **Hide my picks** when finished.
7. Keep your assignments secret until Christmas Eve.

You can revisit the same link whenever you need to remember your picks.

## 🔄 How Assignments Are Preserved

The application uses a deterministic randomization algorithm and a randomly generated seed embedded in the shared URL.

An example link is:

`https://YOUR-USERNAME.github.io/jolabokaflod/#a7b3c921`

The characters following the `#` represent the random seed.

Every participant using the same seed will receive the same consistent set of assignments.

| Action | Result |
|---|---|
| Refresh the website | Same picks |
| Close and reopen the link | Same picks |
| Use another browser | Same picks |
| Use another device | Same picks |
| Clear browser cookies | Same picks |
| Return on Christmas Eve | Same picks |
| Generate a new family link | Potentially different picks |

Assignments are calculated directly in each participant's browser rather than stored in a database.

As long as the shared link, participant list and randomization algorithm remain unchanged, the assignments will remain consistent indefinitely.

## 🔒 Privacy and Security

This application is designed for a trusted family group.

- No personal contact information is collected.
- No participant accounts are required.
- No assignments are stored on a server.
- No assignments are displayed during exchange creation.
- The organizer has no special access to everyone's assignments.
- The random seed is contained in the URL fragment, which is not normally transmitted to the hosting server.
- Assignments are calculated locally within the browser.

### Privacy Limitations

This application provides casual privacy rather than cryptographic secrecy.

Participants are trusted to select only their own names. Someone intentionally selecting another person's name or inspecting the JavaScript code could discover other assignments.

Because GitHub Pages uses a public repository in this configuration, participant first names and application source code are publicly visible.

The shared link should only be distributed to participating family members.

## ⚙️ Technical Overview

The application uses:

- **HTML5:** Website structure.
- **CSS3:** Responsive layout and festive styling.
- **Vanilla JavaScript:** Assignment generation and user interaction.
- **Web Crypto API:** Random seed generation.
- **Seeded pseudorandom number generator:** Consistent assignments across devices.
- **GitHub Pages:** Static website hosting.

The assignment algorithm shuffles the participant list and selects two distinct, nonzero circular offsets. This guarantees that every participant gives and receives exactly two gifts without drawing themselves.

## 📁 Repository Structure

```
jolabokaflod/
├── index.html
└── README.md
```

## ⚠️ Important Reminders

- Generate the family link only once.
- Save a copy of the original link.
- Share the same link with everyone.
- Do not modify the participant list or drawing algorithm after distributing the link.
- Only reveal your own assignments.
- Keep your recipients a secret.

## 🧪 Testing Status

The application has been designed to satisfy the exchange rules but has not yet been runtime-tested or verified on GitHub Pages.

Test the website before distributing the official family link.

## 🇮🇸 About Jólabókaflóð

Jólabókaflóð translates to "Christmas Book Flood." It is an Icelandic Christmas tradition centered around giving books during the holiday season and enjoying them on Christmas Eve.

Our family version celebrates the tradition through a secret, randomized book exchange.

---

**Five family members. Ten books. One wonderful Christmas Eve.**

📚 Give two books. Receive two books. Keep the magic a secret.

**Gleðileg jól! — Merry Christmas!** 🎄
