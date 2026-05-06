# Privacy Policy for \* PetPause: Study Timer Overlay

Effective date: May 6, 2026

This Privacy Policy explains how \* PetPause: Study Timer Overlay, also referred to in the app code and older screens as Focus Paws or PetPause, accesses, collects, uses, stores, and shares information.

This document is written for the current Android app implementation in this repository. Replace the contact placeholders before publishing this policy on Google Play.

Privacy contact: [add your privacy support email]

Developer or publisher: [add the Google Play developer or company name]

## Summary

PetPause is a focus and study timer app with a floating companion overlay, strict focus blocking tools, local companion video editing, optional AI companion video generation, Google sign-in, credits, and subscription or one-time generation packs.

The core timer, strict guard settings, selected companions, local imported videos, timer state, and most UI preferences are stored on the device. AI companion generation, account sign-in, credits, purchases, generated media, and generation job status use Firebase and selected AI service providers.

We do not sell personal or sensitive user data.

## Information We Access, Collect, Or Process

### Account Information

If you sign in with Google, the app uses Firebase Authentication and may receive:

- Firebase user ID.
- Google account display name.
- Google account email address.
- Google account profile photo URL.

We use this information to show your profile, sync credits, verify access to paid or credited AI video generation, and associate generated AI videos with your account.

You can use the core timer without signing in. Google sign-in is required for AI video generation, credit balance, generated video history, and production purchase verification.

### Timer And Focus Session Information

The app stores focus timer state locally, including:

- Selected focus duration.
- Selected break duration.
- Remaining timer seconds.
- Current phase, such as focus, paused focus, break, or paused break.
- Theme preference.
- Whether the floating HUD is visible.
- Selected companion overlay assets.
- Selected companion video timing, chroma key, scale, and position settings.

This data is used to run the timer, restore active sessions, continue focus and break cycles, show the floating timer HUD, and restore the timer after the app is closed or the device restarts.

Timer session state is stored on the device in Android SharedPreferences. It is not sent to the AI backend as part of normal timer use.

### Focus Statistics

The app includes a stats screen that displays focus metrics such as focus time, sessions, streaks, goal progress, break balance, best focus hour, and productivity score.

Current focus timer state is stored locally. If future builds connect real session history to the stats screen, that history should be treated as app activity data and this policy should be updated if it is synced or shared outside the device.

### Camera Photos

The app requests the Camera permission so you can take a photo for the "Start with an animal" or AI companion generation flow.

When you take a photo:

- The image is saved temporarily in the app cache.
- The image is compressed and resized before upload.
- The upload image is limited to a maximum side length of 720 pixels.
- The compressed upload is saved as JPEG.
- The compressed upload is limited to approximately 300 KB when possible.

The app no longer performs local ML Kit animal detection. Image eligibility is handled by backend processing or future backend validation.

Camera photos are not uploaded unless you choose to generate an AI companion video.

### Gallery Photos

The app lets you choose an image from your device gallery for AI companion generation. The app uses Android's system photo picker flow for this feature and does not request broad photo library permissions.

When you pick an image:

- The app receives access only to the image you selected.
- The image is compressed and resized before upload.
- The compressed image may be uploaded to Firebase only when you request AI companion generation.

### Local Companion Videos

The app lets you select a local video to create a companion overlay.

When you choose a video:

- The app receives access only to the video you selected.
- The selected video is copied into the app's private files directory.
- The app reads video duration and preview frames locally.
- The app can save intro and loop timing.
- The app can save chroma key background removal settings.
- The app can save crop, zoom, offset, and thumbnail settings.
- The app can generate a local thumbnail image.

Local imported companion videos are stored on your device and are not uploaded to Firebase or AI providers unless a separate upload feature is added in the future.

You may delete user-added companions in the app. Built-in default companions cannot be deleted.

### AI Companion Video Generation

The app can generate an AI companion video from a selected animal image and a selected action.

