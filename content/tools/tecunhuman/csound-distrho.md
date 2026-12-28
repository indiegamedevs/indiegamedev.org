---
title: "csound-distrho"
date: 2026-12-16
tool_tags: ["audio", "csound", "plugins", "distrho", "lv2", "vst3", "clap", "au", "web-ui", "open-source"]
external_url: "https://github.com/nonameentername/csound-distrho"
summary: "Build Csound audio plugins with DISTRHO and a web interface using prebuilt templates instead of compiling native code."
image: "/images/tools/tecunhuman/csound-distrho.png"
image_alt: "CsoundDistrho audio plugin interface with a volume control and virtual keyboard"
card_image_fit: "contain"
---

csound-distrho is an open-source project for building audio plugins with Csound, DISTRHO, and a web-based user interface. Prebuilt templates for Linux, macOS, and Windows let plugin developers package their Csound instruments as LV2, VST3, CLAP, and macOS AU plugins without compiling the native plugin code themselves.

A plugin supplies a Csound `.csd` file, JSON metadata, and an HTML, CSS, and JavaScript interface. The [csound-distrho example project](https://github.com/nonameentername/csound-distrho-example) demonstrates the complete workflow with a polyphonic synthesizer, and [godot-csound-distrho](/tools/tecunhuman/godot-csound-distrho/) brings the same export pipeline directly into the Godot Editor.
