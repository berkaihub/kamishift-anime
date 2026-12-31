<div align="center">

# 🎬 Kamishift-Anime

**Turn your reference images and videos into your own anime scene.**

A skill for Claude and other AIs that reads an art style and writes scene prompts for Higgsfield Anime Studio.

<img src="example/preview.gif" alt="Animated preview: a girl opens a door in a flooded ruin and finds the same hall on fire" width="720">

</div>

---

## ✨ What it does

Many anime prompts start with "make it look like this" and end up generic. Kamishift-Anime first **looks** at your references, describes what makes the style, and lets you correct it before any prompt is written.

- 🖼️ Works with images or videos (or screenshots of videos)
- 🎨 Describes lines, shading, backgrounds, light, colors, camera and mood
- ✅ You approve or change the style
- 📝 Writes a free paragraph or a timed shot list, whatever fits the scene
- 🔁 Change one detail and keep the rest
- 💬 Replies in your language

## 🔄 How it works

```mermaid
flowchart LR
    A[📥 References] --> B[🎨 Style description]
    B --> C{Fits?}
    C -- No --> B
    C -- Yes --> D[💡 Your topic]
    D --> E[📝 Master prompt]
    E --> F[🎬 Scene]
    F -- Refine --> E
```

These steps are a guide, not a form. If you want a prompt right away, you get one.

## 🚀 Getting started

**With Claude**

1. Open [SKILL.md](SKILL.md) and copy its content
2. Save it as your own skill
3. Attach your references and say what you want

**With other AIs**

Paste the text of [SKILL.md](SKILL.md) at the start of your chat, then add your references.

**Example requests**

```text
Here are two images. Describe the style, then make a scene at a train station at night.
```

```text
Same style, same girl, but now it is winter.
```

## 🚪 Example: The Door in the Ruin

A girl walks through a green, flooded glass hall and finds a single door. Behind it, the same place is burning.

| 1. The flooded hall | 2. Steps in the water |
|:---:|:---:|
| <img src="example/screenshots/01-hall.jpg" alt="Wide shot of the flooded glass hall" width="400"> | <img src="example/screenshots/02-steps.jpg" alt="Boots stepping through shallow water" width="400"> |
| **3. The door** | **4. The handle** |
| <img src="example/screenshots/03-door.jpg" alt="A wooden door standing in the water" width="400"> | <img src="example/screenshots/04-handle.jpg" alt="A hand reaching for the brass ring" width="400"> |
| **5. The other side** | **6. Two worlds** |
| <img src="example/screenshots/05-fire.jpg" alt="The same hall in flames" width="400"> | <img src="example/screenshots/06-finale.jpg" alt="The girl in front of the open burning door" width="400"> |

📄 [Read the prompt](example/prompt.md) (adjusted to match the final video)  
▶️ [Watch the video](example/example.mp4) (20 s, 16:9, 480p draft, Higgsfield Anime Studio)

## 👭 Variation: The Sisters on the Slope

Same skill, completely different look: a night scene with hard cel shading and a red glow. A younger sister tries to get past, the older one holds her back. What happened behind her is never shown.

<div align="center">
<img src="example/sisters/preview.gif" alt="Animated preview: an older sister holds back her younger sister on a slope at night" width="720">
</div>

| 1. Running | 2. Stop! |
|:---:|:---:|
| <img src="example/sisters/screenshots/01-run.jpg" alt="The younger sister runs with her hand reaching out" width="400"> | <img src="example/sisters/screenshots/02-stop.jpg" alt="The older sister holds out her open hand" width="400"> |
| **3. Caught** | **4. Struggle** |
| <img src="example/sisters/screenshots/03-catch.jpg" alt="The sisters collide on the slope" width="400"> | <img src="example/sisters/screenshots/04-struggle.jpg" alt="The older sister in tears while holding her sister" width="400"> |
| **5. The reflection** | **6. Don't look** |
| <img src="example/sisters/screenshots/05-eye.jpg" alt="Close-up of an eye with a tear" width="400"> | <img src="example/sisters/screenshots/06-shield.jpg" alt="A hand covers the younger sister's eyes" width="400"> |

📄 [Read the prompt](example/sisters/prompt.md)  
▶️ [Watch the video](example/sisters/sisters.mp4) (19 s, 16:9, 480p draft, Higgsfield Anime Studio Video)

## 🧰 Prompt toolbox

| Tool | What it is for |
|---|---|
| Style paragraph | Reuse the same look in new scenes |
| Fixed character and place description | Keep them consistent across shots |
| Shot sizes, camera moves, timings | Precise control |
| Peak, twist or quiet final image | Give the scene a point |
| Same place, changed state | World changes like the example |
| Sound, dialogue, exclusions | When they matter |

## 📌 Good to know

- The skill only describes what it has actually seen.
- With known works it borrows the drawing technique and invents new characters and key motifs.
- Generating videos on Higgsfield costs credits. The skill states the price first and waits for your yes.
- Results can differ from the prompt, so a cheap draft first is worth it.

## 📁 Files

```text
├── SKILL.md            the skill
├── README.md
└── example/
    ├── prompt.md       master prompt of the example
    ├── example.mp4     the video
    ├── preview.gif     animated preview
    ├── screenshots/    stills from the video
    └── sisters/        second example: prompt, video, preview, screenshots
```
