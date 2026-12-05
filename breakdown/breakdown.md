# Breath Garden

AET 330T AI Explorations · Fall 2026

Project breakdown draft · December 2, 2026

[Try Breath Garden](https://zehan-t.github.io/breath-garden/) · [Project repository](https://github.com/zehan-T/breath-garden) · [Version reviewed](https://github.com/zehan-T/breath-garden/tree/5d8bf15)

## Overview

Breath Garden is a mobile-first website that turns gentle exhalations into digital flowers. As a voice teacher and student, I wanted to make the repetitive breathing exercises that open a lesson or practice session feel more engaging. A short session gives the user something to notice as it happens and something to revisit later in My Garden. The project is designed for singers and voice students, and anyone can try it as a short creative break.

## Goals

The central goal was for a first-time user to understand how to begin and quickly see a connection between an exhalation and the flower on screen. The visual direction was calm and spacious, with pale blue, lavender, and soft light. Growth is a visual record of the interaction. The live signal represents relative microphone input, which cannot tell the user their airflow, lung capacity, or vocal technique.

## Starting point and tools

I started with the course's Project 5 repository template and built the application in HTML, CSS, and JavaScript. SVG let me draw flowers that remain sharp at different screen sizes and animate parts independently. Web Audio reads the live microphone signal. Browser storage retains the garden on the same device, and GitHub Pages hosts the site. A static site was enough for the interaction, collection, and deployment.

I used Codex to help implement changes and run checks. I directed the design, tested iterations on my phone, and corrected the Agent when a proposal or implementation did not match what I was asking for.

## Design

The home screen introduces the activity and offers 15-, 30-, and 60-second sessions. The practice screen asks the user to stay quiet for a brief calibration before gently exhaling toward the microphone. A soft glow and a brief message acknowledge detected input. The live Mic signal percentage is available when the user wants a more detailed indication of what the phone is receiving.

The main animation starts with a seed at ground level. A stem rises, leaves unfold, and the bud opens. Cloud Bloom, Moon Bell, Orchid Veil, and Peony Mist share the same ground line in a bouquet. A 15-second session uses one flower, a 30-second session uses two, and a 60-second session uses three. Each session draws its flower types from the same set. My Garden displays the recorded final stage of each saved session.

## How the system works

```text
Begin Breathe → Microphone permission → Quiet calibration
                                             │
                                             ▼
                                  Live sound analysis
                                             │
                                             ▼
                              Growth state and SVG animation
                                             │
                                    Accepted session
                                             │
                                             ▼
                                Local record → My Garden
```

When the user starts, the browser asks for microphone access if needed. JavaScript uses the first 1.6 seconds of sampling as a quiet reference for that room and device. A signal above the calibrated threshold has to persist briefly before it contributes to growth. The growth state determines which parts of the SVG are visible and how far the bud has opened.

For a session with sufficient detected input, the site stores the date, duration, relative sound statistics, growth, and the flower plan. My Garden reads those records and reconstructs the final bouquets. The microphone stream is analyzed in the browser. The code does not record or upload audio.

## Process and key decisions

1. **Make the flower respond to real exhalations.** The pitch included a microphone-free version of Breathe. I moved toward live microphone input because connecting an exhalation to visible growth became the defining interaction. That decision made permission and calibration part of onboarding.
2. **Build a collection from the same growth system.** I expanded the first flower into bouquets and saved the flower plan and final growth with every result. My Garden uses the same renderer as the practice screen, so it can reconstruct what the user grew.
3. **Refine the silhouettes and alignment.** I initially reported that the sunflower-like bloom looked misaligned. The Agent moved the whole plant, and I clarified that I meant the relationship between its center and petals. I ultimately replaced that design with Orchid Veil and Peony Mist and kept the ground line aligned across flower types.
4. **Balance calm feedback with a useful signal readout.** I asked for the petals to glow so people could see when the garden detected a breath. After trying the version without the percentage, I asked to restore it. I also asked for faster growth at a comfortable effort and removed the underground roots after seeing that animation.
5. **Focus the showcase on Breathe.** Hum responded weakly in my phone tests at a comfortable distance. I tried different sensitivity and frequency-based responses, then removed Hum from the home screen. Sing remains a visible future idea.

## Testing and results

- **Phone observations.** I saw Breathe drive flower growth and observed no obvious false triggering in my test. I confirmed that the flower counts matched the session lengths and that the multi-flower layout felt open enough. My Hum tests showed that results could differ noticeably with microphone distance.
- **Software checks.** A December 2 static check passed for version `5d8bf15`. It checked that JavaScript selectors resolve, local resources exist, and the expected flower types, count rules, and shared baseline are present. The deployment returned the page, JavaScript, and CSS over HTTPS. These checks did not use a physical microphone.
- **Remaining evidence.** Add the actual November 30 peer-review observations and any subsequent changes once they are confirmed. A broader device test and independent first-time usability test are still needed to evaluate those original goals. The current version requires microphone permission. Hum, Sing, and a microphone-free mode remain outside the usable showcase flow.

## Reflection

My own phone tests changed the project more than tuning numbers in isolation. When the flower took too long to appear, the exercise felt more demanding. When I could see the glow and signal reading, I could tell whether the microphone was picking up an exhalation. Next time I would test permission, distance, and the first few seconds on more than one phone before building a second sound mode. A microphone-free guided session would be the next addition I would explore.

## Credits and sources

- Application development and design direction for this course project, with implementation and testing assistance from Codex. The Phase 1 logo concept was made with OpenAI image generation. [Logo concept and project sources](https://github.com/zehan-T/breath-garden/tree/5d8bf15)
- MDN Web Docs served as technical reference. The project did not copy code samples from these pages. [Microphone access](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia) · [Web Audio analysis](https://developer.mozilla.org/en-US/docs/Web/API/AnalyserNode) · [Browser storage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage)
- The site uses browser and system fonts and has no external JavaScript library, third-party audio, or stock imagery.
