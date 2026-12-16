---
"opencode-adaptive-thinking": minor
---

Two options that bias or pin reasoning effort without changing what the model is asked.

`levelShift` is a signed integer, default `0`, that moves the level chosen by the classifier, and the level passed to the reasoning-effort tool, that many steps along the model's catalog variant order. The shift clamps at both ends, so a choice already at the highest or lowest level keeps that level, and it is not applied to a level resolved from session history or the agent config, so a level the plugin already applied is never shifted twice. The tool reply names both the applied level and the original when they differ.

`classifier.level` is an optional string that pins the reasoning effort of the classifier's own request, independent of the level it chooses. A pin the classifier's model does not advertise is dropped with a warning instead of being sent, so a stale pin cannot fail every classification.