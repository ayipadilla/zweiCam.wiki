# zweiCam Wiki

## Architecture
The project aims for a clear separation of responsibilities while keeping the architecture lightweight and appropriate for the scope of the application.

The codebase is organized primarily around the two main application flows:

- **Camera** — responsible for the complete capture experience, from camera session setup and live preview through photo/video capture.
- **Feed** — responsible for loading and presenting previously captured media.

Each flow is separated into **Data** and **Presentation** layers. The Presentation layer contains the SwiftUI views and their corresponding ViewModels. ViewModels expose the state required by the UI and coordinate user actions with the underlying services, keeping the Views independent from the implementation details of data and media handling.

### Camera

The Camera flow contains the UI and state needed to operate the capture experience. `CameraSessionManager` is responsible for the AVFoundation-based camera session, including multi-camera configuration, live preview, photo capture, and video sample-buffer capture.

The ViewModel coordinates the camera flow from the presentation layer without exposing the underlying AVFoundation implementation to the SwiftUI view.

### Feed

The Feed flow contains the UI and state needed to browse captured posts. `FeedViewModel` manages the feed state and coordinates loading posts for presentation.

The feed does not directly access local storage or media files. It works with the shared media layer to retrieve the data it needs.

### Shared Media

Media-related functionality is kept separate from the individual flows because it is used by both Camera and Feed.

`MediaManager` is responsible for local media persistence, including saving captured photos and videos, loading stored posts and media, generating thumbnails, and maintaining the local post metadata.

This keeps storage and media handling independent from the UI flows and allows the same functionality to be reused across the application.

### Post

`Post` is the domain model representing a single capture in the application.

A post contains the information needed to describe and retrieve a capture, including its identifier, creation date, media type, paths to the back and front media assets, optional audio, and thumbnail.

Both the Camera and Feed flows work with this shared representation rather than needing to know how the underlying media is stored.

## Capture Pipeline

zweiCam supports two capture modes: **Photo** and **Video**. Both modes use the same `AVCaptureMultiCamSession`, allowing the front and back cameras to be active within a single camera session.

### Photo

A photo capture consists of two separate still images: one from the back camera and one from the front camera.

`CameraSessionManager` owns the capture process and uses a dedicated `AVCapturePhotoOutput` for each camera. When the user triggers the shutter:

1. The back-camera photo is captured immediately.
2. The pipeline waits 1.5 seconds.
3. The front-camera photo is captured.

`PhotoCaptureDelegate` bridges the AVFoundation photo-capture callbacks into Swift Concurrency, allowing `capturePhoto()` to expose an async interface without blocking the UI.

The two captured images are then used to create a single `Post`.

A composite thumbnail is also generated from the two images. The back-camera image forms the main thumbnail, while the front-camera image is rendered as a smaller picture-in-picture overlay. This keeps feed rendering lightweight while preserving the dual-camera presentation.

### Video

Video capture records the back and front cameras simultaneously as separate assets.

`CameraSessionManager` configures an `AVCaptureVideoDataOutput` for each camera. During recording, their sample buffers are forwarded to `RecordingManager`, which manages the writing of the media.

The recording produces up to three separate files:

- `back.mov` — back-camera video
- `front.mov` — front-camera video
- `audio.m4a` — microphone audio, when available

`RecordingManager` uses `AVAssetWriter` to write each stream independently. A shared recording start timestamp is used when starting the writers so that the video streams share a common timeline and can subsequently be played back together.

The first video frame from each camera is also converted to a `UIImage` and used to generate the feed thumbnail.

UIKit is used where appropriate for image processing and thumbnail composition, while AVFoundation handles camera capture, sample buffers, and media writing.

## Storage

zweiCam stores all captured media locally in the app's **Application Support** directory.

`MediaManager` is responsible for local persistence:

- `posts.json` stores the metadata for all captures.
- Each post has its own directory containing its media assets.
- Photo captures store separate back- and front-camera images.
- Video captures store separate back- and front-camera videos, with audio stored separately when available.

`MediaManager` also generates a thumbnail for each post. The thumbnail is a lightweight representation of the capture used by the feed, avoiding the need to load the full-resolution media while rendering the feed.

