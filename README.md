# Role Model: High-Fidelity Prototype

CSCI 4800 Human-Computer Interaction, Group 5
Joshua Achiu, Agni Athreya, Chloe Malimban, Krisha Rathod

Role Model is a mobile app that helps people practice spotting AI-powered scams (especially spear phishing) in a safe setting, and gives them a simple way to check a real message before they act on it.

## Tool used

The prototype is a single interactive web page built with HTML, CSS, and JavaScript. It looks and behaves like an iPhone app (390 x 844 screen) and runs in any modern web browser (Chrome, Safari, Firefox, Edge). No installs, accounts, or permissions are needed.

## How to run it

- Open the prototype link: PROTOTYPE_LINK_HERE
- Or download `index.html` and open it in a web browser.
- On a laptop, the phone appears in the middle of the page with a short task guide next to it. On a real phone, the app fills the whole screen.
- Use the "Reset prototype" button to start over from a clean state.

## Task flows

1. **Practice a scenario (Simple).** On Home, tap a scenario card (for example "Your boss needs gift cards"). The messages appear like a chat. Pick answer A, B, or C. You get an outcome (Safe, Risky, or Scam), an explanation, and the clues you could have spotted. Tap "Try again" to pick a different answer, or "More scenarios" to go back.
2. **See your streak and badges (Simple).** Tap "Profile" in the bottom bar or tap the "3-day streak" button on Home. The profile shows the streak, scenarios done, badges won, and locked badges.
3. **Edit trusted contacts (Moderate).** Tap "Edit trusted contacts" on Home (or "Contacts" in the bottom bar). Tap "Add a trusted contact" to fill out a form, tap "Edit" on a contact to change it, or tap the trash button to remove one (with Undo).
4. **Check a real message (Complex).** Tap "Check a real message" on Home. Step 1: choose where the message came from and type or paste it (or tap "Use an example message"), then tap "Send for checking". Step 2: answer four Yes / No / Not sure questions. Step 3: see the risk level, the warning signs found, and what to do now. Tap "Call a trusted contact", pick someone, and a call screen opens. End the call and say how it went to finish the flow.

## Changes made from lo-fi testing

| Problem from testing | Fix in this prototype |
|---|---|
| A/B answer options did nothing | All 4 scenarios have 3 working answers, each with an outcome and clues |
| "Call a trusted contact" went to the profile page | It now opens a contact picker and a simulated call screen |
| "Edit" on contacts did nothing | Edit opens a form. Add and remove also work |
| Message description box looked like a placeholder, no send button | Labeled text box with help text and a clear "Send for checking" button |
| Profile icon was not recognized | Bottom bar with labeled icons, including "Profile" |
| Scenario cards did not look tappable | Cards have borders, arrows, larger text, and "Tap to start" |
| Streak number was unclear | Streak reads "3-day streak" on Home and "day streak" on Profile |

## Limitations

- All data is hard-coded sample data (user "Pat Rivera", contacts, scenarios). Nothing is saved, and refreshing or tapping Reset clears all changes.
- The message check does not use real AI. It scores the message with simple keyword matching plus the user's answers to the four questions.
- Calls are simulated. No real phone call is made.
- The streak does not change by day. It is fixed at 3 days for the demo.
- Only 4 practice scenarios are built. Badges unlock when you pick the safe answer.
- Built and tested for an iPhone-sized screen. It works in a desktop browser but is not tuned for tablets.
