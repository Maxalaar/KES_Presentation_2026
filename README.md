# KES Presentation 2026

Beamer presentation: *Clustering Agent Representation for Explaining Reinforcement
Learning Policies*.

## Build

```bash
latexmk -lualatex -shell-escape kes_presentation_2026.tex
```

## View with videos (Linux)

The `space_invaders` and `mario_bros` frames embed videos via `\movie`
(`multimedia` package). Standard PDF viewers only show the thumbnail. Use pdfpc:

```bash
pdfpc kes_presentation_2026.pdf
```

Keep the `videos/` folder next to the PDF (the videos are referenced, not embedded).
If pdfpc shows a black frame, install the GStreamer codecs:

```bash
sudo apt install gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-libav
```
