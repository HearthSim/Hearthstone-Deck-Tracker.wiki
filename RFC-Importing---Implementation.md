# RFC Importing

Based on [OpenGraph syntax](http://ogp.me/), HDT has support for importing decks from websites via `<meta>` tags.

## Implementation
### Required properties
- `x-hearthstone:deck`:  Name of the deck, HTML encoding is supported
- `x-hearthstone:deck:cards`: Comma separated list of CardId,, multiple copies need to be listed separately. E.g. `CARD_ID1, CARD_ID1` for two copies
- `x-hearthstone:deck:hero`: **CardId** of the the hero, **NOT** the class name (HERO_01, not Warrior)

### Optional properties
- `x-hearthstone:deck:url`: source url of the deck, HDT stored the pasted url when importing if not provided.

### Example
```
<head>
  ...
  <meta property="x-hearthstone:deck" content="Patron Warrior"/>
  <meta property="x-hearthstone:deck:hero" content="HERO_01"/>
  <meta property="x-hearthstone:deck:cards" content="NEW1_030,NEW1_030,EX1_001,EX1_001,..."/>
  <meta property="x-hearthstone:deck:url" content="http://www.hearthpwn.com/decks/612030-heroic-crone-1st-attempt"/>
  ...
</head>
```
See e.g. www.hearthnews.fr/decks/8081

