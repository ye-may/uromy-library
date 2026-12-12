# Uromy library

Each deck has its own folder containing a README and a `deck.md` file in the Uromy Markdown card format, version 1. Cards are in catalog order. Images are relative to the deck file.

Each card starts with an exact line `<!-- card: <uuid> -->` immediately after its opening `---` delimiter and before its front. Give every new card a unique UUID; keep that UUID unchanged when editing or reordering the card within its deck so subscribers retain their study progress. Never reuse an ID for a different card. The final closing delimiter has no card ID.

## Decks

- [Personal Finance Basics](personal-finance-basics/) — Budgeting, saving, credit, and investing fundamentals that build financial security
- [Health & Wellness Basics](health-and-wellness-basics/) — Nutrition, sleep, exercise, and everyday first aid - science-backed basics for daily health
- [Online Safety & Privacy](online-safety-and-privacy/) — Passwords, phishing, scams, and data habits - how to stay safe online
- [World Capitals](world-capitals/) — Practice capitals for the 193 UN member states plus the Holy See and State of Palestine. Each front shows the country flag. Data: Wikidata structured data (CC0); flags: flag-icons 7.3.2 (MIT). Some answers note multiple or disputed capitals.

Flag images are derived from flag-icons 7.3.2; see [the license](world-capitals/flags/LICENSE). World Capitals data is from Wikidata (CC0).

Uromy synchronizes this library when its backend starts. Existing card UUIDs preserve study progress; removed cards remain available to subscribers.
