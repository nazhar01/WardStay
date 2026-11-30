# 🏥 WardStay

**A caregiver dashboard built from personal experience, curiosity, and a lot of JavaScript debugging.**

## 🌿 Why I Built WardStay

WardStay started with something personal.

While helping care for my mother, I became familiar with how much information a caregiver needs to keep track of: doctor updates, medications, appointments, observations, and the small details that can easily get lost during a hospital stay.

I wanted to explore how a simple web application could bring some of that information together in one place.

At the same time, I was transitioning into software engineering from a background in Biology and professional administrative work. I wanted to build something that would challenge me to apply what I was learning instead of simply following tutorials.

That became WardStay.

It is my first substantial frontend portfolio project, built using HTML, CSS, and vanilla JavaScript while studying the IBM Full Stack Software Developer Professional Certificate.

## ✨ What WardStay Can Do

WardStay is a single-patient caregiver dashboard with five main views:

- **Dashboard:** Displays patient information, admission details, vital-sign examples, medication information, and hospital updates.
- **Patient:** Allows the patient's displayed name to be updated.
- **Medication:** Tracks a demonstration medication's Taken/Pending status and records status changes.
- **Caregiver Notes:** Allows caregivers to create, read, edit, and delete notes.
- **Timeline:** Displays Doctor and Medication events with category filtering.

The application uses browser `localStorage` to preserve supported information between page refreshes.

The interface includes responsive styling and subtle navigation animations.

## 🛠️ Built With

- HTML5 — page structure and forms
- CSS3 — layouts, styling, responsive rules, and animations
- Vanilla JavaScript — DOM manipulation, event handling, application state, and feature logic
- Browser localStorage — client-side data persistence
- Git and GitHub — version control

I chose to work with vanilla JavaScript because I wanted to understand the fundamentals before relying on frameworks.

## 💡 What I Learned

Building WardStay gave me practical experience with problems I couldn't fully appreciate through coursework alone.

I worked on connecting interface elements to JavaScript, managing navigation between views, saving and retrieving data, building notes functionality, and generating Timeline events.

I also learned that getting a feature to work once isn't always enough. Testing different user actions, checking what happens after a refresh, and debugging unexpected behaviour became important parts of the project.

Some features took several attempts. Others worked until a small change exposed a problem somewhere else.

Working through those issues has been part of learning how software is built and maintained.

## 🚧 Current Scope and Future Plans

WardStay is a frontend learning project and prototype, not a production medical record system.

Potential future improvements include:

- Support for multiple medication entries and medication creation.
- More detailed medication history and reconciliation records.
- Import/export functionality.
- Additional data validation and error handling.
- Backend storage and user authentication.
- Exploration of React as the project develops.

These are future plans, not features currently available in the application.

## 🔒 Demonstration Data

WardStay uses a fictional patient identity, with some demonstration scenarios inspired by personal caregiving experiences.

The application is intended to demonstrate frontend development skills. It does not provide medical advice or independently verify medication records.

Data saved through `localStorage` remains in the user's browser and is not synchronised to a backend.

## 👩‍💻 About the Developer

I'm Nurul Afifah Azhar, a Biology graduate transitioning into software engineering.

WardStay is part of my journey towards becoming a software developer and developing the confidence to design, build, debug, and improve applications independently.

I'm continuing to study, practise, and build projects that connect technical learning with real-world problems.

## 🚀 Live Demo

[Launch WardStay](https://nazhar01.github.io/WardStay/)

Explore the live application directly in your browser.
No installation required.