When you request AI generation, the app sends the following to Firebase Cloud Functions:

- Compressed JPEG image data encoded as Base64.
- SHA-256 hash of the compressed image.
- MIME type.
- Client-reported maximum upload dimension.
- Selected action ID from the app's allowed action list.
- Firebase authenticated user ID.
- App-generated client install ID.
- Source label identifying the app flow that requested generation.

The backend validates the request before spending credits or calling AI providers. Validation includes authentication, App Check, request size, MIME type, selected action allowlist, credit availability, pending-job limits, user rate limits, network rate limits, install rate limits, and global generation controls.

For each accepted AI generation job, the backend may:

- Store the uploaded compressed image in Firebase Storage under your user path.
- Create a Firestore job record under your user ID.
- Send the uploaded animal image to OpenAI to generate a walking frame.
- Send the uploaded animal image to OpenAI to generate an action frame.
- Store the generated walking and action images in Firebase Storage.
- Send the walking and action frames to the Seedance video provider to generate a short video.
- Store the final generated MP4 video in Firebase Storage.
- Store provider task IDs, generation status, timestamps, storage paths, error messages, and billing or credit metadata.

The app uses fixed server-defined action IDs. Users cannot send arbitrary prompt text from the app for AI generation. This is designed to reduce prompt injection and keep generation behavior controlled by the backend.

Generated videos appear in the Paws screen. In-progress jobs are shown as processing and are not selectable until the video is ready. When you select a completed generated video, the app downloads it from Firebase Storage to the app's private files directory and opens it in the local companion editor for chroma key removal and saving as a companion.

### AI Actions

The app uses predefined AI action IDs, including examples such as happy idle, dancing, waving, sleeping, sitting, grooming, begging pose, head tilt, zoomies, play bow, high five, peekaboo, toy pounce, roll over, snack face, moonwalk, and other app-defined animal actions.

The selected action ID is sent to the backend. Freeform action prompts are not collected from the user in the current implementation.

### Generated Media

Generated AI output can include:

- Walking frame image.
- Action frame image.
- Final MP4 video.
- Job thumbnail or preview image.
- Local downloaded copy of the generated video.
- Local companion thumbnail after chroma key processing.

Generated media is associated with your Firebase user ID. Generated media remains available in your account until it is deleted according to our retention practices or after you request account or data deletion.

### Credits, Subscriptions, And Payments

The app includes credit-based access to AI companion generation. One pro generation currently costs 100 credits.

The app may display:

- Credit balance.
- Pro generations available.
- Plan name.
- Subscription status.
- Subscription start and end timestamps.
- Monthly or yearly credit bucket balance.
- Credit bucket expiration timestamp.
- Lifetime credits granted, spent, or refunded.

Production purchases should be verified through Google Play on the backend. The backend may receive and process:

- Product or plan ID.
- Google Play purchase token.
- Purchase token hash.
- Order ID if returned by Google Play.
- Purchase timestamp.
- Subscription or one-time purchase status.

The app and backend do not collect or store your credit card number, bank account number, or full payment credentials. Payment processing is handled by Google Play.

Development builds may include a mock purchase flow for testing. Mock purchases are intended for development only and should not be enabled in production.

### Installed App List And App Icons

Strict Guard setup shows launchable apps installed on your device so you can choose blocked apps and allowed apps.

To show this list, the app queries Android PackageManager for launchable apps and may display:

- App name.
- Package name.
- App icon.

Your selected blocked and allowed package names are stored locally in SharedPreferences. The app does not upload the full installed app list or your selected block list to Firebase in the current implementation.

### Usage Access And Foreground App Detection

Strict Guard can use Android Usage Access to detect which app is currently in the foreground during an active focus session.

If you grant Usage Access, the app may read recent foreground app events and package names so it can decide whether to warn, block, or redirect based on your strict mode settings.

The app uses this data to:

