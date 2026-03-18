# Motion Elements Glossary

Motion design brings static visuals to life through movement, timing, and transformation. These are the core building blocks of motion — essential vocabulary for animators, motion designers, and anyone working with video, interactive media, or broadcast design.

---

## Time and Timing

**Duration**
The length of time an animation or motion sequence takes to complete. Measured in seconds or frames.

**Frame**
A single still image in a sequence of images that creates the illusion of motion when played in succession.

**Frame Rate (FPS — Frames Per Second)**
The number of frames displayed per second. Common frame rates:
- 24 fps — Cinematic (film)
- 25 fps — European broadcast (PAL)
- 29.97 / 30 fps — American broadcast (NTSC)
- 60 fps — Smooth motion, gaming, high-speed playback
- 120+ fps — High-speed / slow motion capture

**Timecode**
A numerical address for each frame of video, expressed as Hours:Minutes:Seconds:Frames (e.g., 00:01:23:12).

**Timeline**
The visual workspace in a motion software where keyframes, layers, and sequences are arranged in time.

**Hold**
A static pause in animation — no movement occurs for a defined duration.

**Loop**
An animation that repeats seamlessly from end back to beginning.

**Stagger**
Offsetting the timing of multiple elements so they animate in sequence rather than all at once. Creates elegance and rhythm.

---

## Keyframes and Interpolation

**Keyframe**
A defined point in time where a property (position, scale, opacity, color, etc.) has a specific value. The computer interpolates values between keyframes to create smooth motion.

**Interpolation**
The automatic calculation of values between two keyframes to generate the frames in between. Types include linear, bezier, and hold interpolation.

**Linear Interpolation**
Motion at a constant speed between keyframes. Feels mechanical and robotic — rarely used for natural-feeling animation.

**Bezier Interpolation**
Motion with variable speed controlled by curve handles. Allows ease in and ease out — the foundation of natural motion.

**Hold Keyframe**
No interpolation — the value instantly jumps from one state to another with no transition.

**Graph Editor**
A tool in motion software that shows the interpolation curves between keyframes, allowing precise control over speed and flow.

---

## Easing

**Easing**
The acceleration and deceleration of motion between keyframes. Easing makes animation feel natural and physical, as objects in the real world rarely move at constant speed.

**Ease In**
Motion that starts slowly and accelerates. An object building speed before reaching full velocity.

**Ease Out**
Motion that decelerates toward the end. An object slowing down before coming to rest.

**Ease In/Out (Ease Both)**
Motion that starts slowly, reaches peak speed in the middle, and decelerates to a stop. The most natural-feeling motion.

**Linear (No Easing)**
Motion at constant speed. Feels mechanical or robotic.

**Custom Easing**
Manually shaped easing curves that go beyond standard presets — used to create unique, branded motion signatures.

**Spring**
An easing type that overshoots the end value and bounces back, simulating a physical spring. Creates playful, energetic motion.

**Bounce**
An easing type where the object bounces at the end of its motion, simulating impact with a surface.

---

## Animation Properties

**Position**
The X, Y (and Z in 3D) coordinates of an element. Animating position creates movement across the screen.

**Scale**
The size of an element. Animating scale creates growth, shrinkage, or zoom effects.

**Rotation**
The angle of an element around a pivot point. Animating rotation creates spinning, tilting, or turning.

**Opacity**
The transparency of an element, ranging from 0% (invisible) to 100% (fully visible). Animating opacity creates fades.

**Anchor Point**
The point around which transformations (scale, rotation) occur. Moving the anchor point changes how an element rotates or scales.

**Path Animation**
Animation where an element moves along a defined curved or straight path.

---

## Motion Principles

**Squash and Stretch**
Deforming an object as it moves to convey weight, flexibility, and energy. A ball flattens (squash) on impact and elongates (stretch) in flight.

**Anticipation**
A small preparatory motion opposite to the main action — pulling back before throwing forward. Signals what's about to happen and adds believability.

**Follow Through**
Parts of an object continue moving after the main action stops, simulating inertia. Hair swinging after a head stops turning.

