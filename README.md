# Play The Space · You never go alone

> *Somebody once took you to your first concert. This is a song that only plays when you're not alone.*

**You never go alone** is an interactive installation where your presence drives light and music. A depth sensor reads who is in the room and how close they stand. The projections on the wall and the floor react to them, and those visuals shape the music.

- **Alone**, you hear a quiet song that feels unfinished.
- **Together**, the song becomes whole.
- **Everyone** who steps in adds a layer. Nobody has to perform. Just being there matters.

It grew out of my first concert with my dad. It wasn't about the band. It was about standing next to someone I care about and feeling the same thing at the same moment.

**Research question:** *How can a space that responds to your presence make you feel close to the people you care about, included, and that your being there matters?*

📓 **Follow the process on the dev diary:** [gagatkaa.github.io/passion-project-blog](https://gagatkaa.github.io/passion-project-blog/)

This is my passion project at [Devine](https://www.devine.be), by Agata.

---

## How it works

```
Kinect v2 depth sensor  →  TouchDesigner  →  projection on wall + floor
                                  │
                                  └── MIDI ──→  Ableton Live  →  speakers
```

1. **Sensing.** The Kinect counts the people in the space and measures how close they stand to each other.
2. **Visuals.** TouchDesigner turns that into light: glowing floor rings around each person and flowing light on the wall. Alone looks quiet; together looks full.
3. **Music.** The visual state is sent over MIDI to Ableton Live, which plays a song made of five looping layers.

| People in the room | What you hear |
| --- | --- |
| 1 | Room tone, a quiet unfinished song |
| 2 | + melody |
| 3 | + harmony |
| 4 | + pulse |
| 5+ | + swell, the full song |

Closeness makes the sound **warmer**. Movement makes it **brighter**.

## Built with

| Part | Tools |
| --- | --- |
| Sensing | Kinect v2 + Windows adapter, Kinect SDK 2.0 |
| Logic + visuals | TouchDesigner, GLSL shaders |
| Projection | Projector + mapping on wall and floor |
| Sound | Ableton Live, loopMIDI |

## Branches

| Branch | What lives there |
| --- | --- |
| `main` | The stable version I show. Only updated through pull requests. |
| `design` | Visuals, shaders, styleboard, projection mapping and the space layout. |
| `dev` | Kinect sensing, TouchDesigner logic, Ableton sound and the MIDI link. |

Short-lived branches like `design/floor-rings` or `dev/people-count` merge into `design` or `dev`, and everything merges into `main` at the end of each sprint.

## Planning

The work is split into one-week sprints. Each sprint is a [milestone](https://github.com/gagatkaa/play-the-space/milestones) with its own [issues](https://github.com/gagatkaa/play-the-space/issues).

| Sprint | Dates | Focus |
| --- | --- | --- |
| S1 Sensing | 9–15 Dec | Kinect in TouchDesigner, people count, closeness |
| S2 Sound | 16–22 Dec | 3 themes, 5 looping stems, TouchDesigner → Ableton over MIDI |
| Buffer | 23 Dec–4 Jan | Catch up, blog posts |
| S3 Full loop | 5–11 Jan | Presence → visuals → music, floor rings shader |
| S4 Space + test 1 | 12–18 Jan | Projection mapping, uni room, first user test |
| S5 Iterate + test 2 | 19–25 Jan | Fixes, alone/together transitions, second user test |
| S6 Ready | 26 Jan–7 Feb | Showcase video, slides, clean-up, final presentation |

## Run it

*Coming soon.* Setup steps for the Kinect, TouchDesigner and Ableton will be added here during the sprints.

## Links

- 📓 [Dev diary](https://gagatkaa.github.io/passion-project-blog/): an entry for every working day
- 🔬 [Research](https://gagatkaa.github.io/passion-project-blog/research/): customer, project statement and work plan
- 📚 [References](https://gagatkaa.github.io/passion-project-blog/references/): artists and sources that inspired me