- Show a soft warning for selected blocked apps in Soft mode.
- Block selected apps in Guard mode.
- Block launchable apps except allowed and system-excluded apps in Deep mode.
- Avoid blocking during break time.
- Detect blocked apps even if focus resumes while another app is already open.

Foreground app package names are processed on the device for strict guard behavior. They are not uploaded to Firebase or AI providers in the current implementation.

### Strict Guard Modes

The app includes several strict focus modes:

- Off: no app blocking.
- Soft: shows a warning for selected blocked apps while still allowing touch-through interaction.
- Guard: blocks selected blocked apps during focus.
- Deep: blocks most launchable apps except allowed apps and default system exclusions.

Strict Guard is active only during focus or paused focus. It is not active during break time.

Strict Guard settings stored locally may include:

- Selected mode.
- Notice style.
- Blocked package names.
- Allowed or excluded package names.
- Flip-phone trigger setting.
- Boot restore setting.
- Companion backdrop style.
- Focus notice setting.
- Deep mode setting to block device settings.

### Device Settings Blocking In Deep Mode

Deep mode can optionally block or redirect away from Android Settings apps while focus is active. This is intended to prevent disabling strict focus protections during a deep focus session.

This feature uses package names and app launch behavior. It does not collect your Android Settings content.

### Overlay Companion, HUD, And Blocking Notice

The app uses Android overlay permission to show floating content over other apps during an active timer. This can include:

- Mini bubble timer HUD.
- Expanded timer HUD.
- Companion video overlay.
- Soft warning overlay.
- Strict blocking overlay.
- Notice text and timer overlay.
- Backdrop styles such as none, black, white, or edge glow.

The overlay feature does not record your screen, capture screenshots of other apps, or read content from other apps. It displays PetPause UI on top of other apps.

In Soft mode, the companion overlay is designed to pass touches through so the app underneath remains usable. In Guard and Deep modes, overlays may block touch input to enforce strict focus.

### Notification Permission

The app requests notification permission on Android versions that require it so it can show foreground timer notifications while the timer or overlay service is running.

The foreground notification may show the current phase and remaining time, such as focus or break.

### Notification Listener Access

If you grant Notification Listener access, the app can receive notification events from Android. The current implementation uses notification package names and notification keys to cancel notifications from apps that should be blocked during strict focus.

Android may technically provide notification metadata or content to a notification listener service. PetPause's current strict notification code uses the package name and notification key for blocking behavior and does not upload notification contents to Firebase or AI providers.

### Boot Restore

If boot restore is enabled, the app receives Android boot completed or package replaced broadcasts so it can restore an active focus session after restart or app update.

Boot restore uses locally saved timer session state and strict settings. It does not upload boot events to the backend in the current implementation.

### Flip-Phone Focus Trigger

The app includes an optional flip-phone trigger that uses the accelerometer to detect when the device is face down for a short stable period.

This feature processes accelerometer readings on the device. The app does not upload raw sensor readings or a sensor history to Firebase or AI providers in the current implementation.

### Onboarding And Spotlight Tutorial

The app stores whether onboarding and spotlight tutorials are complete. This is stored locally so the app knows whether to show education screens again.

### Theme And UI Preferences

The app stores theme preference, selected screen state, selected companion, strict focus preferences, and similar UI state locally. Theme changes may also follow your system light or dark setting.

### App-Generated Identifiers And Security Signals

The app creates a random client install ID and stores it locally. When you request AI generation, the client install ID is sent to the backend and hashed for rate limiting and abuse prevention.

The backend may also create rate-limit keys using request metadata such as IP address and user agent, then store hashes or rate-limit counters. These are used to reduce automated abuse, repeated requests, fraud, and cost spikes.

Firebase App Check with Play Integrity is used to help confirm requests come from a legitimate app instance.

## How We Use Information

We use the information described above to:

