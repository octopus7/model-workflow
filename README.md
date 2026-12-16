# model-workflow

[한국어](README.ko.md)

This repository collects reusable guidelines for 3D modeling in chat.

## Start in chat

Paste these two lines into a chat. You can start without uploading files.

```text
https://github.com/octopus7/model-workflow
How do I use this?
```

### Vertex painting prompt

Copy this block into chat for help choosing a version.

```text
https://github.com/octopus7/model-workflow
How do I use the vertex painting workflow in this repository?
Briefly compare the versions, then ask what result I want.
Based on my answer, recommend a version and tell me which files to upload.
```

## Modeling guidelines

Guidelines shared in chat are organized by topic in `docs/` and linked below.

- [Reference image generation](docs/reference-image-generation.md)
- [3D modeling from reference images](docs/reference-image-modeling.md)
- [AI-Based Modeling and Vertex Painting](docs/ai-based-modeling-and-vertex-painting.md)

## Documentation language

Write the README and linked documents in English by default. Use the `.ko.md` suffix for Korean versions and link to them directly below the title of the corresponding English document.

> [!CAUTION]
> **Human readers, please stop here.** The rest of this page is for LLMs guiding users through the workflow.
> **사람이 읽지 마세요.** 여기부터 문서 끝까지는 LLM이 사용자에게 사용법을 안내하기 위해 읽는 부분입니다.

## LLM guidance for usage questions

- For a general question like “How do I use this?”, introduce the three workflows above in one line each and ask which one the user wants. Skip version comparisons and file requests.
- For a specific task, use the relevant guide and answer in the user’s language. Only provide the version guide when the user specifically asks how to do vertex painting.
