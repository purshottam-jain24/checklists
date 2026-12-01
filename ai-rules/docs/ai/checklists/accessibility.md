> **Audit checklist — reference only. Read `docs/ai/checklists/README.md` before using it.**
> The rule files in `docs/ai/*.md` and `AGENTS.md` **override** anything in this file.
> - Commands here that touch a database, production, cloud resources or user data **MUST NOT** be run without the user's permission (`SECURITY.md` §1).
> - "Read every file" means every file **relevant to the audit scope** the user approved.
> - Findings are **reported**, not fixed, unless the user asks for fixes.
> - Tool, framework and version names are examples, not facts about this project.

# Universal Accessibility Audit Checklist

**Standard:** WCAG 2.1 Level AA
**Version:** 1.0
**Last Updated:** 2026-04-08

---

## Purpose

This checklist provides a comprehensive, project-agnostic accessibility (a11y) audit framework for web applications targeting WCAG 2.1 AA compliance. It is designed to be used by developers, QA engineers, designers, and automated tools including local LLMs.

## How to Use This Checklist

1. Work through each section during development, code review, or dedicated audit passes.
2. Mark items as complete `[x]` or not applicable `[N/A]`.
3. For items that fail, note the issue and reference the relevant WCAG success criterion.
4. Re-audit after fixes are applied.

### Using with a Local LLM

Feed this checklist (or individual sections) as context to a local LLM along with your component code, page HTML, or rendered markup. See **Appendix D** for a ready-to-use prompt template.

---

## 1. Semantic HTML

### 1.1 Document Structure

- [ ] Page has exactly one `<main>` element
- [ ] Page has a `<header>` landmark (banner role)
- [ ] Page has a `<footer>` landmark (contentinfo role)
- [ ] Page has a `<nav>` landmark for primary navigation
- [ ] Multiple `<nav>` elements each have a unique accessible name via `aria-label` or `aria-labelledby`
- [ ] `<aside>` is used for complementary content
- [ ] `<article>` is used for self-contained content blocks
- [ ] `<section>` elements have accessible names (heading or `aria-label`)
- [ ] No `<div>` or `<span>` used where a semantic element exists
- [ ] Document has a valid `<!DOCTYPE html>` declaration
- [ ] Document `<html>` element has a `lang` attribute with correct language code
- [ ] Page regions do not overlap or nest incorrectly

### 1.2 Heading Hierarchy

- [ ] Page has exactly one `<h1>` that describes the page content
- [ ] Headings follow a logical descending order (h1 > h2 > h3, no skipping levels)
- [ ] Headings are not used solely for visual styling
- [ ] All major content sections begin with an appropriate heading
- [ ] Heading text is descriptive and meaningful
- [ ] No empty heading elements exist in the DOM
- [ ] Hidden headings (if any) are properly hidden from all users, not just visually

### 1.3 Lists

- [ ] Related items are grouped using `<ul>`, `<ol>`, or `<dl>`
- [ ] Navigation links are placed within `<ul>` or `<ol>` inside `<nav>`
- [ ] Definition lists (`<dl>`, `<dt>`, `<dd>`) are used for key-value pairs or glossaries
- [ ] Lists are not used purely for visual indentation
- [ ] Nested lists are properly structured within parent `<li>` elements

### 1.4 Tables

- [ ] Data tables use `<table>`, `<thead>`, `<tbody>`, `<tr>`, `<th>`, `<td>`
- [ ] `<th>` elements have `scope="col"` or `scope="row"` as appropriate
- [ ] Complex tables use `headers` attribute on `<td>` elements referencing `<th>` ids
- [ ] Tables have a `<caption>` or are labeled with `aria-label` / `aria-labelledby`
- [ ] Layout tables are not used (use CSS instead)
- [ ] Table data is not represented using `<div>` grids without proper ARIA roles
- [ ] Empty table cells contain a non-breaking space or are otherwise handled
- [ ] Sortable table columns indicate sort direction via `aria-sort`

### 1.5 Links and Buttons

- [ ] `<a>` is used for navigation (changing URL or location on page)
- [ ] `<button>` is used for actions (toggling, submitting, opening dialogs)
- [ ] No `<div>` or `<span>` elements have click handlers without proper roles
- [ ] Links have descriptive text (no "click here" or "read more" without context)
- [ ] Links that open in a new window/tab indicate this behavior (e.g., "(opens in new tab)")
- [ ] Links to non-HTML resources indicate the file type and size
- [ ] Button text clearly describes the action
- [ ] Icon-only buttons have accessible names via `aria-label` or visually hidden text
- [ ] Links and buttons are not nested inside each other
- [ ] Redundant links to the same destination are combined or distinguished
- [ ] `role="button"` elements support both Enter and Space key activation

### 1.6 Forms Markup

- [ ] Forms use `<form>` elements with appropriate `action` and `method`
- [ ] Form controls use native HTML elements (`<input>`, `<select>`, `<textarea>`)
- [ ] Related form controls are grouped with `<fieldset>` and `<legend>`
- [ ] Radio buttons and checkboxes within a group share a `<fieldset>` with `<legend>`

---

## 2. Keyboard Navigation

### 2.1 Tab Order and Focus

- [ ] All interactive elements are reachable via Tab key
- [ ] Tab order follows a logical reading order (matches visual layout)
- [ ] No interactive elements have `tabindex` greater than 0
- [ ] `tabindex="0"` is used to make custom interactive elements focusable
- [ ] `tabindex="-1"` is used for elements that should be programmatically focusable only
- [ ] Focus does not move to elements hidden with `display: none` or `visibility: hidden`
- [ ] After dynamic content insertion, focus moves to the new content or an appropriate location
- [ ] Focus returns to the trigger element when a dialog or popover is closed
- [ ] Focus is not trapped in any component unintentionally
- [ ] Scrollable regions are keyboard accessible (focusable with `tabindex="0"` and `role` if needed)

### 2.2 Focus Indicators

- [ ] All focusable elements have a visible focus indicator
- [ ] Focus indicator has at least 3:1 contrast ratio against adjacent colors
- [ ] Focus indicator is not removed via `outline: none` without a replacement
- [ ] Custom focus styles are at least as visible as the browser default
- [ ] Focus indicators are visible in both light and dark modes
- [ ] Focus indicators are visible on all background colors the element may appear on
- [ ] Focus indicator encloses the element or has sufficient area (minimum 2px solid outline or equivalent)

### 2.3 Skip Links and Shortcuts

- [ ] A "skip to main content" link is the first focusable element on the page
- [ ] Skip link is visible on focus (can be visually hidden until focused)
- [ ] Skip link target (`#main-content` or similar) correctly moves focus
- [ ] Additional skip links exist for repeated navigation blocks if needed
- [ ] Custom keyboard shortcuts do not conflict with browser or assistive technology shortcuts
- [ ] Custom keyboard shortcuts can be remapped or disabled
- [ ] Single character key shortcuts have a mechanism to turn off or remap (WCAG 2.1.4)

### 2.4 Keyboard Interaction Patterns

