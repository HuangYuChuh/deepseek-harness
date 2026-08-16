# Model image capability editor

Status: Implemented

[English](2026-08-16-model-image-capability-editor.md) | [中文](2026-08-16-model-image-capability-editor.zh.md)

## Context

A hand-declared `llm-pi-ai` model defaults to text input because model-list endpoints do not report accepted modalities. The Host correctly rejects an attached image when the selected model does not declare image input, but the Models settings page exposed no way to make that declaration. Graphical application users had to leave the product and edit `settings.yaml` despite the page already owning each custom model row.

## Decision

The custom model editor exposes **Image input** under each row's **Model capabilities** disclosure. Enabling it stores `input: [text, image]`; disabling it stores `input: [text]`. The declaration remains an explicit user claim about the endpoint rather than an inferred or probed capability.

The editor preserves structurally open model rows, including fields it does not understand. Catalog-provided models continue to inherit their installed metadata unless the user replaces or overrides that catalog through the existing configuration paths.

## Consequences

Desktop and Web users can configure a third-party vision model without editing YAML. Host admission and provider dispatch continue to read the same `LlmModelInfo.inputModalities`, so the UI adds no parallel capability source and does not weaken image validation.

A false positive remains possible when a user enables image input for an endpoint that rejects images; the provider owns that failure. A false negative remains the safe default for an undescribed custom model until the user enables the capability.

## Verification

The model settings component tests cover enabling and disabling image input and assert the exact settings mutation. The GUI test lane and replayed Web application verify the assembled settings page and existing image admission behavior.
