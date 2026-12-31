---
title: Integration guide
description: Keep each product responsibility behind a small, explicit interface.
group: Start here
order: 2
---

Build around the feature’s input and result. Your application owns the user’s state and permissions; the model maps language into the result your feature accepts.

## Choose the interface

| Feature | Interface | Application responsibility |
| --- | --- | --- |
| Extract fields | MagicBox `onExtract` | Supply extraction and consume spans |
| Review an action | Command `onRequest` and `onExecute` | Resolve proposals and execute an approved action |
| Run a model | Runtime browser bindings or native CLI | Load assets, supply prompts, and consume output |

Keep the adapter that translates model output into product data in your application. That gives the UI a small interface and keeps model configuration in one place.

## Run inference locally

Serve the JavaScript, WASM, tokenizer, configuration, and weights from locations your application controls. Load the runtime inside a Worker when integrating browser inference.

The [browser runtime guide](/runtime-browser/) covers asset loading. [Telemetry configuration](/runtime-telemetry/) controls operational reporting separately from model inputs.

## Enforce supported actions

Treat a model result as a proposed input. Validate the action name and parameters against the feature’s schema. Check the current user’s permissions in application code when the action executes.

For a Command integration, show the selected proposal for approval and route execution through the same authorization checks as the rest of your product. WebMCP can expose the supported action interface while those checks stay in the application.

## Handle spoken requests

A full duplex voice interface keeps listening while it speaks. If someone pauses after “What’s 15% of 80?” and adds “actually, of 90,” keep sending the audio to the speech model. Minifield Voice Agent discards the unfinished reply and uses the correction.

After the initial greeting, `Ready` and `Ready · working` mean the user needs to tap or say the wake phrase. `Listening for follow-up` means they can speak again without either step, even after a long pause. `Dismiss` returns to wake monitoring.

When someone interrupts or dismisses a reply, Muse drops the words still waiting to play. It fades the last sound over 4 ms to soften the cut. The next reply can start during that fade.

Give users a separate microphone button. Muting stops capture, drops queued audio and disconnects. Keep the microphone off across restarts until the user taps to unmute. Reconnecting starts a fresh session and still requires a wake phrase or a separate wake gesture.

Apply echo cancellation once. If the device already removes speaker audio from the microphone signal, pass that clean signal through the sample rate converter without filtering it a second time. Check that someone can interrupt a reply and that the first syllable of their next request comes through.

Keep the microphone open as the speaker finishes. The live agent waits for 3 consecutive 32 ms frames of activity to start a new turn and includes the preceding audio so it can hear the first syllable.

The last audio packet can arrive before the speaker finishes playing it. Set `conversation.playback_tail_ms` to cover that delay and the return through the microphone. The live default is 450 ms. During this interval, the turn detector can still recognize an interruption. When the interval ends, the agent drops any overlap the detector hasn’t accepted, so it won’t carry into the next request.

For “What time is it?”, the model already has the local date and time in its system message. The agent refreshes them at the start of each spoken turn. Set `inference.live.time_zone` to an IANA name such as `America/Toronto`. The default is `UTC`. You don’t need to grant access to a clock tool.

At an early pause, the model can propose up to 5 tool calls with their arguments filled in. The d1 classifier compares them with the audio and recent conversation. It can select 1 lookup, suggest delegation to a worker or choose no action.

For a lookup, the speech model starts preparing its answer when the result arrives. Your application can allow a local, read-only tool such as a calculator to run during the pause. Choose only tools that are safe to run even if the speaker changes their mind. Other lookups and worker dispatch wait for confirmation.

When no lookup is needed, the model can prepare speech during the pause. The agent starts playback only after the detector confirms the turn and the reply has audible content. It skips leading silence and keeps pauses within the reply. Optional transcripts go to the archive and never hold up speech.

If no work has started, d1 can check the assistant’s last reply for a promise to follow up. It uses the text the speech model generates alongside the audio. After the agent sends the complete reply, it can start 1 worker with the user’s existing permissions. A new request cancels a pending check.

The model is prompted to express data in everyday language, whatever format it receives. For example, when someone asks for the time, they should hear the local hour and minute rather than a full timestamp.

Your application checks the current user, the selected action and its arguments. Test the spoken reply against both the original request and the tool result. A calculator can return the right answer to the wrong question if the model misheard a number.

If a connection drops after a booking request was sent, check the original operation’s receipt before trying again.

Use an offline replay to test the conversation flow with scripted inference. For live speech, `Agent::connect` checks that the local services support the required models and that the speech session can branch after processing the audio.

## Train against the same contract

Use the same action names, parameter types, and scope rules in authored cases, model evaluation, and application integration.

Include valid requests, unsupported requests, clarification cases, and permission failures. [Prepare training data](/training-data/) with separate case families for training and holdout, then [evaluate](/training-evaluation/) task success and false rejection.

## Exchange versioned artifacts

Keep the model’s weights, tokenizer, prompt serializer, and action contract together. Record their checksums and the exact training recipe used to produce them.

The [training export guide](/training-artifacts/) describes these artifacts. Package the exported weights and tokenizer in the [runtime asset layout](/runtime-assets/), then test that exact bundle on the devices you intend to support.
