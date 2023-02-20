Welcome to the Plugin.Maui.Audio wiki!

## FAQ

### How to make the audio play even though the hardware silent/mute switch is toggled?

Add this snippet before you start playing audio in your .NET MAUI app:

```csharp
#if IOS
    AVFoundation.AVAudioSession.SharedInstance().SetCategory(AVAudioSessionCategory.Playback);
#endif
```