- Run the focus timer.
- Continue the timer while the app is closed or another app is open.
- Show the floating HUD and companion overlay.
- Enforce strict focus settings.
- Show blocked and allowed app lists.
- Suppress blocked-app notifications during strict focus when notification listener access is granted.
- Restore active focus sessions after restart if boot restore is enabled.
- Let users import and edit local companion videos.
- Let users remove green-screen backgrounds from companion videos.
- Let users create AI companion videos from selected images and actions.
- Display generation job status.
- Download generated videos.
- Manage credits, purchases, and subscriptions.
- Prevent abuse, fraud, duplicate spending, and excessive provider cost.
- Debug failed generation jobs and improve reliability.
- Provide customer support if you contact us.

## When Information Is Shared

We share information only as needed to provide app functionality, operate the backend, process payments, generate AI media, protect the service, or comply with law.

### Firebase And Google Services

The app and backend use Firebase and Google services, including:

- Firebase Authentication.
- Firebase App Check and Play Integrity.
- Firebase Cloud Functions.
- Firebase Firestore.
- Firebase Storage.
- Google Play Billing and Google Play Developer API for production purchase verification.

These services process account, authentication, app verification, purchase verification, storage, and generation job information needed by the app.

### OpenAI

For AI companion generation, the backend sends your uploaded animal image to OpenAI to generate the walking frame and action frame. OpenAI receives the image and server-defined prompt instructions needed for frame generation.

The mobile app does not contain OpenAI API keys and does not call OpenAI directly.

### Seedance / BytePlus Video Provider

For final AI video generation, the backend sends the generated walking frame and action frame to the Seedance video provider. The provider returns a generated video URL or result that the backend downloads and stores in Firebase Storage.

The mobile app does not contain Seedance API keys and does not call Seedance directly.

### Google Play

For payments, Google Play handles payment processing. The app and backend may process plan IDs and purchase tokens to verify entitlements. We do not receive your full payment card details.

### Legal Or Safety Reasons

We may disclose information if required by law, legal process, security investigation, fraud prevention, or to protect the rights and safety of users, the app, the developer, or service providers.

## What We Do Not Do

The current app implementation does not:

- Sell personal or sensitive user data.
- Use camera access unless you open the camera photo flow.
- Request microphone access.
- Request precise or approximate location permission.
- Request contacts permission.
- Request SMS or call log permission.
- Request broad media library permissions such as READ_MEDIA_IMAGES or READ_MEDIA_VIDEO.
- Upload your full installed app list to Firebase.
- Upload foreground app usage events to Firebase.
- Upload notification content to Firebase.
- Record other apps' screens.
- Capture screenshots of blocked apps.
- Use user-written prompts for AI generation.

## Data Storage And Security

### Local Device Storage

Local data may be stored in:

- Android SharedPreferences.
- App cache.
- App private files directory.

This includes timer state, theme settings, strict guard settings, selected package names, local companion videos, generated video downloads, thumbnails, and onboarding state.

The Android manifest currently allows Android backup. Depending on a user's Android backup settings, some local app data may be backed up by Android's system backup service. Users can manage Android backup in device settings.

### Firebase Storage And Firestore

Firebase stores AI uploads, generated files, job documents, credit wallet data, billing metadata, usage counters, rate-limit records, and account-linked generation records.

Firestore rules restrict users to reading their own user and generation documents. Storage rules restrict users to reading their own uploads and generated job files. Users cannot directly write generated output paths.

### Backend Secrets

Provider API keys, including OpenAI, Seedance, and Google Play service credentials, are stored on the backend through Firebase or Google Cloud secret handling. These keys are not stored in the Android app, Firestore, Remote Config, Firebase Storage, or public client code.

### Transmission

The app and backend use HTTPS or provider SDK secure transport for network communication where supported by the platform and providers.

## Data Retention

Local data remains on your device until:

- You delete it inside the app where available.
- You clear app data.
- You uninstall the app.
- The app cache is cleared by Android.

AI generation records and files may remain in Firebase until:

- They are no longer needed to provide generation history and downloads.
- You request deletion.
- The developer removes old data under internal retention rules.
- Retention is required for fraud prevention, billing, security, accounting, or legal reasons.

