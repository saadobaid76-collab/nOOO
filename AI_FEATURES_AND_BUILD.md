# StudyMate AI tools update

## Added in this source update

- **AI Coach (offline):** keeps using local study sessions, unfinished tasks, and subjects to estimate focus intervals and suggest priorities.
- **Daily routine helper (offline):** lists up to four highest-priority unfinished tasks and can add them to Planner as study tasks, spaced one hour apart starting at 9:00 AM (or the next day if that time has passed).
- **Study summarizer (offline):** accepts pasted lesson text or loads one of the first five saved notes, then extracts high-scoring sentences as a revision summary. This is a lightweight extractive algorithm, not a generative language model.

## Not included / not yet verified

- Online generative AI is **not connected**. A production integration should call a secure backend; do not put a private AI API key inside an APK because APK contents can be inspected.
- The existing Pomodoro service currently exposes timer controls through its notification and in-app UI. A separate floating overlay permission/service is not added in this update.
- This source update has not been compiled or tested on a physical tablet in this environment. Use the GitHub Actions workflow to build and check the APK before installing it.

## Build without Android Studio

1. Upload/commit the contents of this project to the `main` branch of the StudyMate GitHub repository.
2. Open the repository's **Actions** tab.
3. Run **Build StudyMate APK**.
4. When the run succeeds, open it and download the `StudyMate-debug-apk` artifact.
5. Extract the artifact ZIP and install `app-debug.apk` on the tablet.
