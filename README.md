# FOSS TKMCE — Weekly Content Bank

A central repository for curating, organizing, and sharing weekly open-source content for **FOSS TKMCE**.

Each topic is structured to be **format-agnostic** so the media, design, and web teams can easily turn any entry into:
- **Reels / Shorts** (30–60 second tech/FOSS videos)
- **"Did You Know?" Carousels** (TinkerHub / GDG-style image posts)
- **Text Posts / Threads** (LinkedIn, Instagram captions, X/Twitter, WhatsApp community updates)

---

## Repository Structure

```text
foss-tkmce-content/
├── README.md                  # Overview and workflow
├── CONTENT_TRACKER.md         # Master list of weekly topics and production status
├── templates/
│   └── weekly-topic.md        # Template for adding new weekly topics
└── content/
    ├── week-01-git-linux-story.md
    ├── week-02-coolify-self-hosting.md
    ├── week-03-ollama-local-llms.md
    └── week-04-immich-google-photos.md
```

---

## Weekly Workflow

1. **Curate:** Add a new topic under `content/` using `templates/weekly-topic.md`.
2. **Track:** Register it in `CONTENT_TRACKER.md` with status `Ready for Review`.
3. **Review & Pick:** Team leads / presenters / designers pick an approved topic for the week.
4. **Produce:** Turn the same topic into a Reel, Carousel, or Text post—and update the status to `Published`.
