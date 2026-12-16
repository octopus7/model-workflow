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

Copy the prompt in your preferred language into chat for help choosing a version.

**English**

```text
https://github.com/octopus7/model-workflow
How do I use the vertex painting workflow in this repository?
Briefly compare the versions, then ask what result I want.
Based on my answer, recommend a version and tell me which files to upload.
```

**한국어**

```text
https://github.com/octopus7/model-workflow
이 저장소의 지침에 따라 버텍스 페인트를 어떻게 하는지 알려줘.
버전별 차이를 간단히 설명하고 내가 원하는 결과를 물어봐 줘.
내 답변에 맞는 버전을 추천하고 어떤 파일을 올리면 되는지 알려줘.
```

**日本語**

```text
https://github.com/octopus7/model-workflow
このリポジトリの手順に沿って、頂点ペイントのやり方を教えてください。
各バージョンの違いを簡単に説明してから、どんな仕上がりを希望するか私に聞いてください。
私の回答に合ったバージョンを提案し、アップロードするファイルを教えてください。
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