- [ ] Escape key closes modals, dropdowns, tooltips, and popovers
- [ ] Arrow keys navigate within composite widgets (menus, tabs, tree views, grids)
- [ ] Home and End keys move to first/last item in composite widgets
- [ ] Enter and/or Space activate buttons and selected items
- [ ] Space key scrolls the page when no interactive element is focused
- [ ] Tab key moves focus out of composite widgets (not trapped within)
- [ ] Menus and dropdowns support type-ahead search
- [ ] Roving `tabindex` is implemented for single-tab-stop widgets (tab panels, toolbars, radio groups)
- [ ] Page Up / Page Down work within scrollable regions and long lists
- [ ] Ctrl+Home / Ctrl+End navigate to beginning/end of content in text areas

### 2.5 Focus Management

- [ ] Focus is managed during single-page application route changes
- [ ] Focus is moved to the top of new page content or a heading after navigation
- [ ] Deleted items shift focus to a logical next element
- [ ] Inline editing moves focus into the edit control and restores it on save/cancel
- [ ] Confirmation dialogs return focus to the triggering element after dismissal

---

## 3. Screen Readers

### 3.1 Text Alternatives

- [ ] All meaningful images have descriptive `alt` text
- [ ] Alt text conveys the purpose of the image, not just a description
- [ ] Decorative images have `alt=""` or are applied via CSS backgrounds
- [ ] Complex images (charts, diagrams) have long descriptions via `aria-describedby` or a linked description
- [ ] SVG elements have `<title>` and/or `aria-label` for accessibility
- [ ] Icon fonts are hidden from screen readers with `aria-hidden="true"` and have text alternatives
- [ ] Emojis used as content have accessible names
- [ ] CSS-generated content (`::before`, `::after`) that conveys meaning has text alternatives

### 3.2 ARIA Labels and Descriptions

- [ ] ARIA labels are used only when native HTML labeling is insufficient
- [ ] `aria-label` values are concise and descriptive
- [ ] `aria-labelledby` references visible text elements by their `id`
- [ ] `aria-describedby` provides supplementary descriptions (e.g., password requirements)
- [ ] ARIA labels are not redundant with visible text (no "button Search Search")
- [ ] `aria-label` and `aria-labelledby` are not both applied to the same element
- [ ] All `id` values referenced by ARIA attributes actually exist in the DOM

### 3.3 Live Regions

- [ ] `aria-live="polite"` is used for non-urgent updates (e.g., search results count)
- [ ] `aria-live="assertive"` is used only for critical updates (e.g., errors, session timeout)
- [ ] Live regions exist in the DOM before content is injected
- [ ] Live region content changes are concise and informative
- [ ] `role="status"` is used for status messages (implicit `aria-live="polite"`)
- [ ] `role="alert"` is used for important time-sensitive messages (implicit `aria-live="assertive"`)
- [ ] `aria-atomic="true"` is set when the entire region should be re-announced
- [ ] Live regions do not fire too frequently (debounce rapid updates)

### 3.4 Roles and States

- [ ] Custom interactive elements have appropriate ARIA roles
- [ ] `aria-expanded` is used on disclosure triggers (accordions, menus, dropdowns)
- [ ] `aria-selected` is used on selectable items (tabs, listbox options)
- [ ] `aria-checked` is used on custom checkboxes and toggle switches
- [ ] `aria-pressed` is used on toggle buttons
- [ ] `aria-current` is used to indicate the current item in navigation
- [ ] `aria-disabled` is used (along with actual disabled behavior) for disabled controls
- [ ] `aria-busy="true"` is set during loading states and removed when complete
- [ ] `aria-hidden="true"` is not set on focusable or interactive elements
- [ ] `aria-hidden="true"` is used on purely decorative or redundant content
- [ ] `role="presentation"` or `role="none"` removes semantic meaning where intended
- [ ] States update dynamically as user interacts with the component

### 3.5 Reading Order and Hidden Content

- [ ] DOM order matches visual reading order
- [ ] CSS reordering (`order`, `flex-direction: row-reverse`) does not break reading order
- [ ] Content hidden visually but needed for screen readers uses a `.sr-only` / `.visually-hidden` class
- [ ] Content hidden from everyone uses `display: none`, `visibility: hidden`, or `hidden` attribute
- [ ] Off-screen content that should not be read is hidden from assistive technology
- [ ] `aria-hidden="true"` is synchronized with visual visibility (not set on visible content)
- [ ] Tabbed content panels that are not visible are hidden from screen readers

### 3.6 Announcements and Context

- [ ] Page `<title>` is unique and descriptive for each route/page
- [ ] SPA route changes announce the new page title or heading
- [ ] Sorted or filtered results announce the updated count
- [ ] Form submission success or failure is announced
- [ ] Progress indicators announce progress to screen readers
- [ ] "X items selected" or similar counts are announced in selection interfaces
- [ ] Error counts and summaries are announced (e.g., "3 errors in form")

---

## 4. Forms & Inputs

### 4.1 Labels

- [ ] Every form control has a visible `<label>` associated via `for`/`id`
- [ ] Labels are positioned consistently (above or beside the input)
- [ ] Labels are descriptive and indicate what input is expected
- [ ] Placeholder text is not used as a substitute for labels
- [ ] Placeholder text (if used) provides a hint or example, not the label
- [ ] Labels remain visible when the input has a value (no disappearing labels)
- [ ] `<label>` click/tap activates the associated form control
- [ ] Group labels (`<legend>`) describe the group purpose (e.g., "Shipping Address")

### 4.2 Error Handling

- [ ] Errors are displayed adjacent to the relevant form control
- [ ] Error messages are associated with the input via `aria-describedby`
- [ ] Error messages describe how to fix the error (not just "invalid")
- [ ] `aria-invalid="true"` is set on inputs with errors
- [ ] An error summary is provided at the top of the form after submission
- [ ] Error summary links to each input with an error
- [ ] Focus moves to the error summary or first error after submission
- [ ] Inline validation errors appear at an appropriate time (on blur or submit, not on every keystroke)
- [ ] Error messages are announced to screen readers (via live region or focus management)
- [ ] Error messages persist until the error is corrected (not dismissed on a timer)
- [ ] Error icons are supplemented with text (not color/icon alone)

### 4.3 Required Fields

- [ ] Required fields are indicated visually (e.g., asterisk with legend explaining it)
- [ ] Required fields have the `required` or `aria-required="true"` attribute
- [ ] The convention for marking required fields is explained at the top of the form
- [ ] Optional fields are explicitly marked if the majority of fields are required

### 4.4 Input Types and Autocomplete

- [ ] Appropriate `type` attribute is used (`email`, `tel`, `url`, `number`, `date`, `search`, etc.)
- [ ] `autocomplete` attribute is set for common fields (name, email, address, etc.)
- [ ] `autocomplete` values match the HTML specification (e.g., `autocomplete="given-name"`)
- [ ] `inputmode` is set for mobile keyboard optimization where `type` alone is insufficient
- [ ] Number inputs use `inputmode="numeric"` or `type="number"` as appropriate
- [ ] Date inputs provide an accessible date picker or accept text input with clear format indication
- [ ] Password fields allow show/hide toggle with an accessible button

### 4.5 Fieldsets, Legends, and Grouping

- [ ] Related radio buttons are in a `<fieldset>` with `<legend>`
- [ ] Related checkboxes are in a `<fieldset>` with `<legend>`
- [ ] Address fields are grouped in a `<fieldset>` with `<legend>`
- [ ] Multi-part inputs (e.g., phone number split across fields) are grouped and labeled
- [ ] Nested fieldsets are avoided (or used sparingly with clear labeling)

