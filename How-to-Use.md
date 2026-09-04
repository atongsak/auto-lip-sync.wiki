## Contents
1. [Prepare a Pose-Based Rig](https://github.com/atongsak/auto-lip-sync/wiki/How-to-Use#prepare-a-pose-based-rig)
    1. [Understanding Pose Assets](https://github.com/atongsak/auto-lip-sync/wiki/How-to-Use/#understanding-pose-assets)
    2. [Creating Your Own Pose Library](https://github.com/atongsak/auto-lip-sync/wiki/How-to-Use/#creating-your-own-pose-library)
    3. [Using the Provided Test File](https://github.com/atongsak/auto-lip-sync/wiki/How-to-Use/#using-the-provided-test-file)
2. [Configure Auto Lip Sync](https://github.com/atongsak/auto-lip-sync/wiki/How-to-Use/#configure-auto-lip-sync)
    1. [Viseme Mapping](https://github.com/atongsak/auto-lip-sync/wiki/How-to-Use/#viseme-mapping)
    2. [Audio](https://github.com/atongsak/auto-lip-sync/wiki/How-to-Use/#audio)
    3. [Frame Range](https://github.com/atongsak/auto-lip-sync/wiki/How-to-Use/#frame-range)
    4. [Target Action](https://github.com/atongsak/auto-lip-sync/wiki/How-to-Use/#target-action)
    5. [Animation Settings](https://github.com/atongsak/auto-lip-sync/wiki/How-to-Use/#animation-settings)
3. [Generate Lip Sync](https://github.com/atongsak/auto-lip-sync/wiki/How-to-Use/#generate-lip-sync)
    1. [Detected Transcript](https://github.com/atongsak/auto-lip-sync/wiki/How-to-Use/#detected-transcript)
    2. [Regenerating Lip Sync](https://github.com/atongsak/auto-lip-sync/wiki/How-to-Use/#regenerating-lip-sync)
    3. [Cancelling Generation](https://github.com/atongsak/auto-lip-sync/wiki/How-to-Use/#cancelling-generation)
4. [Refine the Animation](https://github.com/atongsak/auto-lip-sync/wiki/How-to-Use/#refine-the-animation)

## Prepare a Pose-Based Rig
Once a target rig is specified in the add-on, the viseme mapping table becomes available in the Auto Lip Sync panel. The following sections explain how pose assets and visemes are used, what is required for a compatible rig, and how to use the provided test file.

### Understanding Pose Assets
When generating lip sync, Auto Lip Sync first creates a transcript of the dialogue, converts the transcript into phonemes, and maps the detected phonemes to visemes. It then uses the configured viseme-to-mouth pose mapping to apply the corresponding pose assets to the rig at appropriate points in the audio. 

In Auto Lip Sync, pose assets are used to represent the different mouth shapes (visemes) associated with speech.

<img width="350" alt="Example of mouth poses for “er,” “ee,” and “oo.”" src="images/viseme_examples.png"/>

_Example of mouth poses for “er,” “ee,” and “oo.”_

Auto Lip Sync currently supports two predefined viseme sets for English: [Microsoft’s 22-viseme set](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/how-to-speech-synthesis-viseme?tabs=visemeid&pivots=programming-language-python#map-phonemes-to-visemes) and [Meta’s 15-viseme set](https://developers.meta.com/horizon/documentation/unity/audio-ovrlipsync-viseme-reference/#animated-example). The 22-viseme set provides more mouth shape variations and can produce more detailed lip sync, while the 15-viseme set uses fewer poses and may be more practical for simpler facial rigs. 

The 15-viseme set is also compatible with the 22-viseme set: if you've already created pose assets for all 22 Microsoft visemes, you can reuse the appropriate poses for Meta’s 15-viseme set rather than creating a separate set of poses.

### Creating Your Own Pose Library
When creating mouth pose assets for a character rig, use the documentation for your selected viseme set as a reference for the mouth shapes that each pose should represent:

* [Microsoft’s 22-viseme set reference](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/how-to-speech-synthesis-viseme?tabs=visemeid&pivots=programming-language-python#map-phonemes-to-visemes)
* [Meta’s 15-viseme set reference](https://developers.meta.com/horizon/documentation/unity/audio-ovrlipsync-viseme-reference/#animated-example)

> [!NOTE] 
> It's recommended to use the same set of pose bones for each mouth pose to ensure all relevant controls receive keyframes during Auto Lip Sync generation. Otherwise, some bones may inconsistently receive keyframes, causing existing animation on those bones to persist between poses and produce unexpected results.

#### Helpful Pose Library Resources
Auto Lip Sync's animation workflow is partly inspired by Joey Carlino’s approach to lip syncing, in which pose assets are manually keyframed by ear. His videos provide a helpful introduction to this workflow, as well as character animation tips in Blender:

* [How I animate my characters - Joey Carlino](https://youtu.be/d2W5YEZVV8w?si=miKTfzDLXslETrZC)
* [Character animation for impatient people - Joey Carlino](https://youtu.be/GAIZkIfXXjQ?si=ecyUxwm2aohV9Kcj)

For a more focused introduction to Blender's Pose Library, this video is also helpful:

* [How to Use the Pose Library In Blender! - CG Essentials](https://youtu.be/3pd_ftb0z5g?si=Uhq4LGI44ugXljMV)

### Using the Provided Test File
For beta testers, I’ve provided a Blender file containing Blender Studio’s Storm rig and a preconfigured 22-viseme pose library. You can use this file to start using Auto Lip Sync without having to create your own pose library first.

The file also includes a workspace configured for the lip sync workflow, with the Action Editor, Video Sequencer, Asset Browser, Info Editor, and Properties Editor arranged for easy access.

The Video Sequencer and Action Editor are also configured to synchronize their visible ranges using **View > Sync Visible Range**. This allows you to scrub through the animation and audio together, making it easier to see which poses are being applied at each point in the dialogue.

## Configure Auto Lip Sync
In this section, we’ll configure Auto Lip Sync and prepare it to generate lip sync animation.

### Viseme Mapping
After selecting a target rig, the viseme mapping table becomes available in the Auto Lip Sync panel. Select the viseme set you want to use, then map each mouth pose asset from your character’s pose library to the corresponding sound.

A complete mapping is required for keyframe generation. Auto Lip Sync checks the mapping table for several potential issues, including missing pose assets, pose assets that do not belong to the selected character rig, and pose assets that do not contain the required bone data. 

### Audio
Add the audio file you want to process to the Video Sequence Editor. You can then select the corresponding audio channel in the Auto Lip Sync panel. Make sure the target audio channel is unmuted, as muted channels aren’t displayed in the audio channel dropdown.

The audio processed by Auto Lip Sync should contain clear English dialogue with minimal background noise for optimal results. If you don't already have an audio clip you want to animate, [AnimAudios](https://www.animaudios.com) is a great place to look.

When working with a song, it's recommended to isolate the vocals and run Auto Lip Sync on the vocal track only, while keeping the instrumental on a separate audio channel. I highly recommend using [Vocal Remover and Isolation](https://vocalremover.org) to do this.

> [!NOTE] 
> Keep in mind that WhisperX, the underlying ASR model used by Auto Lip Sync, is primarily designed for spoken dialogue rather than singing. As a result, sustained or elongated vocalizations in songs (ie: "oooh") may not be detected or keyframed accurately.

### Frame Range
In the Output Properties tab, set the frame range to cover the portion of the timeline containing your target audio. Auto Lip Sync generates keyframes within the selected frame range.

### Target Action
Under **Insert Keyframes Into** in the Auto Lip Sync panel, you can choose where to insert generated keyframes.
* **Open Action** inserts keyframes into the currently open action in the Action Editor
* **Choose Action** allows you to select a specific action using the Target Action field

### Animation Settings
The ASR Model Size determines which WhisperX model is used to transcribe the target audio. Smaller models process audio more quickly but may produce less accurate results, while larger models generally provide higher transcription quality at the cost of additional processing time. The tiny model is the fastest option, while large-v2 and turbo generally provide higher-quality results.

You can also enable **Clear Existing Keyframes** to remove existing keyframes before generating new lip sync animation. This is particularly useful when replacing an existing lip sync animation with dialogue from a different audio track.

Finally, you can specify how many frames the character's mouth should remain open between detected sounds before Auto Lip Sync inserts a closed-mouth viseme. A value of 8 frames has provided good results in testing.

## Generate Lip Sync
Once the Auto Lip Sync panel shows no configuration errors, click **Generate Keyframes** to begin generating the lip sync animation.

The progress bar displays the current processing status. The first generation will take several minutes because Auto Lip Sync needs to initialize WhisperX and its other machine learning dependencies. Subsequent generations are typically faster once these libraries have been initialized.

Once processing is complete, Auto Lip Sync generates a first-pass lip sync animation using the character’s predefined mouth poses.

### Detected Transcript
Review the transcript in the **Detected Transcript** panel to evaluate how accurately your selected ASR model interpreted the dialogue. If the transcript contains significant errors, consider using a larger ASR model and generating the animation again.

### Regenerating Lip Sync
To generate lip sync from a different dialogue track, select the new audio channel and enable **Clear Existing Keyframes**. Auto Lip Sync will remove the previously generated lip sync keyframes and create a new set of keyframes for the selected dialogue.

### Cancelling Generation
To cancel an ongoing lip sync generation process, press `ESC` or right click over the Blender window.

## Refine the Animation
Auto Lip Sync is designed to provide a strong first pass of lip sync animation that animators can refine and build upon.

A tested workflow is to push the generated lip sync action to the NLA Editor, then create additional animation layers on top of the lip sync. While Auto Lip Sync can produce accurate results, you may still want to adjust individual keyframes to better match the dialogue, timing, or performance.

This workflow reflects Auto Lip Sync's goal: to reduce the amount of manual work required to create lip sync while providing a solid first pass that can be refined to achieve the desired performance and keep the character on model.

#### Helpful NLA Editor Resources

* [Learn Blender's NLA editor in 3 minutes - TheDuckCow](https://www.youtube.com/watch?v=mfdufhaiKtI)
* [Make your animation 10x better with LAYERS - Joey Carlino](https://www.youtube.com/watch?v=Vud9Ora9IwE&pp=0gcJCR0AztywvtLA)