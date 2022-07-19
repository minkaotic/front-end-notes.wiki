The **[Web Content Accessibility Guidelines (WCAG)](https://www.w3.org/WAI/standards-guidelines/wcag/)** are the current standard for Web Accessibility.

- They were created by the W3C which is also responsible for HTML and CSS standards
- The first version was published 1999, and provided the first international standard
- WCAG 1 contained 'success criteria' and 'levels of conformance'
- WCAG 2 introduced *POUR* => 4 principles
- WCAG 2.1 (June 2018) is the current recommended standard

## Perceivable
👉 Information and user interface components must be presentable to users in ways they can perceive. This principle is all about providing alternative methods of understanding your web content. 

1. Provide **text alternatives** for non-text content
   - `alt` attribute on images
   - `title` or `aria-*` attributes on icons
1. Provide alternative methods for **time-based media**
   - captions and transcripts
1. Ensure content is **adaptable** to be presented in different ways, to allow for customisation
   - use semantic HTML in a logical order
   - interfaces should be navigable in portrait as well as landscape orientation
   - user custom settings should not break our website
1. Make content **distinguishable**, i.e. easier to see/hear
   - ensure sufficient colour contrast
   - combine multiple visual cues incl. messaging/iconography rather than relying on colour alone to convey information
   - avoid auto-starting audio or video
   - website can be resized to 200% without loss of content/functionality

## Operable
👉 Users must be able to operate your interface without barriers.

1. Make all functionality available via **keyboard access**
   - navigable via tab key
   - no keyboard traps
   - have obvious focus indicators and logical focus order
1. Provide **enough time** to interact
   - users should be able to adjust or remove time limits on bookings etc. if they need extra time
1. Avoid content that causes **seizures and physical reactions**
   - allow users to disable distracting content
   - avoid animations that flash more than 3 times/second
1. Ensure web content is fully **navigable**
   - use proper HTML structure of [headings in a logical hierarchy](https://usability.yale.edu/web-accessibility/articles/headings) and semantic containers - this also helps skip content that is repeated on multiple pages, such as navigation
   - users can find content and determine where they are focused
   - provide a descriptive page `<title>` tag
   - purpose of a link should be clear from the link text, i.e. avoid 'click here' being the link
1. **Input modalities** - make inputs accessible beyond the keyboard
   - provide alternatives to complex interactions, e.g. complex touch screen gestures
   - use generous target sizes
   - also deals with motion, control labelling, touch targets, concurrent input mechanisms

## Understandable
👉 Users with disabilities must be able to understand your content.

1. Text content should be **readable**
   - use plain language
   - set language attributes appropriately so screen readers know how to pronounce content correctly:
    ```html
    <html lang="en">
      ...
      <body>
        <p>Main text is in English</p>
        <p lang="fr">Sauf pour cela qui est écrit en mauvais français</p>
      </body>
    </html>
    ```
1. Interfaces should be consistent and **predictable**
   - create predicable navigation
   - avoid unexpected changes in context: opening a new window, loading a new page, significantly rearranging page content or moving focus to a new component should only happen in response to clear user interaction
1. **Input assistance**: help users fix mistakes
   - make errors easy to spot and correct
   - when reporting form errors: make messages easy to notice and understand, highlight errors visually, keep instructions simple and accessible
   ![](https://github.com/minkaotic/front-end-notes/raw/master/img/failed-field-example.png)

## Robust
👉 Content must be robust enough that it can be interpreted by a wide variety of user agents, including assistive technologies.
1. maximise **compatibility** of user agents and assistive technologies
   - write valid HTML and use semantic markup
   - appearing [status messages](https://www.w3.org/WAI/WCAG21/Understanding/status-messages.html) don't receive focus + use an appropriate role so they can be perceived without interrupting the user

## Success Criteria
- 5 A, 7 AA and 5 AAA
- level up on each other (i.e. if you meet AA in an area you'll also meet A)
- single A sets a pretty low bar, not addressing a11ly for many users/situation
- recommended conformance is AA