### 4.6 Validation and Submission

- [ ] Client-side validation messages are accessible
- [ ] Successful form submission provides clear feedback
- [ ] Form does not submit on Enter key unless expected behavior (single field search, etc.)
- [ ] Multi-step forms indicate current step and total steps
- [ ] Multi-step forms allow going back without losing data
- [ ] Submit buttons have clear, descriptive text (not just "Submit")
- [ ] Disabled submit buttons explain why they are disabled (via tooltip or adjacent text)
- [ ] Character count limits are communicated and updated accessibly
- [ ] File upload inputs indicate accepted file types and size limits

---

## 5. Color & Contrast

### 5.1 Text Contrast

- [ ] Normal text (under 18pt / 24px) has at least 4.5:1 contrast ratio
- [ ] Large text (18pt / 24px and above, or 14pt / 18.66px bold) has at least 3:1 contrast ratio
- [ ] Link text is distinguishable from surrounding text (3:1 contrast between link and body text, or underlined)
- [ ] Text over images or gradients maintains contrast ratio in all positions
- [ ] Text over video maintains contrast (use semi-transparent overlay)
- [ ] Placeholder text meets 4.5:1 contrast ratio (if it conveys information)
- [ ] Disabled text is exempt from contrast requirements but should still be legible
- [ ] Selected/highlighted text is readable against the selection background

### 5.2 Non-Text Contrast

- [ ] UI components (buttons, inputs, toggles) have at least 3:1 contrast against background
- [ ] Input borders or boundaries are visible with at least 3:1 contrast
- [ ] Focus indicators have at least 3:1 contrast against adjacent colors
- [ ] Icons that convey meaning have at least 3:1 contrast
- [ ] Chart and graph elements have at least 3:1 contrast
- [ ] Custom checkboxes and radio buttons have at least 3:1 contrast in all states
- [ ] State changes (hover, active, selected) maintain minimum contrast

### 5.3 Color Independence

- [ ] Information is not conveyed by color alone (e.g., red for error)
- [ ] Form errors use text, icons, or borders in addition to color
- [ ] Required fields are not indicated by color alone
- [ ] Links are distinguishable from body text without relying on color alone
- [ ] Charts and graphs use patterns, labels, or shapes in addition to color
- [ ] Status indicators (online/offline, success/error) use text or icons alongside color
- [ ] Data visualization is understandable in grayscale
- [ ] Color-coded navigation or categories have text labels

### 5.4 Dark Mode and Themes

- [ ] Dark mode maintains all contrast requirements
- [ ] Switching between light and dark mode preserves readability
- [ ] Custom themes or high contrast modes are available
- [ ] `prefers-color-scheme` media query is respected
- [ ] Forced colors mode (Windows High Contrast) is supported
- [ ] Images and icons remain visible in all color modes
- [ ] Shadow and elevation cues are supplemented with borders in high contrast mode

---

## 6. Typography & Readability

### 6.1 Font Size

- [ ] Base font size is at least 16px (1rem)
- [ ] Body text is at least 16px
- [ ] Small text (captions, footnotes) is at least 12px and meets contrast requirements
- [ ] Font size is defined in relative units (`rem`, `em`, `%`) not fixed `px`
- [ ] User can override font size via browser settings without breaking layout

### 6.2 Line Height and Spacing

- [ ] Line height (leading) is at least 1.5 times the font size for body text
- [ ] Paragraph spacing is at least 2 times the font size
- [ ] Letter spacing (tracking) is not tightened below the font default
- [ ] Word spacing is at least 0.16 times the font size when overridden by user
- [ ] Text is not justified (use `text-align: left` or `start`)
- [ ] Content adapts when users override text spacing (WCAG 1.4.12)

### 6.3 Zoom and Reflow

- [ ] Page is usable when zoomed to 200%
- [ ] Page is usable when zoomed to 400% at 1280px viewport
- [ ] No horizontal scrolling at 320px viewport width (reflow)
- [ ] No content is clipped or hidden at 200% zoom
- [ ] No overlapping text or elements at 200% zoom
- [ ] Data tables can scroll horizontally if needed but other content reflows
- [ ] Pinch-to-zoom is not disabled (`user-scalable=no` is not used, `maximum-scale` is not less than 5)
- [ ] Text containers expand with text size increases
- [ ] Fixed-width containers do not cause text truncation at larger sizes

### 6.4 Readability

- [ ] Line length (measure) does not exceed 80 characters for body text
- [ ] Text alignment follows the reading direction of the language
- [ ] Sufficient contrast between text and background in all contexts
- [ ] Font choices are legible (avoid overly decorative fonts for body text)
- [ ] All-caps text is used sparingly and not for long passages
- [ ] Underlines are reserved for links (do not underline non-link text)
- [ ] Abbreviations and acronyms are expanded on first use or via `<abbr>` with `title`
- [ ] Language changes within the page are marked with `lang` attribute

---

## 7. Images & Media

### 7.1 Images

- [ ] All `<img>` elements have an `alt` attribute
- [ ] Informative images have descriptive alt text
- [ ] Decorative images have `alt=""`
- [ ] Alt text does not begin with "image of" or "picture of" (screen readers already announce it as an image)
- [ ] Alt text is concise (generally under 150 characters)
- [ ] Complex images (charts, infographics) have extended descriptions
- [ ] Extended descriptions are available adjacent to the image or via a link
- [ ] Images of text are avoided (use real text instead)
- [ ] If images of text are necessary, the alt text contains the same text
- [ ] Background images that convey meaning have text alternatives
- [ ] Responsive images maintain alt text across all `<source>` and `srcset` variations
- [ ] Image maps have alt text for the `<img>` and each `<area>`

### 7.2 SVG and Icons

- [ ] Inline SVGs have `role="img"` and `aria-label` or `<title>`
- [ ] Decorative SVGs have `aria-hidden="true"`
- [ ] Icon fonts are supplemented with text alternatives
- [ ] Icon buttons have accessible names (`aria-label` or visually hidden text)
- [ ] Icon meaning is not ambiguous (use widely recognized icons or add text)
- [ ] Favicon or logo SVGs are accessible when used inline

### 7.3 Video

- [ ] Videos have captions (closed captions or subtitles)
- [ ] Captions are synchronized with the audio
- [ ] Captions include relevant non-speech audio (sound effects, music cues)
- [ ] Captions are accurate and complete
- [ ] Auto-generated captions have been reviewed and corrected
- [ ] Video player controls are keyboard accessible
- [ ] Video player controls have accessible names
- [ ] Video does not auto-play with audio
- [ ] Pre-recorded video has an audio description track (or text alternative)

### 7.4 Audio

- [ ] Audio content has a text transcript
- [ ] Transcripts are linked adjacent to the audio player
- [ ] Audio player controls are keyboard accessible
- [ ] Audio does not auto-play
- [ ] Audio that plays for more than 3 seconds can be paused or stopped
- [ ] Volume can be controlled independently of system volume
- [ ] Background audio in speech content is at least 20dB lower than foreground

### 7.5 Embedded Content

- [ ] `<iframe>` elements have descriptive `title` attributes
- [ ] Embedded content (maps, widgets) has accessible alternatives
- [ ] Third-party embedded content is tested for accessibility
- [ ] Canvas elements have fallback content or ARIA labeling

