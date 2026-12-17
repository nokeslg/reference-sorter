# Reference sorter

A phone web app for sorting real reference work into yes, no and maybe, one deck per project.
Claude adds new decks here; you swipe; your picks go back to Claude and become a taste guide.

## Put it on your phone
- **iPhone:** open the site in Safari, tap Share, then Add to Home Screen.
- **Android:** open it in Chrome, tap the menu, then Add to Home screen (or Install app).

## Using it
Swipe right for yes, left for no, up for maybe, or use the buttons. After a yes you can tap what you
liked about it. Picks stay on your phone. When a deck is done, tap **Send my picks to Claude**: it opens
your share sheet, so pick Claude, or it copies the picks for you to paste into your chat.

## Adding a deck
Claude keeps the source in its project folder (`reference-sorter/`) and pushes with
`tools/push-app.sh`. A deck is `decks/<slug>/deck.json` plus `decks/<slug>/img/`, listed in
`decks/index.json`. A card's `image` can be a path in the deck folder or a full https address.

The site is set to stay out of search results. Every picture belongs to the artist named on its card.
