# DGX Spark Local Voice

A DGX Spark integration example that connects NVIDIA’s Nemotron Voice Agent Blueprint to Hermes Live Voice for local speech recognition and playback in existing Hermes chats.

**Status:** A standalone browser prototype ran the voice pipeline alongside Meta’s Muse Glimmer 1.5 30B reasoning model on one Spark. The same-chat Hermes integration is still in the design stage and has not been implemented or verified.

## Project goal

Show that one DGX Spark can run a responsive voice interface and a local reasoning model at the same time. With both running on the Spark, voice and reasoning inference stay local. Instead of streaming audio to services like [OpenAI GPT-Live](https://platform.openai.com/docs/guides/realtime) or [Google’s Gemini Live API](https://ai.google.dev/gemini-api/docs/live-api), the project uses hardware you already have to avoid metered audio tokens or drawing down a provider’s voice allowance.

The planned Hermes integration lets you speak or type in the same conversation using the chat model you selected. If you choose a hosted model, speech recognition and playback stay on the Spark, but Hermes sends the transcript and relevant chat context as it would for a typed turn. Normal hosted-model charges or limits still apply.

## What the live pipeline adds

This is still a speech-to-text → LLM → text-to-speech pipeline. Unlike a basic chained setup that waits for a completed recording, a model reply, and then playback, the live pipeline handles turn-taking while those steps are in progress:

- **Pause without giving up your turn.** Turn detection considers whether you sound finished instead of relying only on a fixed silence timeout. A brief pause to think is less likely to cut you off mid-sentence.
- **Interrupt the reply.** Start speaking while the assistant is talking to stop playback and make a correction or redirect the conversation.
- **Hear an acknowledgment sooner.** The voice layer can say “Let me check” while Hermes works. That shortens the silence before you hear something, not necessarily the wait for the final answer.

The standalone browser prototype handled mid-thought pauses and interruptions. Those behaviors still need to be verified inside an existing Hermes chat.

## How it works

| Component | Role |
| --- | --- |
| Nemotron streaming ASR | Transcribes speech on the Spark. |
| [NVIDIA Nemotron 3.5 Bolt E4B](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Bolt-E4B-4GB) | Handles brief spoken exchanges and acknowledgments, and hands substantive requests to Hermes. |
| Hermes’ selected chat model | Handles reasoning and tool use. The standalone prototype used [Meta Muse Glimmer 1.5 30B (NVFP4)](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-NVFP4) locally. |
| Magpie TTS | Reads replies aloud on the Spark. |

I chose NVIDIA’s 4-bit Bolt GGUF (`Q4_K_M`) running in `llama.cpp` to leave more of the Spark’s shared memory available for the reasoning model. Keeping the talker separate also lets you change the Hermes chat model without changing the voice stack.

I chose Meta’s Muse Glimmer 1.5 30B, released in December 2026, because its [published benchmarks](https://research.meta.ai/blog/muse-glimmer-1-5) show strong reasoning and tool-use performance, and I found its replies quick and concise in testing. That makes it a good fit for the main Hermes session, where I want useful answers without long spoken replies. The NVFP4 build also leaves room in the Spark’s shared memory for a specialist model if I need one, depending on the specialist’s size and runtime settings.

## AI assistance

I used AI to help design this integration and build the standalone prototype.

## Upstream projects

- [NVIDIA Nemotron Voice Agent Blueprint](https://github.com/NVIDIA-AI-Blueprints/nemotron-voice-agent)
- [Hermes Live Voice](https://github.com/bielcarpi/hermes-live-voice)