---

## 8. Motion & Animation

### 8.1 Reduced Motion

- [ ] `prefers-reduced-motion: reduce` media query is implemented
- [ ] Animations are disabled or minimized when reduced motion is preferred
- [ ] Essential animations (e.g., progress indicators) use subtle alternatives in reduced motion mode
- [ ] Parallax scrolling is disabled in reduced motion mode
- [ ] Page transitions are simplified or removed in reduced motion mode
- [ ] CSS transitions and animations respect the preference
- [ ] JavaScript-driven animations respect the preference

### 8.2 Auto-Playing Content

- [ ] No content auto-plays for more than 5 seconds without user control
- [ ] Auto-playing video is muted by default
- [ ] Carousels and slideshows have pause/stop controls
- [ ] Auto-scrolling or auto-updating content can be paused
- [ ] Pause/stop controls are keyboard accessible
- [ ] Paused state persists (content does not resume unexpectedly)

### 8.3 Flashing and Seizures

- [ ] No content flashes more than 3 times per second
- [ ] Flashing content does not exceed the general flash threshold
- [ ] Large areas of the screen do not flash simultaneously
- [ ] Video content has been checked for photosensitive seizure triggers
- [ ] Warning is provided before content that may cause seizures

### 8.4 Motion Triggered Actions

- [ ] Functionality triggered by device motion (shake, tilt) has alternative input methods
- [ ] Motion-triggered actions can be disabled
- [ ] Scroll-linked animations do not cause disorientation
- [ ] Hover-triggered animations have keyboard equivalents

---

## 9. Touch & Mobile

### 9.1 Touch Targets

- [ ] Touch targets are at least 44x44 CSS pixels
- [ ] Inline links in body text have sufficient touch area (increased line height or padding)
- [ ] Spacing between adjacent touch targets is at least 8px
- [ ] Small touch targets have increased surrounding inactive space
- [ ] Touch target sizes account for high-DPI screens
- [ ] Close buttons and dismiss controls meet minimum size

### 9.2 Gestures

- [ ] Complex gestures (multi-finger, path-based) have single-pointer alternatives
- [ ] Swipe actions have button alternatives
- [ ] Pinch-to-zoom has button controls as alternatives
- [ ] Drag-and-drop has keyboard and single-click alternatives
- [ ] Long press actions have alternatives
- [ ] Custom gestures are documented and have alternatives

### 9.3 Orientation and Viewport

- [ ] Content works in both portrait and landscape orientations
- [ ] Content is not locked to a single orientation (unless essential)
- [ ] Viewport meta tag does not disable zoom (`user-scalable=no`)
- [ ] `maximum-scale` is at least 5.0 or not set
- [ ] Content adapts to different screen sizes without loss of information
- [ ] Fixed-position elements do not obscure content on small screens
- [ ] On-screen keyboards do not obscure the active input field

### 9.4 Pointer and Input

- [ ] Down-event activation is not used for critical actions (use up-event or click)
- [ ] Accidental activation can be undone (e.g., move pointer off target before releasing)
- [ ] `pointer-events: none` is not used on interactive elements
- [ ] Hover-dependent content has touch alternatives
- [ ] Right-click / context menu functionality has alternatives on touch devices

---

## 10. ARIA Patterns

### 10.1 Dialog / Modal

- [ ] Dialog has `role="dialog"` or `role="alertdialog"`
- [ ] Dialog has an accessible name via `aria-label` or `aria-labelledby`
- [ ] Focus moves to the dialog (or first focusable element) when opened
- [ ] Focus is trapped within the dialog while open
- [ ] Escape key closes the dialog
- [ ] Focus returns to the trigger element when dialog closes
- [ ] Background content has `aria-hidden="true"` or `inert` when dialog is open
- [ ] Non-modal dialogs do not trap focus
- [ ] Dialog close button has an accessible name

### 10.2 Tabs

- [ ] Tab list has `role="tablist"`
- [ ] Each tab has `role="tab"`
- [ ] Each panel has `role="tabpanel"`
- [ ] Tabs are associated with panels via `aria-controls` and `aria-labelledby`
- [ ] Active tab has `aria-selected="true"`
- [ ] Inactive tabs have `aria-selected="false"`
- [ ] Arrow keys navigate between tabs
- [ ] Home/End keys move to first/last tab
- [ ] Only the active tab is in the tab order (`tabindex="0"`); others have `tabindex="-1"`
- [ ] Tab activation is either automatic (on arrow key) or manual (on Enter/Space)

### 10.3 Accordion

- [ ] Accordion headers are `<button>` elements (or have `role="button"`)
- [ ] Headers have `aria-expanded="true"` or `"false"`
- [ ] Headers have `aria-controls` pointing to the associated panel
- [ ] Panels have `role="region"` and `aria-labelledby` referencing the header
- [ ] Only one panel is expanded at a time (if single-expand behavior)
- [ ] Arrow keys optionally navigate between accordion headers
- [ ] Enter and Space toggle the accordion section

### 10.4 Combobox / Autocomplete

- [ ] Input has `role="combobox"`
- [ ] Input has `aria-expanded` reflecting listbox visibility
- [ ] Input has `aria-controls` or `aria-owns` pointing to the listbox
- [ ] Listbox has `role="listbox"`
- [ ] Options have `role="option"`
- [ ] `aria-activedescendant` tracks the currently highlighted option
- [ ] Arrow keys navigate the option list
- [ ] Enter selects the highlighted option
- [ ] Escape closes the listbox and restores the input value
- [ ] Typing filters or searches the options
- [ ] Selected option is announced to screen readers
- [ ] Number of available results is announced (e.g., via live region)

### 10.5 Menu and Menubar

- [ ] Menu container has `role="menu"` or `role="menubar"`
- [ ] Menu items have `role="menuitem"`, `role="menuitemcheckbox"`, or `role="menuitemradio"`
- [ ] Arrow keys navigate menu items
- [ ] Enter or Space activates menu items
- [ ] Escape closes the menu and returns focus to the trigger
- [ ] Submenus open with Arrow Right and close with Arrow Left (or vice versa for RTL)
- [ ] Menu trigger has `aria-haspopup="true"` and `aria-expanded`
- [ ] First or previously focused item receives focus when menu opens
- [ ] Type-ahead selects matching menu items

### 10.6 Tooltip

- [ ] Tooltip trigger has `aria-describedby` pointing to the tooltip
- [ ] Tooltip content has `role="tooltip"`
- [ ] Tooltip appears on focus as well as hover
- [ ] Tooltip can be dismissed with Escape without moving focus
- [ ] Tooltip content is hoverable (does not disappear when pointer moves to tooltip)
- [ ] Tooltip persists until the user moves focus or pointer away or presses Escape
- [ ] Tooltip does not contain interactive elements (use a popover for that)

### 10.7 Alert and Notification

- [ ] Alerts use `role="alert"` or `aria-live="assertive"`
- [ ] Non-urgent notifications use `role="status"` or `aria-live="polite"`
- [ ] Alerts are concise and actionable
- [ ] Persistent alerts can be dismissed
- [ ] Dismiss button has an accessible name
- [ ] Toast notifications remain visible long enough to be read (minimum 5 seconds)
- [ ] Toast notifications do not disappear while being hovered or focused
- [ ] Critical alerts do not auto-dismiss