**Overlapping Action**
Different parts of an object or scene move at different rates, creating naturalistic complexity. Not everything stops at the same time.

**Secondary Motion**
Motion that results from or accompanies the primary action — a character's coat tails swinging as they walk.

**Arcs**
Natural movement follows curved paths (arcs), not straight lines. Animate along arcs for more organic, lifelike motion.

**Slow In / Slow Out**
More frames at the beginning and end of a motion, fewer in the middle — creating the natural acceleration and deceleration of physical objects. Same as Ease In/Out.

**Exaggeration**
Amplifying motion, expressions, or transformations beyond realism to convey energy, emotion, or humor.

**Weight**
The sense that an animated object has mass. Achieved through timing, easing, squash/stretch, and secondary motion.

---

## Transitions

**Transition**
A visual change between two scenes, states, or pieces of content.

**Cut**
An instant switch from one shot or state to another — no transition effect.

**Dissolve**
A gradual fade where one scene fades out as another fades in simultaneously.

**Fade In / Fade Out**
An element or scene gradually appears (fade in) or disappears (fade out) from/to black or transparency.

**Wipe**
A transition where a new scene reveals itself by sweeping across the screen in a specific direction.

**Morph**
A transition where one shape or image smoothly transforms into another.

**Match Cut**
A cut between two scenes where visual elements (shape, movement, composition) are deliberately similar, creating a smooth visual connection.

---

## Layers and Compositing

**Layer**
A discrete level in a composition stack. Elements on higher layers appear in front of elements on lower layers.

**Compositing**
The process of combining multiple visual elements — video footage, graphics, text, effects — into a single, unified image.

**Blend Mode**
How a layer interacts with layers beneath it. Common blend modes include Multiply, Screen, Overlay, and Add.

**Mask**
A shape that hides or reveals parts of a layer. Only the area inside the mask is visible.

**Clipping Mask**
A mask created by a layer directly below — the lower layer's shape defines what is visible in the upper layer.

**Alpha Channel**
The transparency information in an image. An alpha channel stores which areas are opaque and which are transparent.

**Green Screen / Chroma Key**
A technique where a solid-colored background (usually green or blue) is removed in post-production and replaced with another image.

---

## Camera

**Camera (Virtual)**
In 3D and compositing software, a virtual camera defines the viewer's point of view, field of view, focal length, and position.

**Dolly**
Moving the camera closer to or farther from the subject along the Z-axis.

**Pan**
Rotating the camera left or right on its vertical axis — like turning your head.

**Tilt**
Rotating the camera up or down on its horizontal axis.

**Push In / Pull Out**
Moving the camera closer to (push in) or farther from (pull out) the subject.

**Zoom**
Changing the focal length of the camera lens to appear closer or farther — distinct from physically moving the camera.

**Dolly Zoom (Hitchcock Zoom)**
Simultaneously zooming and moving the camera in opposite directions — creating a dramatic, disorienting effect.

**Depth of Field**
The range of distances from the camera that appear in sharp focus. Shallow depth of field blurs background/foreground; deep depth of field keeps everything sharp.

---

## Video and Render

**Render**
The process of generating the final output image or video frames from a composition or 3D scene.

**Export**
Saving a finished animation or video file in a specific format (MP4, MOV, GIF, etc.).

**Codec**
The algorithm used to compress and decompress video data. Common codecs: H.264, H.265, ProRes, DNxHD.

**Bitrate**
The amount of data processed per second in a video file. Higher bitrate = higher quality but larger file size.

**Aspect Ratio**
The proportional relationship between width and height of a video frame. Common ratios: 16:9 (widescreen), 1:1 (square), 9:16 (vertical/mobile), 4:3 (classic TV).

**Resolution**
The dimensions of a video frame in pixels. Common resolutions:
- HD: 1280×720
- Full HD: 1920×1080
- 2K: 2048×1080
- 4K UHD: 3840×2160

**Pre-render / Proxy**
A lower-quality stand-in for high-resolution footage, used during editing to maintain playback speed.
