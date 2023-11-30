## What is Semantic Markup?

Oftentimes, simply using **HTML** to it's full capacity will get us most of the way towards having highly accessible websites!
- HTML (used correctly) is accessible, fault tolerant and backwards compatible by design
- there are about 120 HTML elements, the bulk of which is there to enable us to create semantic markup

**Semantic markup...?**
- = markup that conveys meaning about its contents
- this provides important information and clues to alternative means of navigating websites (including, but not limited to screen readers) and ensures a better experience for a wider variety of users
- it also results in enhanced usability, as default styling or behaviours will be applied, even in niche browsers who may not understand the latest CSS/JS features

## Text-level Semantic Elements
> **Always ask yourself:** should a piece of text look different for purely presentational reasons? If so, use the `<span>` element: this is semantically meaningless and intended to be used purely for presentational purposes. Otherwise, use the semantic elements below to indicate specific items in your website content.

> Conversely, we should **not** use the following elements for purely presentational reasons if the textual element in question does not match the indicated meaning.

- [`<em>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/em) - text with stressed emphasis
- [`<i>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/i) - indicates change in type of text, tone or mood (`The scientific name for cat is <i>FELIS CATUS</i>.`)
- [`<strong>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/strong) - signifies strong importance (`Contents might explode under pressure. <strong>USE EXTREME CAUTION</strong> when handling`)
- [`<b>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/b) - text that is highlight or draw reader's attention to text; does *not* convey extra importance
- [`<mark>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/mark) - text that is highlighted due to its significance or relevance to something
- [`<blockquote>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/blockquote) - large multiline quote from another source
- [`<q>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/q) - inline text quoted from another source; *adds the quotes for you!*
- [`<cite>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/cite) - title of a *work* being quoted from (not the author)
- [`<abbr>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/abbr) - an abbreviation or acronym
- [`<dfn>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/dfn) - a term being defined for the first time
- [`<small>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/small) - a side comment (disclaimers, legal restrictions, copyright, footnotes - stuff that is traditionally displayed in smaller font size); intended for small sections of texts - something like T&Cs would be main content instead