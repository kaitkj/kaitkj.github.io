<div align="center">

<a href="https://kaitkj.github.io/">
  <img src="assets/images/readme-hero.jpg" alt="Hardware products with Kyler: ESP-VoCat desktop robots, the internals of the ESP32-P4-EYE camera, and an ESP32-S3-BOX-3 teardown. Click to explore the portfolio." width="100%">
</a>

# Hardware Products with Kyler

**Thoughtful hardware. From the first idea to the finished product.**

Kai Jie Tan (Kyler) · Technical Project Manager & Hardware Product Development

**[Visit my portfolio](https://kaitkj.github.io/)** &nbsp;·&nbsp; [Projects](https://kaitkj.github.io/projects/) &nbsp;·&nbsp; [Articles](https://kaitkj.github.io/articles/) &nbsp;·&nbsp; [About me](https://kaitkj.github.io/about/)

</div>

---

## Hi, I'm Kyler

I build purposeful hardware products with the user experience in mind. My work spans technical project management, industrial and mechanical design, and the collaboration it takes to get a product manufactured.

This repository is home to **[my personal portfolio website](https://kaitkj.github.io/)**. It documents my hardware product development journey through project case studies, design explorations, and writing about what I learn along the way. If you're curious about AI-enabled IoT hardware—or the decisions behind how a product looks, feels, and works—start with the stories below.

## Explore the work

| Project | The story behind it |
| --- | --- |
| **[ESP32-P4-EYE](https://kaitkj.github.io/projects/ESP32-P4-EYE/)** | Building an AI vision development kit around an approachable camera design, with usability and engineering trade-offs in every square millimetre. |
| **[ESP-VoCat](https://kaitkj.github.io/projects/ESP-VoCat/)** | How a microphone-spacing constraint became the defining cat ears of an AI desktop robot. |
| **[ESP32-S3-BOX-3](https://kaitkj.github.io/projects/ESP32-S3-BOX-3/)** | Taking an open-source AIoT development kit from requirements through design, tooling, and launch—including its accessory ecosystem. |
| **[What if Dyson made a men's shaver?](https://kaitkj.github.io/projects/Concept_Showcase-Shaver/)** | An independent concept study exploring product strategy and industrial design, from sketches to CAD, a physical prototype, and renders. |

**[Browse all project case studies](https://kaitkj.github.io/projects/)**

## Beyond the hardware

I also write about the people, ideas, and experiences that shape how I build products.

- **[Building Great Products Starts with Understanding People](https://kaitkj.github.io/articles/2026-07_flights/)** — Reflections on collaboration and the human side of hardware development.
- **[The Next Smart Home Experience lies in AR](https://kaitkj.github.io/articles/2025-06_AR-smarthome/)** — Exploring how augmented reality could change the way we interact with smart home devices.

[Read all articles](https://kaitkj.github.io/articles/)

## Let's connect

Interested in hardware product development, design, or working together? Find out more **[about me](https://kaitkj.github.io/about/)**, connect on **[LinkedIn](https://www.linkedin.com/in/kaitkj/)**, or **[send me an email](mailto:kai.tkj@outlook.sg)**.

---

<details>
<summary><strong>Behind the site · development and content</strong></summary>

### Built with Jekyll, hosted on GitHub Pages

This repository contains the portfolio website, rather than the firmware or hardware design files for every featured product. Individual case studies link to further resources where available.

To run the site locally, install Ruby and Bundler, then run:

```bash
git clone https://github.com/kaitkj/kaitkj.github.io.git
cd kaitkj.github.io
bundle install
bundle exec jekyll serve
```

Open [localhost:4000](http://localhost:4000).

### Where content lives

| Location | Content |
| --- | --- |
| `_projects/` | Project case studies |
| `_articles/` | Articles and reflections |
| `assets/images/` | Portfolio photography, renders, and the README banner |
| `_data/navigation.yml` | Website navigation |
| `_config.yml` | Site settings and collection configuration |

To add a project or article, copy an existing file in the corresponding collection and update its front matter and content. To add a navigation tab, update `_data/navigation.yml` and create the matching page.

GitHub Pages rebuilds the site when changes are pushed to `main`.

The banner uses existing portfolio images: [ESP-VoCat](assets/images/projects/esp-vocat-cover.jpg), [ESP32-P4-EYE](assets/images/projects/esp32-p4-eye-1.jpg), and [ESP32-S3-BOX-3](assets/images/projects/esp32-s3-box-3-2.jpg). The original images are unchanged.

</details>
