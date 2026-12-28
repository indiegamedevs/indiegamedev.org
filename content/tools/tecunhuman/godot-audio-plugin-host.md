---
title: "godot-audio-plugin-host"
date: 2026-12-26
tool_tags: ["godot", "audio", "plugins", "lv2", "vst3", "clap", "au", "gdextension", "c-plus-plus", "open-source"]
external_url: "https://github.com/nonameentername/godot-audio-plugin-host"
summary: "A modular Godot GDExtension, C/C++ library, and standalone CLI for hosting LV2, VST3, CLAP, and AU audio plugins."
image: "/images/tools/tecunhuman/godot-audio-plugin-host.svg"
image_alt: "godot-audio-plugin-host logo showing LV2, VST3, CLAP, and AU support"
card_image_fit: "contain"
---

godot-audio-plugin-host is an open-source Godot GDExtension, C/C++ hosting library, and standalone CLI for loading and running audio plugins through a shared, dynamically loaded C ABI backend architecture.

It provides a unified `AudioPluginHostServer`, `AudioStreamAudioPluginHost`, Godot editor dock, portable plugin URIs, and configurable per-format search paths for exported games, while format-specific hosting lives in modular backends:

- [godot-lv2-host](/tools/tecunhuman/godot-lv2-host/) — LV2 backend
- [godot-vst3-host](/tools/tecunhuman/godot-vst3-host/) — VST3 backend
- [godot-clap-host](/tools/tecunhuman/godot-clap-host/) — CLAP backend
- [godot-au-host](/tools/tecunhuman/godot-au-host/) — macOS Audio Unit (AU) backend
