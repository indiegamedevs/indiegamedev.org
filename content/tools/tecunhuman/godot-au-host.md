---
title: "godot-au-host"
date: 2026-12-27
tool_tags: ["godot", "audio", "au", "macos", "plugins", "gdextension", "c-plus-plus", "open-source"]
external_url: "https://github.com/nonameentername/godot-au-host"
summary: "A macOS Audio Unit (AU) audio plugin backend for godot-audio-plugin-host."
image: "/images/tools/tecunhuman/au.svg"
image_alt: "Audio Units (AU) plugin format badge"
card_image_fit: "contain"
---

godot-au-host is an open-source macOS Audio Unit (AU) plugin backend for [godot-audio-plugin-host](/tools/tecunhuman/godot-audio-plugin-host/). It builds a universal (`x86_64` and `arm64`) `audio_plugin_host_au` backend library loaded at runtime on macOS, supporting `au://` component URIs, factory presets, MIDI, parameters, and isolated `.component` search paths in both Godot and the standalone CLI.

See [godot-au-host-example](https://github.com/nonameentername/godot-au-host-example) for a working Godot project using the AU backend.
