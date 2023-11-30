Web accessibility best practices aim to make websites accessible to the widest range of people possible.

**20% of the population** has some form of disability, and for the vast majority of these users, it significantly impacts their experience of the web.

## Prioritising Web Accessibility...
At a basic level, building our websites / applications in an accessible way is simply the *right thing to do*.

But in many countries, this is legally enshrined too, and the [Web Content Accessibility Guidelines (WCAG)](https://github.com/minkaotic/front-end-notes/wiki/Making-sense-of-the-WCAG-guidelines) provide a global standard for building accessible websites.

There is a misconception that making websites accessible "is costly" or "takes too much time", but this turns out not to be the case if we understand what is required and embed accessibility considerations into the *whole* development process, rather than approaching them as an afterthought.

## Understanding users: How common disabilities affect the way people use the web
There are many types of impairments that may impact how a person experiences the web:

- Common **physical disabilities** include colour blindness, visual impairments or motor issues
- **Cognitive issues**, such as learning disability, seizures, and a broad spectrum of health conditions that affect a person's ability to remember or focus
- **Temporary impairments**, i.e. post surgery/injury, high stress situations (such as locating important information online during a personal emergency) and general variability in a person's abilities throughout their lives
- **Technical issues**, including slow connection, small screens or old tech


## How common disabilities affect the way people use the web
To serve all our users, we need to be aware of different user groups and their requirements, as well as common barriers they face.

### Users with blindness & visual impairments
To support users relying on *screen readers* for navigating a web application, the most important consideration for our applications is to follow **[semantic markup](semantic-markup/intro)** best practices, to ensure screen readers can interpret the content sensibly.

These users also typically rely on alternative navigation support (usually via keyboard), and require descriptions of video content, e.g. transcripts.

Users with less severe visual impairments may rely on appropriate colour contrast, or the ability to use your application in an enlarged / reduced text size, or apply custom fonts / colours / spacing. It is therefore important to check that custom settings do not break site.

#### 🔥 COMMON BARRIERS
- missing text alternatives for visual content such as icons or images
- controls with missing / improper labels
- purely relying on colour to convey meaning - e.g. green/red

#### 💖 DO THIS
- include keyboard-only navigation in the manual testing/QA of your applications
- follow **[semantic markup](semantic-markup/intro)** best practices, especially for visual content and forms
- use iconography and textual clues in addition to colour

### Users with cognitive, learning & neurological disabilities
These may be due to a wide range of conditions such as: ADHD, autism, Down Syndrome, anxiety/depression (which can result in trouble focusing or blurred vision), dementia, MS and many others.

#### 🔥 COMMON BARRIERS
- complex navigation / layouts / wording
- lack of explicit sign-posting along a user journey
- large amounts of text without images
- moving / flashing content
- animations or audio that cannot be disabled

#### 💖 DO THIS
- Clearly structure any information presented to the user
- Use consistent labeling
- Ensure functionality is predictable

### Users with physical & motor disabilities
Common causes of these include:
- Limitations of muscular control (such as paralysis, joint disorders, or chronic pain)
- Amputation
- Conditions such as arthritis or RSI

These users may rely on alternative interaction devices, such as special keyboards/mice, head pointer/mouth stick, foot switches, voice control, or eye tracking.

#### 💖 DO THIS
- Use large clickable areas
- Provide ample time (avoid timeouts on forms or other interactions)
- Provide help correcting errors
- Test your app using keyboard-only navigation
- Make use of clear focus indication
- Add skip links to complex navigation

### Users with auditory or speech impairments
Whilst these users will find much of the web accessible, depending on our apps' feature set we need to also bear in mind users who:
- rely on closed captions or transcripts for video and audio content
- may struggle with audio that has too much background noise
- may struggle or be unable to use voice-controlled services

---

## Further reading
- Learn more about [the overlap of **usability** and **accessibility**](https://ncdae.org/resources/articles/cognitive/)
- [The social model of disability](https://itss.d.umn.edu/articles/a11y-social-model-disability)
- [Giving a Damn about Accessibility - UX handbook]
(https://static1.squarespace.com/static/6071fa745947937fc933ecbb/t/60a02725893d22758a6207c5/1621108519636/Giving-a-damn-about-accessibility.pdf)
- Install the [**Web Disability Simulator** Chrome extension](https://chrome.google.com/webstore/detail/web-disability-simulator/olioanlbgbpmdlgjnnampnnlohigkjla?hl=en) and try out different types of impairment on a website you commonly work on
- [Install a screen reader](https://www.nvaccess.org/download/) and complete a key journey using it in combination with the keyboard
    - does the speech output make sense?
    - are there redundant things read out?
    - are there parts of the journey that are 'silent' and thus a person relying on a screen reader wouldn't be able to access?
- Learn more about [the **curb cut effect**](https://mosaicofminds.medium.com/the-curb-cut-effect-how-making-public-spaces-accessible-to-people-with-disabilities-helps-everyone-d69f24c58785)
   ![the curb cut effect](https://i.imgur.com/euJFRca.jpg)