### 10.8 Progress Bar and Loading

- [ ] Progress bar has `role="progressbar"`
- [ ] Determinate progress has `aria-valuenow`, `aria-valuemin`, and `aria-valuemax`
- [ ] Indeterminate progress has `aria-busy="true"` on the loading region
- [ ] Progress bar has an accessible name via `aria-label` or `aria-labelledby`
- [ ] Loading state is announced to screen readers
- [ ] Skeleton screens are hidden from screen readers with `aria-hidden="true"` and replaced by a loading announcement
- [ ] Completion is announced when loading finishes

### 10.9 Slider

- [ ] Slider has `role="slider"`
- [ ] Slider has `aria-valuenow`, `aria-valuemin`, `aria-valuemax`
- [ ] Slider has `aria-label` or `aria-labelledby`
- [ ] `aria-valuetext` provides a human-readable value when needed (e.g., "50%", "Medium")
- [ ] Arrow keys adjust the slider value
- [ ] Page Up / Page Down make larger adjustments
- [ ] Home and End set minimum and maximum values

### 10.10 Tree View

- [ ] Tree container has `role="tree"`
- [ ] Tree items have `role="treeitem"`
- [ ] Groups have `role="group"`
- [ ] Parent items have `aria-expanded` indicating open/close state
- [ ] Arrow keys navigate between items and expand/collapse groups
- [ ] `aria-level`, `aria-setsize`, and `aria-posinset` provide position context
- [ ] Selection is indicated with `aria-selected`

---

## 11. Dynamic Content

### 11.1 Loading States

- [ ] Loading indicators are visible and announced to screen readers
- [ ] `aria-busy="true"` is set on regions being updated
- [ ] `aria-busy` is removed when content is loaded
- [ ] Skeleton screens are not exposed to screen readers as content
- [ ] Long-running operations provide progress feedback
- [ ] Loading failure is communicated clearly with retry options

### 11.2 Route Changes (SPA)

- [ ] New page content is announced after route changes
- [ ] Page `<title>` updates on route change
- [ ] Focus moves to the main content heading or top of new content
- [ ] Browser back/forward navigation works correctly
- [ ] Scroll position is managed appropriately (top of page for new routes, maintained for back)
- [ ] Loading states during route transitions are announced

### 11.3 Toast Notifications and Snackbars

- [ ] Toasts use `role="status"` or appropriate live region
- [ ] Critical toasts use `role="alert"`
- [ ] Toasts are visible for at least 5 seconds
- [ ] Toasts with actions are visible for at least 10 seconds
- [ ] Toasts can be paused by hovering or focusing
- [ ] Toast actions are keyboard accessible
- [ ] Dismissed toasts do not steal focus
- [ ] Multiple toasts are stacked and managed in order

### 11.4 Infinite Scroll and Pagination

- [ ] Infinite scroll has a keyboard-accessible "Load more" button alternative
- [ ] New items loaded via infinite scroll are announced
- [ ] Users can reach the page footer despite infinite scroll
- [ ] Pagination controls are keyboard accessible
- [ ] Current page is indicated with `aria-current="page"`
- [ ] Page change announces the new content or updates a live region
- [ ] Total number of results or pages is communicated

### 11.5 Drag and Drop

- [ ] Drag and drop has keyboard alternatives (buttons to move up/down/reorder)
- [ ] Dragged item state is announced
- [ ] Drop targets are identified for screen readers
- [ ] Successful and failed drops are announced
- [ ] Instructions for keyboard reordering are provided

### 11.6 Real-Time Updates

- [ ] Chat messages are announced via live region
- [ ] Typing indicators are accessible but not overly verbose
- [ ] Real-time data updates (dashboards, feeds) can be paused
- [ ] Connection status changes are announced
- [ ] Auto-refresh intervals are communicated and can be adjusted

---

## 12. Testing & Tools

### 12.1 Automated Testing

- [ ] axe-core or similar automated tool reports zero violations
- [ ] Lighthouse accessibility score is 90 or above
- [ ] HTML validator reports no errors affecting accessibility
- [ ] Automated tests run in CI/CD pipeline
- [ ] Custom component library has a11y unit tests
- [ ] ARIA attributes are validated in component tests
- [ ] Color contrast checker has been run on all color combinations
- [ ] Automated tests cover multiple viewport sizes

### 12.2 Manual Testing

- [ ] Complete keyboard-only navigation test (no mouse/trackpad)
- [ ] All functionality is usable without a pointer device
- [ ] Text is readable when zoomed to 200%
- [ ] Content reflows at 320px without horizontal scroll
- [ ] All interactive states (hover, focus, active, disabled) are visually distinct
- [ ] Error and success states are tested for accessibility
- [ ] Content is tested with browser text resizing
- [ ] Page is tested with browser high contrast mode

### 12.3 Screen Reader Testing

- [ ] Tested with NVDA on Windows (Firefox or Chrome)
- [ ] Tested with VoiceOver on macOS (Safari)
- [ ] Tested with VoiceOver on iOS (Safari)
- [ ] Tested with TalkBack on Android (Chrome)
- [ ] Tested with JAWS on Windows (Chrome) (if budget allows)
- [ ] All page content is read in a logical order
- [ ] All interactive elements are operable via screen reader commands
- [ ] Form labels and errors are announced correctly
- [ ] Dynamic content updates are announced
- [ ] Table data is navigable by cell

### 12.4 Assistive Technology Compatibility

- [ ] Voice control software (Dragon, Voice Control) can activate all controls
- [ ] Switch access users can navigate all content
- [ ] Screen magnification users can access all content
- [ ] Browser extensions (e.g., text-to-speech) work with the content
- [ ] Content works with custom style sheets applied by users

### 12.5 Documentation and Process

- [ ] Accessibility is included in the Definition of Done
- [ ] Design specs include accessibility annotations
- [ ] Component documentation includes accessibility guidance
- [ ] Known accessibility issues are tracked in the issue tracker
- [ ] Accessibility testing is part of the QA checklist
- [ ] Team has received accessibility training
- [ ] User testing includes participants with disabilities

---

## Appendix A: WCAG 2.1 AA Quick Reference

A mapping of the checklist sections to WCAG 2.1 Level A and AA success criteria.

### Perceivable

