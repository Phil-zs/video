# Cheat-On-Content Workflow

## One-Line Flow

```text
pick topic -> write script -> score -> predict -> shoot -> publish -> T+3 retro -> improve rubric/patterns
```

## Common Commands

| Goal | Say |
|---|---|
| Score a draft | `打分这篇 scripts/<file>.md` |
| Create a formal prediction | `启动预测 scripts/<file>.md` |
| Mark a video as shot | `拍了 scripts/<file>.md` |
| Register publish URL | `已发布 https://...` |
| Run retro | `复盘 videos/<folder>/` |
| See current dashboard | `状态` |

## File Structure

```text
scripts/       pre-shoot drafts
predictions/   immutable prediction logs
videos/        post-shoot folders and retro reports
samples/       benchmark account samples
```

Use the same `<date>_<id>_<short>` naming family across `scripts/`, `predictions/`, and `videos/` when possible.

## Rules

1. Prediction happens before seeing performance data.
2. Prediction sections are locked by hook after creation.
3. Retro appends evidence after publish; it does not rewrite the prediction.
4. Rubric changes require evidence, not vibes.

## Bilibili Adapter Note

You selected `bilibili-stat`. It uses public Bilibili endpoints and does not require login, but this machine currently needs a working Python install plus `httpx` before the adapter can run.