## Performance & Concurrency

The implementation is designed to keep camera capture and media processing off the main UI path where possible.

`CameraViewModel` is isolated to `@MainActor` for UI-facing state, while camera sample buffers are delivered through dedicated serial queues for the back camera, front camera, and audio streams.

Media processing and persistence are also asynchronous. JPEG encoding is performed in a detached utility-priority task, while media files are written through the asynchronous `MediaManager` interface.

The feed uses pre-generated thumbnails rather than loading the full-resolution media for each grid item, reducing the amount of work required when rendering and scrolling through the feed.

The goal is to keep capture responsive and avoid making UI responsiveness dependent on image encoding or file I/O.

## Error Handling

The camera and media pipeline is treated as a failure-prone system, with errors handled at the relevant layer rather than allowing failures to propagate to the UI or crash the application.

Camera access and multi-camera hardware support are checked before starting the capture session. Camera and microphone permission states, including denied and restricted states, are handled explicitly.

`CameraSessionManager` observes camera-session interruptions and their recovery. If an interruption occurs while recording, the recording is stopped. When the interruption ends, the session is restarted when necessary.

Camera session configuration, capture, and media persistence use throwing APIs and are handled at the ViewModel boundary. Configuration failures are logged and the application avoids continuing with an invalid setup.

The goal is to leave the application in a recoverable state when capture or session operations fail.

## Testing Strategy

The project includes focused unit tests for logic that can be validated independently of the camera hardware and UI.

The tests currently focus on core model and feed-related behavior, where deterministic testing provides the most value without requiring a physical device.

Camera capture and AVFoundation integration are primarily validated through real-device testing, as multi-camera capture is not available in the simulator.

Additional test coverage is identified as a future improvement in the project backlog.

## Known Trade-offs

The implementation prioritizes a clear, maintainable capture pipeline and the hard requirements of the assignment over adding complexity that is not currently necessary.

- **Local JSON metadata** — post metadata is stored in `posts.json`. This keeps persistence simple and transparent for a local-only application, but a database would be more appropriate as the amount of stored data grows.

- **Application Support storage** — media is owned and managed by the application rather than being added to the user's Photos Library. This provides predictable access to the assets within the app, at the cost of not integrating with the system Photos experience.

- **Separate media assets** — each capture keeps its back and front media as independent files. This adds some storage and lifecycle complexity, but preserves the individual assets and matches the requirements of the capture pipeline.

- **Custom video writing** — video and audio are written from sample buffers using `AVAssetWriter`. This provides control over the media pipeline and timestamps, but introduces additional writer lifecycle and synchronization considerations.

- **Still-image quality** — the photo pipeline uses `AVCapturePhotoOutput` to capture still images rather than relying on preview frames. However, the assignment places a strong emphasis on delivering consistently sharp photos, including in challenging conditions. A more extensive quality strategy — such as monitoring capture conditions and handling low-light or motion-related quality issues — was not implemented within the timebox.

- **Limited resource-pressure handling** — thermal and resource-pressure recovery is not currently implemented beyond the existing session lifecycle and error handling. This would be an area to address for a production-ready camera application.

- **Real-device validation** — camera behavior is primarily validated on physical devices because multi-camera capture is not available in the simulator.

## Near Future Improvements

A few things I would take further after the initial developer-test-ready release:

- **Video recording experience** — the current implementation does not enforce the intended 30-second recording limit, so a user can currently keep recording indefinitely. This is a straightforward product constraint that should be addressed soon.

- **Cosmetics and capture feedback** — I would spend some time refining the camera experience, including deciding whether the camera screen should close after a successful capture. If it stays open, a small toast or other visual signal could make it clearer that the post was successfully captured.

- **More focused unit testing** — I would add substantially more tests around the parts of the application with the most interesting logic, particularly `RecordingManager` and `CameraSessionManager`. The goal would not be coverage for its own sake, but testing the behavior that is most important to get right.

- **Developer tools** — I would introduce a small hidden developer menu, enabled only in development and beta environments. This could include utilities such as generating 20 posts at once from a saved/template post, making it much easier to test feed behavior and other scenarios without manually creating content.