| Criterion | Level | Description | Checklist Section |
|-----------|-------|-------------|-------------------|
| 1.1.1 Non-text Content | A | Text alternatives for non-text content | 3.1, 7.1, 7.2 |
| 1.2.1 Audio-only and Video-only | A | Alternatives for time-based media | 7.3, 7.4 |
| 1.2.2 Captions (Prerecorded) | A | Captions for prerecorded audio in video | 7.3 |
| 1.2.3 Audio Description or Media Alternative | A | Audio description for prerecorded video | 7.3 |
| 1.2.4 Captions (Live) | AA | Captions for live audio in video | 7.3 |
| 1.2.5 Audio Description (Prerecorded) | AA | Audio description for prerecorded video | 7.3 |
| 1.3.1 Info and Relationships | A | Structure and relationships are programmatically determinable | 1, 4.1, 4.5 |
| 1.3.2 Meaningful Sequence | A | Correct reading sequence is programmatically determinable | 3.5 |
| 1.3.3 Sensory Characteristics | A | Instructions do not rely solely on sensory characteristics | 5.3 |
| 1.3.4 Orientation | AA | Content is not restricted to a single orientation | 9.3 |
| 1.3.5 Identify Input Purpose | AA | Input purpose can be programmatically determined | 4.4 |
| 1.4.1 Use of Color | A | Color is not the only visual means of conveying information | 5.3 |
| 1.4.2 Audio Control | A | Audio that plays automatically can be controlled | 7.4, 8.2 |
| 1.4.3 Contrast (Minimum) | AA | 4.5:1 contrast for normal text, 3:1 for large text | 5.1 |
| 1.4.4 Resize Text | AA | Text can be resized up to 200% without loss | 6.3 |
| 1.4.5 Images of Text | AA | Real text is used instead of images of text | 7.1 |
| 1.4.10 Reflow | AA | Content reflows at 320px width without horizontal scroll | 6.3 |
| 1.4.11 Non-text Contrast | AA | 3:1 contrast for UI components and graphics | 5.2 |
| 1.4.12 Text Spacing | AA | No loss of content when text spacing is overridden | 6.2 |
| 1.4.13 Content on Hover or Focus | AA | Hoverable, dismissible, persistent | 10.6 |

### Operable

| Criterion | Level | Description | Checklist Section |
|-----------|-------|-------------|-------------------|
| 2.1.1 Keyboard | A | All functionality is keyboard accessible | 2.1, 2.4 |
| 2.1.2 No Keyboard Trap | A | Focus can be moved away from any component | 2.1 |
| 2.1.4 Character Key Shortcuts | A | Single character shortcuts can be turned off or remapped | 2.3 |
| 2.2.1 Timing Adjustable | A | Time limits can be extended | 11.6 |
| 2.2.2 Pause, Stop, Hide | A | Moving content can be paused or stopped | 8.2 |
| 2.3.1 Three Flashes or Below Threshold | A | No content flashes more than 3 times per second | 8.3 |
| 2.4.1 Bypass Blocks | A | Skip navigation mechanism is provided | 2.3 |
| 2.4.2 Page Titled | A | Pages have descriptive titles | 3.6 |
| 2.4.3 Focus Order | A | Focus order is logical and intuitive | 2.1 |
| 2.4.4 Link Purpose (In Context) | A | Link purpose can be determined from the link text or context | 1.5 |
| 2.4.5 Multiple Ways | AA | More than one way to locate a page | 2.3 |
| 2.4.6 Headings and Labels | AA | Headings and labels are descriptive | 1.2, 4.1 |
| 2.4.7 Focus Visible | AA | Focus indicator is visible | 2.2 |
| 2.5.1 Pointer Gestures | A | Complex gestures have single-pointer alternatives | 9.2 |
| 2.5.2 Pointer Cancellation | A | Down-event does not trigger action | 9.4 |
| 2.5.3 Label in Name | A | Accessible name contains the visible label text | 3.2 |
| 2.5.4 Motion Actuation | A | Motion-triggered actions have alternatives and can be disabled | 8.4 |

### Understandable

| Criterion | Level | Description | Checklist Section |
|-----------|-------|-------------|-------------------|
| 3.1.1 Language of Page | A | Default language is programmatically determined | 1.1 |
| 3.1.2 Language of Parts | AA | Language of passages is programmatically determined | 6.4 |
| 3.2.1 On Focus | A | No unexpected context change on focus | 2.5 |
| 3.2.2 On Input | A | No unexpected context change on input | 4.6 |
| 3.2.3 Consistent Navigation | AA | Navigation is consistent across pages | 1.1 |
| 3.2.4 Consistent Identification | AA | Components with same function are identified consistently | 1.5 |
| 3.3.1 Error Identification | A | Errors are identified and described in text | 4.2 |
| 3.3.2 Labels or Instructions | A | Labels or instructions are provided for input | 4.1 |
| 3.3.3 Error Suggestion | AA | Error correction suggestions are provided | 4.2 |
| 3.3.4 Error Prevention (Legal, Financial, Data) | AA | Submissions are reversible, checked, or confirmed | 4.6 |

### Robust

| Criterion | Level | Description | Checklist Section |
|-----------|-------|-------------|-------------------|
| 4.1.1 Parsing | A | No significant HTML parsing errors | 12.1 |
| 4.1.2 Name, Role, Value | A | All UI components have accessible names, roles, and values | 3.4, 10 |
| 4.1.3 Status Messages | AA | Status messages are programmatically determined | 3.3, 11.3 |

---

## Appendix B: ARIA Roles and Properties Reference

### Landmark Roles

| Role | HTML Equivalent | Usage |
|------|----------------|-------|
| `banner` | `<header>` (top-level) | Site-wide header |
| `navigation` | `<nav>` | Navigation blocks |
| `main` | `<main>` | Primary page content |
| `complementary` | `<aside>` | Supporting content |
| `contentinfo` | `<footer>` (top-level) | Site-wide footer |
| `search` | `<search>` | Search functionality |
| `form` | `<form>` (with accessible name) | Named form |
| `region` | `<section>` (with accessible name) | Named region |

### Widget Roles

| Role | Usage | Required Properties |
|------|-------|-------------------|
| `alert` | Time-sensitive notification | Implicit `aria-live="assertive"` |
| `alertdialog` | Alert requiring user response | `aria-label` or `aria-labelledby` |
| `button` | Clickable action trigger | Accessible name |
| `checkbox` | Toggleable option | `aria-checked` |
| `combobox` | Text input with popup list | `aria-expanded`, `aria-controls` |
| `dialog` | Overlay requiring interaction | `aria-label` or `aria-labelledby` |
| `grid` | Interactive tabular data | Row/column headers |
| `gridcell` | Cell within a grid | Parent grid context |
| `link` | Navigation reference | Accessible name, `href` |
| `listbox` | List of selectable options | `aria-label` or `aria-labelledby` |
| `menu` | List of actions/choices | `aria-label` or `aria-labelledby` |
| `menubar` | Horizontal menu of commands | `aria-label` or `aria-labelledby` |
| `menuitem` | Item within a menu | Accessible name |
| `menuitemcheckbox` | Toggleable menu item | `aria-checked` |
| `menuitemradio` | Selectable menu item in group | `aria-checked` |
| `option` | Item within a listbox | Accessible name |
| `progressbar` | Progress indicator | `aria-valuenow`, `aria-valuemin`, `aria-valuemax` |
| `radio` | One-of-many selection | `aria-checked`, group context |
| `radiogroup` | Group of radio buttons | `aria-label` or `aria-labelledby` |
| `scrollbar` | Scrollbar control | `aria-controls`, `aria-valuenow` |
| `searchbox` | Text input for search | Accessible name |
| `slider` | Value selection within range | `aria-valuenow`, `aria-valuemin`, `aria-valuemax` |
| `spinbutton` | Numeric input with increment | `aria-valuenow`, `aria-valuemin`, `aria-valuemax` |
| `status` | Non-urgent status message | Implicit `aria-live="polite"` |
| `switch` | On/off toggle | `aria-checked` |
| `tab` | Tab in a tab list | `aria-selected`, `aria-controls` |
| `tablist` | Container for tabs | `aria-label` or `aria-labelledby` |
| `tabpanel` | Content associated with a tab | `aria-labelledby` |
| `textbox` | Text input | Accessible name |
| `toolbar` | Grouping of controls | `aria-label` or `aria-labelledby` |
| `tooltip` | Descriptive popup text | Triggered by `aria-describedby` |
| `tree` | Hierarchical list | `aria-label` or `aria-labelledby` |
| `treeitem` | Item in a tree | `aria-expanded` (if parent), `aria-selected` |
| `treegrid` | Grid with expandable rows | Combination of tree and grid properties |

