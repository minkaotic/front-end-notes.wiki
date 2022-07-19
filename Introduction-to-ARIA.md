- ARIA stands for "Accessible Rich Internet Applications", and is part of the Web Accessibility Initiative (WAI) of the W3C
- The ARIA spec / suite of documents defines a way to make content and web applications more accessible, by mapping **simulated Web controls to equivalent control types in Assistive Technology**
- ARIA [roles](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Roles) and [attributes](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Attributes) can be added to HTML to better communicate information (name, role, state, etc.) to support Assistive Technology usage


## Use cases
- 👉 ***NOTE: ARIA is predominantly intended for custom widgets FOR WHICH THERE ISN'T A NATIVE HTML CONTROL***

### Custom widgets usage
![image](https://user-images.githubusercontent.com/61824392/179563482-0c42395a-5dc8-4559-b70e-eb9e67ce9583.png)

- In these cases, ARIA works by integrating with the [accessibility tree](https://developer.mozilla.org/en-US/docs/Glossary/Accessibility_tree), adding information so that it can be interpreted by assistive technology
- Useful ARIA roles: `tablist`, `menu` + `menuitem`, `tree` + `treeitem`, `switch`, `combobox`, `checkbox`/`radio`, `button`, `presentation` (used for non-interactive control)

#### Example: ARIA Solution for Tabs
Vanilla HTML - lacks appropriate role and state information
```HTML
<div class="tabs">
  <button>Description</button>
  <button>Reviews</button>
  <button>Changelog</button>
</div>
```

With ARIA - adds role and state information
```HTML
<div role="tablist">
  <button role="tab" aria-expanded="true">Description</button>
  <button role="tab" aria-expanded="false">Reviews</button>
  <button role="tab" aria-expanded="false">Changelog</button>
</div>
```


### Non-widget usage
- There are some other usages where ARIA roles/attributes can enhance the experience, e.g. when information is available through visual cues that would be missing for users of assistive technologies:

![image](https://user-images.githubusercontent.com/61824392/179567776-a519aabe-f1bd-4551-a809-9d9e5e4e47fc.png)



## Rules for using ARIA
1. Use native HTML elements and attributes whenever possible
1. Do not override native HTML element semantics unless absolutely necessary
   - `<h2 role="link">Top News</h2>` = BAD
1. Interactive ARIA controls must be keyboard accessible
1. Do not use `role="presentation"` or `aria-hidden="true"` on a [focusable element](https://developer.mozilla.org/en-US/docs/Web/Accessibility/Understanding_WCAG/Keyboard)
1. Interactive elements must have an accessible name

Generally:
- **No ARIA** is better than **bad ARIA**.
- Bad ARIA can degrade accessibility when not used correctly. Specifications **must** be followed.
- Using ARIA **does not** inherently change the browser's behaviour or how content is visibly rendered. But it **can affect** the way assistive technology behaves.



## Common ARIA mistakes
- Using inappropriate ARIA widget structures for the content you are working with, e.g. `role="menu"` for website navigation menus ([this is not what the `menu` role is intended for](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Roles/menu_role))
- Using `role="menu"` or `role="tablist"` (or other complex widget roles) without the required attributes, children and associated keyboard event handling
- Using redundant ARIA roles and attributes, e.g. `<nav role="navigation">`
- Forgetting to set initial state attributes on elements, or forgetting to toggle them appropriately
- Using invalid ARIA attributes on elements, e.g. `aria-checked` on a `<button>`



## Sources & further reading
- [Clare O'Keeffe - Introduction to WAI-ARIA](https://www.youtube.com/watch?v=-ZO3QVgs-sk) (Youtube)
- https://web.dev/semantics-aria/
- https://webaim.org/techniques/aria/
- https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA
- https://developer.mozilla.org/en-US/docs/Learn/Accessibility/WAI-ARIA_basics