Rate-limit records, hashed install or network keys, error messages, purchase verification records, and billing records may be retained as needed for abuse prevention, refunds, accounting, purchase verification, or legal compliance.

## Data Deletion And Account Deletion

If you want to delete your account data, generated AI media, uploaded images, billing-related app records, or other personal data associated with PetPause, contact us at:

[add your privacy support email]

If you use Google sign-in, include the Google account email used in the app so we can locate the Firebase account. We may need to retain some records if required for fraud prevention, purchase verification, refunds, accounting, security, or legal compliance.

Before publishing to Google Play, the app or a public web page should provide a readily discoverable account deletion request path that matches Google Play's account deletion requirements.

## Your Choices And Controls

You can control app data and permissions in these ways:

- Use the core timer without signing in.
- Sign in with Google only if you want AI generation, credit sync, or purchase features.
- Choose camera or gallery for AI photo input.
- Deny Camera permission and use gallery selection instead.
- Avoid AI generation if you do not want an image uploaded.
- Use local companion videos without uploading them.
- Delete user-added companions.
- Choose Strict Guard Off, Soft, Guard, or Deep.
- Change blocked and allowed app selections.
- Disable the focus notice overlay.
- Change overlay backdrop style.
- Disable boot restore.
- Revoke overlay permission in Android settings.
- Revoke usage access in Android settings.
- Revoke notification permission in Android settings.
- Revoke notification listener access in Android settings.
- Clear app data or uninstall the app to remove local data from the device.
- Contact us to request deletion of server-side account and generated media records.

## Android Permissions Used

The app may request or declare the following Android permissions:

| Permission | Why The App Uses It |
| --- | --- |
| INTERNET | Communicate with Firebase, Google sign-in, purchase verification, and AI generation backend. |
| ACCESS_NETWORK_STATE | Check network availability for online features. |
| CAMERA | Let users take an animal photo for AI companion generation. |
| SYSTEM_ALERT_WINDOW | Show the floating HUD, companion overlay, soft warning, and strict blocking notices over other apps. |
| FOREGROUND_SERVICE | Keep the focus timer and overlay service running while the app is not in the foreground. |
| FOREGROUND_SERVICE_SPECIAL_USE | Declare the foreground service type used for the focus timer overlay. |
| POST_NOTIFICATIONS | Show timer and foreground service notifications on supported Android versions. |
| RECEIVE_BOOT_COMPLETED | Restore an active focus session after restart if boot restore is enabled. |
| PACKAGE_USAGE_STATS | Detect the current foreground app for Strict Guard when the user grants Usage Access. |
| BIND_NOTIFICATION_LISTENER_SERVICE | Allow the optional notification listener service to cancel blocked-app notifications when the user grants notification access. |

The app also declares package visibility queries for launcher and home apps so it can display app choices for strict blocking and resolve home/system exclusions.

## Children's Privacy

PetPause is not directed to children under 13 or the minimum age required by applicable law. If you believe a child has provided personal information through the app, contact us so we can review and delete the information where required.

## International Processing

Firebase, Google, OpenAI, Seedance/BytePlus, and other service providers may process information in countries other than your own. By using features that require these services, you understand that data may be processed where those providers operate.

## Third-Party Service Policies

The app relies on third-party services that have their own privacy and data handling practices, including:

- Google Firebase and Google Play services.
- OpenAI.
- Seedance / BytePlus ModelArk or the configured Seedance video provider.

You should review their policies for additional details about how they process data submitted through their services.

## Changes To This Policy

We may update this Privacy Policy as the app changes. If we make material changes, we will update the effective date and, where appropriate, provide notice in the app or through the store listing.

## Contact

For privacy questions, data access requests, or deletion requests, contact:

[add your privacy support email]

For Google Play publishing, this Privacy Policy should be hosted at an active, publicly accessible, non-editable URL and linked from the app and from Play Console.