### Common ARIA Properties

| Property | Type | Description |
|----------|------|-------------|
| `aria-activedescendant` | ID reference | Currently active descendant in composite widget |
| `aria-atomic` | Boolean | Whether live region updates should be announced in full |
| `aria-autocomplete` | Token | Whether input offers autocomplete suggestions |
| `aria-busy` | Boolean | Whether an element is being updated |
| `aria-checked` | Tristate | Checked state of checkbox, radio, switch |
| `aria-colcount` | Integer | Total number of columns in table/grid |
| `aria-colindex` | Integer | Column index of cell |
| `aria-colspan` | Integer | Number of columns spanned |
| `aria-controls` | ID reference | Element(s) controlled by this element |
| `aria-current` | Token | Current item in a set (page, step, location, date, time) |
| `aria-describedby` | ID reference | Element(s) that describe this element |
| `aria-details` | ID reference | Element providing detailed description |
| `aria-disabled` | Boolean | Whether the element is disabled |
| `aria-errormessage` | ID reference | Element containing error message |
| `aria-expanded` | Boolean | Whether a collapsible section is expanded |
| `aria-flowto` | ID reference | Next element in alternate reading order |
| `aria-haspopup` | Token | Type of popup triggered (menu, listbox, tree, grid, dialog) |
| `aria-hidden` | Boolean | Whether element is exposed to accessibility API |
| `aria-invalid` | Token | Whether the element has an error (true, grammar, spelling) |
| `aria-keyshortcuts` | String | Keyboard shortcuts for the element |
| `aria-label` | String | Accessible name (when no visible label) |
| `aria-labelledby` | ID reference | Element(s) that label this element |
| `aria-level` | Integer | Hierarchical level (headings, tree items) |
| `aria-live` | Token | How live region updates are announced (polite, assertive, off) |
| `aria-modal` | Boolean | Whether the element is modal |
| `aria-multiline` | Boolean | Whether a textbox supports multiple lines |
| `aria-multiselectable` | Boolean | Whether multiple items can be selected |
| `aria-orientation` | Token | Orientation of element (horizontal, vertical) |
| `aria-owns` | ID reference | Element(s) owned by this element (virtual parent-child) |
| `aria-placeholder` | String | Placeholder text for empty input |
| `aria-posinset` | Integer | Position in a set |
| `aria-pressed` | Tristate | Pressed state of a toggle button |
| `aria-readonly` | Boolean | Whether element is read-only |
| `aria-relevant` | Token list | What live region changes are relevant (additions, removals, text, all) |
| `aria-required` | Boolean | Whether input is required |
| `aria-roledescription` | String | Custom role description |
| `aria-rowcount` | Integer | Total number of rows in table/grid |
| `aria-rowindex` | Integer | Row index of cell |
| `aria-rowspan` | Integer | Number of rows spanned |
| `aria-selected` | Boolean | Whether element is selected |
| `aria-setsize` | Integer | Total number of items in a set |
| `aria-sort` | Token | Sort direction of a column (ascending, descending, none, other) |
| `aria-valuemax` | Number | Maximum value for range widgets |
| `aria-valuemin` | Number | Minimum value for range widgets |
| `aria-valuenow` | Number | Current value for range widgets |
| `aria-valuetext` | String | Human-readable value for range widgets |

---

## Appendix C: Prompt Template for Local LLM Accessibility Audit

Use the following prompt template to perform an accessibility audit with a local LLM. Replace the placeholders with your actual code.

---

```
You are an expert web accessibility auditor. Audit the following code for WCAG 2.1 Level AA compliance.

## Component/Page Name
[NAME]

## Code to Audit
```html
[PASTE HTML/JSX/TEMPLATE CODE HERE]
```

## Associated Styles (if relevant)
```css
[PASTE CSS HERE]
```

## Associated JavaScript (if relevant)
```javascript
[PASTE JS HERE]
```

## Context
- Framework: [React/Vue/Angular/Svelte/vanilla HTML]
- Component type: [form/navigation/modal/data table/etc.]
- User interactions: [describe how users interact with this component]

## Audit Instructions

Evaluate the code against these categories. For each issue found, provide:
1. **Severity**: Critical / Major / Minor
2. **WCAG Criterion**: The specific success criterion violated
3. **Issue**: What is wrong
4. **Location**: Where in the code the issue is
5. **Fix**: Specific code change to resolve it

### Categories to Check
1. Semantic HTML structure
2. Keyboard accessibility (tab order, focus management, key handlers)
3. Screen reader experience (labels, roles, states, live regions)
4. Form accessibility (labels, errors, required fields, grouping)
5. Color and contrast
6. Text alternatives for images and media
7. ARIA usage (correct roles, properties, states)
8. Dynamic content announcements
9. Touch target sizes (for interactive elements)
10. Motion and animation preferences

### Output Format

#### Summary
- Total issues found: [N]
- Critical: [N] | Major: [N] | Minor: [N]
- Overall assessment: [Pass/Conditional Pass/Fail]

#### Issues

[List each issue using the format above]

#### Recommendations
[Additional suggestions for improving accessibility beyond strict WCAG compliance]
```

---

### Variant: Quick Single-Component Audit

```
Check this [component type] for WCAG 2.1 AA accessibility issues. Focus on:
- Missing or incorrect ARIA attributes
- Keyboard navigation problems
- Screen reader announcements
- Missing labels or text alternatives
- Contrast issues in the markup

Code:
[PASTE CODE]

List each issue with its severity (Critical/Major/Minor), the WCAG criterion,
and a specific code fix.
```

### Variant: Full Page Audit

```
Perform a comprehensive accessibility audit of this page. I will provide
the full HTML. Check every element against WCAG 2.1 AA criteria.

Pay special attention to:
- Landmark structure and heading hierarchy
- All form controls and their labels
- All images and their alt text
- Navigation and focus order
- Dynamic content and ARIA live regions
- Color contrast (flag any elements that may fail)

Page HTML:
[PASTE FULL PAGE HTML]

Provide a prioritized list of issues grouped by severity.
```

---

## Appendix D: Common Accessibility Mistakes and Fixes

### 1. Missing Form Labels

**Wrong:**
```html
<input type="email" placeholder="Email address">
```

**Right:**
```html
<label for="email">Email address</label>
<input type="email" id="email" placeholder="jane@example.com">
```

### 2. Non-Semantic Button

**Wrong:**
```html
<div class="btn" onclick="submit()">Submit</div>
```

**Right:**
```html
<button type="submit">Submit</button>
```

### 3. Missing Alt Text

**Wrong:**
```html
<img src="chart.png">
```

**Right:**
```html
<img src="chart.png" alt="Bar chart showing Q3 revenue increased 15% over Q2">
```

### 4. Icon Button Without Label

