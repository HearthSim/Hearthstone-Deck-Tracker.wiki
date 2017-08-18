*Original discussion: [#2769](https://github.com/HearthSim/Hearthstone-Deck-Tracker/issues/2769)*

Based on [OpenGraph syntax](http://ogp.me/).

HDT supports importing decks from websites via `<meta>` tags. 

## Implementation
### Required properties
- `x-hearthstone:deck`:  Name of the deck, HTML encoding is supported
- `x-hearthstone:deck:deckstring`: The deck string of the deck. 
- `x-hearthstone:deck:cards`: Comma separated list of CardId, multiple copies need to be listed separately. E.g. `CARD_ID1, CARD_ID1` for two copies
- `x-hearthstone:deck:hero`: **CardId** of the the hero, **NOT** the class name (HERO_01, not Warrior)

Either `x-hearthstone:deck:deckstring` **OR** `x-hearthstone:deck:cards` + `x-hearthstone:deck:hero` is required.

### Optional properties
- `x-hearthstone:deck:url`: source url of the deck, HDT stores the pasted url when importing if not provided.

### Example

```html
<head>
  <meta property="x-hearthstone:deck" content="Patron Warrior"/>
  <meta property="x-hearthstone:deck:deckstring" content="AAECAR8GxwPJBLsFmQfZB/gIDI0B2AGoArUDhwSSBe0G6wfbCe0JgQr+DAA="/>
  <meta property="x-hearthstone:deck:url" content="http://www.hearthpwn.com/decks/612030-heroic-crone-1st-attempt"/>
  ...
</head>
```

OR

```html
<head>
  <meta property="x-hearthstone:deck" content="Patron Warrior"/>
  <meta property="x-hearthstone:deck:hero" content="HERO_01"/>
  <meta property="x-hearthstone:deck:cards" content="NEW1_030,NEW1_030,EX1_001,EX1_001,..."/>
  <meta property="x-hearthstone:deck:url" content="http://www.hearthpwn.com/decks/612030-heroic-crone-1st-attempt"/>
  ...
</head>
```

The `cards` and `hero` parameters are superceded by the `deckstring` parameter whenever possible. Client implementations SHOULD support both.


### Multiple decks per page

*Currently not supported by HDT*

If a page wants to advertise more than one deck, multiple sets of x-hearthstone OG tags can be specified on the page, in order of descending priority. Clients that do not support finding multiple decks at once *should* recognize the first set of tags only.

As per the opengraph spec, when specifying multiple decks, the `deck:hero`, `deck:cards` and `deck:url` properties *must* be specified after their matching `:deck` tag but before the next one. They thus end up looking like multiple blocks of single decks, just like Github does with `og:image`:

```html
    <meta property="og:image" content="https://assets-cdn.github.com/images/modules/open_graph/github-logo.png">
    <meta property="og:image:type" content="image/png">
    <meta property="og:image:width" content="1200">
    <meta property="og:image:height" content="1200">
    <meta property="og:image" content="https://assets-cdn.github.com/images/modules/open_graph/github-mark.png">
    <meta property="og:image:type" content="image/png">
    <meta property="og:image:width" content="1200">
    <meta property="og:image:height" content="620">
    <meta property="og:image" content="https://assets-cdn.github.com/images/modules/open_graph/github-octocat.png">
    <meta property="og:image:type" content="image/png">
    <meta property="og:image:width" content="1200">
    <meta property="og:image:height" content="620">
```