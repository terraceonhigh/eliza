# Eliza

A parody chat app that runs Joseph Weizenbaum's ELIZA (1966, DOCTOR script) in your browser,
dressed as an AI wellness app with a mail-order PhD. Three models: Sedona (good, instant crystals), Manhattan (better, meter running), Vienna (our best, slowest, asks about your mother). The "reflection" trace is the real reasoning:
which rule matched, which response the die picked, which pronouns got swapped.

Pure pattern matching, no AI, no server: nothing you type leaves the page. Sessions are saved in your browser (localStorage) only; Incognito saves nothing; "Forget everything" wipes them.
Eliza is not a therapist. In crisis in Canada, call or text 9-8-8.

Live: https://eliza.terrace.zone

## Eliza Plus (stub)

`PLUS_URL` near the top of the script in `index.html` takes the checkout link (Ko-fi / Buy Me a
Coffee membership, Stripe subscription Payment Link, or Lemon Squeezy). Point its success redirect
at `https://eliza.terrace.zone/?member=1`. Empty means Plus shows "Opening soon" and Vienna is free.
Honour system on purpose. Perks: Vienna and Dr. Eliza's Case Notes (monthly letter).
For entertainment purposes only.
