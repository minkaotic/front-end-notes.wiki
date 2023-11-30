Web accessibility best practices aim to make websites accessible to the widest range of people possible.

**20% of the population** has some form of disability, and for the vast majority of these users, it significantly impacts their experience of the web. These may be:

#### Common physical disabilities
- colour blindness
- visual impairments 👉 users relying on screen reader
- motor issues or similar 👉 users relying on keyboard or other devices to navigate

#### Cognitive issues
- learning disability
- inability to remember or focus
- seizures

#### Temporary impairments
- post surgery/injury
- high stress situations
- ...and generally people will experience changing abilities throughout their lives

#### Additionally, people may have technical issues
- slow connection
- small screens
- old tech

## Prioritising Web Accessibility...
At a basic level, building our websites / applications in an accessible way is simply the *right thing to do*.

But in many countries, this is legally enshrined too, and the [Web Content Accessibility Guidelines (WCAG)](https://github.com/minkaotic/front-end-notes/wiki/Making-sense-of-the-WCAG-guidelines) provide a global standard for building accessible websites.

There is a misconception that making websites accessible "is costly" or "takes too much time", but this turns out not to be the case if we understand what is required and embed accessibility considerations into the *whole* development process, rather than approaching them as an afterthought.

## How common disabilities affect the way people use the web
Let's understand the different user groups we want to keep in mind a little better, and what common requirements / barriers are for each group.

### Users with blindness & visual impairments
- use enlarged / reduced text size
- use custom fonts / colours / spacing
  - 👉 **custom settings should not break site**
- rely on text-to-speech (screen readers)
  - 👉 **semantic markup** is super important to ensure our site can be interpreted sensibly
- rely on alternative navigation support (usually keyboard)
- rely on appropriate colour contrast
- require descriptions of video content, e.g. transcripts

#### ☹ Common barriers on the web:
- missing text alternatives for visual content - icons or images
- controls with missing / improper labels
- purely relying on colour to convey meaning - e.g. green/red

### Users with cognitive, learning & neurological disabilities
These may be due to a wide range of conditions such as:
- ADHD
- Autism
- Down syndrome
- Anxiety / depression (trouble focusing, blurred vision)
- Dementia
- MS

As developers, we need to ensure:
- Clear structure
- Consistent labelling
- Predicable functionality

#### ☹ Common barriers:
- complex navigation / layouts / wording
- lack of explicit sign posting along a user journey
- large amounts of text without images
- moving / flashing content
- animations or audio that cannot be disabled

### Users with physical & motor disabilities
Some common causes of these include:
- Limitations of muscular control
    - paralysis
    - joint disorders
    - chronic pain
- Amputation
- Arthritis
- RSI

Users may therefore rely on alternative interaction devices, such as special keyboards/mouse, head pointer/mouth stick, foot switches, voice control, eye tracking

As developers, we need to ensure:
- Large clickable areas
- provide ample time
- help correcting errors
- clear focus indication
- skip links in big navigation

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

