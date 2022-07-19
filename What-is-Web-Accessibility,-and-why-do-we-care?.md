## What is web accessibility and why do we care?

- **Goal:** Making websites accessible to the widest range of people possible
- **20% of the population** has some form of disability, these may be:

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

---
## 📚 Homework
1. Learn more about [the **curb cut effect**](https://mosaicofminds.medium.com/the-curb-cut-effect-how-making-public-spaces-accessible-to-people-with-disabilities-helps-everyone-d69f24c58785) and note down your most important takeaways.
   ![the curb cut effect](https://i.imgur.com/euJFRca.jpg)

2. Learn more about [the overlap of **usability** and **accessibility**](https://ncdae.org/resources/articles/cognitive/) - what key insights do you gain from reading about this subject?

---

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

### Prioritising Web Accessibility...
- building our websites / applications in an accessible way is simply the *right thing to do*
- but in many countries, this is legally enshrined too (and the [Web Content Accessibility Guidelines (WCAG)](https://github.com/RaisingITDev/frontend-learning/wiki/Making-sense-of-the-WCAG-guidelines) provide a global standard for building accessible websites)
- there is a misconception that making websites accessible "is costly / takes more time"
  - but this turns out not to be true if we understand what is required and don't treat it as an afterthought
  - accessibility considerations should be part of the *whole* development process
- it's really useful if there is someone to champion this

---

## 📚 Homework

1. Install the [**Web Disability Simulator** Chrome extension](https://chrome.google.com/webstore/detail/web-disability-simulator/olioanlbgbpmdlgjnnampnnlohigkjla?hl=en) and try out different types of impairment on a website you commonly work on
1. On the websites you look after, test navigating around with just the keyboard
    - does the navigation order seem right?
    - are you able to tell which part of the page you're on at all times?
    - are you able to complete your most important user journeys?
2. [Install a screen reader](https://www.nvaccess.org/download/) and complete a key journey using it in combination with the keyboard
    - does the speech output make sense?
    - are there redundant things read out?
    - are there parts of the journey that are 'silent' and thus a person relying on a screen reader wouldn't be able to access?

