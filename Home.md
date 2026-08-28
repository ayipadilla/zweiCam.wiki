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