**Wrong:**
```html
<button><svg><!-- close icon --></svg></button>
```

**Right:**
```html
<button aria-label="Close dialog"><svg aria-hidden="true"><!-- close icon --></svg></button>
```

### 5. Color-Only Error Indication

**Wrong:**
```html
<input type="email" style="border-color: red;">
```

**Right:**
```html
<input type="email" aria-invalid="true" aria-describedby="email-error" style="border-color: red;">
<span id="email-error" role="alert">Please enter a valid email address.</span>
```

### 6. Missing Skip Link

**Wrong:**
```html
<body>
  <nav><!-- 50 navigation links --></nav>
  <main>...</main>
</body>
```

**Right:**
```html
<body>
  <a href="#main-content" class="skip-link">Skip to main content</a>
  <nav><!-- 50 navigation links --></nav>
  <main id="main-content">...</main>
</body>
```

```css
.skip-link {
  position: absolute;
  top: -40px;
  left: 0;
  padding: 8px 16px;
  background: #000;
  color: #fff;
  z-index: 100;
}
.skip-link:focus {
  top: 0;
}
```

### 7. Keyboard Trap in Modal

**Wrong:**
```javascript
dialog.addEventListener('keydown', (e) => {
  // No escape handler, no focus trap management
});
```

**Right:**
```javascript
dialog.addEventListener('keydown', (e) => {
  if (e.key === 'Escape') {
    closeDialog();
    triggerButton.focus();
    return;
  }
  if (e.key === 'Tab') {
    const focusable = dialog.querySelectorAll(
      'button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])'
    );
    const first = focusable[0];
    const last = focusable[focusable.length - 1];
    if (e.shiftKey && document.activeElement === first) {
      e.preventDefault();
      last.focus();
    } else if (!e.shiftKey && document.activeElement === last) {
      e.preventDefault();
      first.focus();
    }
  }
});
```

### 8. Missing Live Region for Dynamic Content

**Wrong:**
```javascript
// Search results update without announcement
resultsContainer.innerHTML = renderResults(data);
```

**Right:**
```html
<div aria-live="polite" id="results-status" class="sr-only"></div>
<div id="results-container">...</div>
```
```javascript
resultsContainer.innerHTML = renderResults(data);
document.getElementById('results-status').textContent =
  `${data.length} results found for "${query}"`;
```

### 9. Removing Focus Outline Without Replacement

**Wrong:**
```css
*:focus {
  outline: none;
}
```

**Right:**
```css
*:focus-visible {
  outline: 2px solid #005fcc;
  outline-offset: 2px;
}
```

### 10. Inaccessible Custom Select

**Wrong:**
```html
<div class="select" onclick="toggleDropdown()">
  <span>Choose an option</span>
  <div class="dropdown">
    <div onclick="select('a')">Option A</div>
    <div onclick="select('b')">Option B</div>
  </div>
</div>
```

**Right:**
```html
<label for="options">Choose an option</label>
<select id="options">
  <option value="a">Option A</option>
  <option value="b">Option B</option>
</select>
```

Or, if a custom design is required:

```html
<label id="select-label">Choose an option</label>
<div role="combobox" aria-expanded="false" aria-haspopup="listbox"
     aria-labelledby="select-label" tabindex="0"
     aria-controls="options-listbox">
  <span>Choose an option</span>
</div>
<ul role="listbox" id="options-listbox" aria-labelledby="select-label" hidden>
  <li role="option" id="opt-a">Option A</li>
  <li role="option" id="opt-b">Option B</li>
</ul>
```

### 11. Missing Heading Hierarchy

**Wrong:**
```html
<h1>My Website</h1>
<h3>About Us</h3>      <!-- Skipped h2 -->
<h5>Our Team</h5>      <!-- Skipped h4 -->
```

**Right:**
```html
<h1>My Website</h1>
<h2>About Us</h2>
<h3>Our Team</h3>
```

### 12. Disabled Zoom on Mobile

**Wrong:**
```html
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
```

**Right:**
```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```

### 13. Auto-Playing Video With Sound

**Wrong:**
```html
<video autoplay>
  <source src="promo.mp4" type="video/mp4">
</video>
```

**Right:**
```html
<video autoplay muted>
  <source src="promo.mp4" type="video/mp4">
  <track kind="captions" src="promo-captions.vtt" srclang="en" label="English">
</video>
```

### 14. Missing Table Headers

**Wrong:**
```html
<table>
  <tr><td>Name</td><td>Email</td><td>Role</td></tr>
  <tr><td>Alice</td><td>alice@co.com</td><td>Admin</td></tr>
</table>
```

**Right:**
```html
<table>
  <caption>Team Members</caption>
  <thead>
    <tr>
      <th scope="col">Name</th>
      <th scope="col">Email</th>
      <th scope="col">Role</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Alice</td>
      <td>alice@co.com</td>
      <td>Admin</td>
    </tr>
  </tbody>
</table>
```

### 15. Hiding Content Incorrectly

**Wrong (hidden from screen readers but visible):**
```css
.hide { aria-hidden: true; } /* aria-hidden is an HTML attribute, not CSS */
```

**Wrong (hidden visually but still takes up space in accessibility tree):**
```css
.hide { opacity: 0; }
```

**Right (hidden from everyone):**
```css
.hidden { display: none; }
```

**Right (visually hidden, available to screen readers):**
```css
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border: 0;
}
```

### 16. Incorrect ARIA on Native Elements

**Wrong:**
```html
<button role="button">Save</button>          <!-- Redundant role -->
<a href="/home" role="link">Home</a>          <!-- Redundant role -->
<input type="checkbox" role="checkbox">       <!-- Redundant role -->
```

**Right:**
```html
<button>Save</button>
<a href="/home">Home</a>
<input type="checkbox">
```

### 17. Missing Language Attribute

**Wrong:**
```html
<html>
```

**Right:**
```html
<html lang="en">
```

For multilingual content:
```html
<html lang="en">
  <body>
    <p>This is English text.</p>
    <p lang="es">Este es texto en espanol.</p>
  </body>
</html>
```

### 18. Insufficient Touch Target Size

**Wrong:**
```css
.icon-btn {
  width: 24px;
  height: 24px;
}
```

**Right:**
```css
.icon-btn {
  width: 44px;
  height: 44px;
  /* or use padding to increase the touch area */
}
```

### 19. No Reduced Motion Support

**Wrong:**
```css
.element {
  animation: slide-in 0.5s ease-in-out;
}
```

**Right:**
```css
.element {
  animation: slide-in 0.5s ease-in-out;
}

@media (prefers-reduced-motion: reduce) {
  .element {
    animation: none;
  }
}
```

### 20. Inaccessible Error Summary

**Wrong:**
```javascript
// Errors shown inline only, no summary, no focus management
fields.forEach(f => f.error && showInlineError(f));
```

**Right:**
```html
<div role="alert" id="error-summary" tabindex="-1">
  <h2>There are 3 errors in this form</h2>
  <ul>
    <li><a href="#name">Name is required</a></li>
    <li><a href="#email">Enter a valid email address</a></li>
    <li><a href="#password">Password must be at least 8 characters</a></li>
  </ul>
</div>
```
```javascript
document.getElementById('error-summary').focus();
```

---

**End of Checklist**

Total checkpoints: 258
