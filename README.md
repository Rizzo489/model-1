# Model 1

Model 1 is a moment detection model (MDM). It takes a long livestream recording and picks out the moments worth clipping.

This repo holds basic facts and benchmark scores. It does not include weights, code or data. The facts and scores are for version 1.0 unless a section names another version. Version 1.0 is not a large language model.

![Model 1 benchmark: share of posted clips found](assets/model-1-benchmark.png)

*The graph shows version 1.0.*

## Why build our own model?

Why not just use GPT-6.3 Astra or Claude Opus? They are strong, and without chat both find more clips than we do today. We are building our own model for these reasons:

- **Made for one job.** General models are built to do everything. We train ours only to find moments worth clipping, and test it on clips people really posted.
- **Private.** It is being built to run on the creator's own computer, so recordings don't have to be sent to another company.
- **No fee per video.** Having Astra read our test transcripts cost about 5 cents per hour of stream. That is cheap once, but it adds up over a full library and many creators. A model that runs locally has no such fee.
- **Ours to improve.** We decide when it changes. A model from another company can change, cost more or shut down.

If you only have a few videos and don't mind uploading them, Astra or Opus is a good choice today. Our goal is to close that gap.

## Version 1.0 at a glance

| | |
|---|---|
| Task | Finding clip-worthy moments in long livestreams |
| Versions | With chat, and without chat |
| Output | A ranked list of moments |
| Trained parameters | About 23 million neural network parameters |
| Training | Supervised, on about 1,100 hours of livestreams (249 streams) |
| Starting point | Some parts build on public pretrained models |
| Status | Research model, not released |

## Version 1.0 benchmarks

### Posted clips

How many clips that people really posted does the model find? The test has 213 posted clips from 67 streamers, across 128 hours of stream. No streamer in the test was used in training. A clip counts as found when a 40-second pick covers at least 10 seconds of it.

| Model | 6 picks per hour | 12 picks per hour | 20 picks per hour |
|---|---|---|---|
| Model 1 with chat | 40.8% | 52.6% | 65.3% |
| Claude Opus 5.6 | 37.6% | 52.1% | 63.8% |
| Claude Sonnet 5.6 | 29.6% | 48.4% | 59.6% |
| Model 1, no chat | 29.1% | 40.8% | 54.0% |
| Random | 9.9% | 19.2% | 31.5% |

The Claude models read the transcript only, while Model 1 with chat also reads the chat. Opus used a more detailed prompt than Sonnet. Model 1 with chat and Opus are too close to call.

### Viewer clips

How many of the model's picks land on a moment that viewers clipped? The test has 122 streams, with 10 picks per stream. Here Claude Opus could read the chat too.

| Model | With chat | No chat |
|---|---|---|
| Claude Opus 5.6 | 44.7% | 30.0% |
| Model 1 | 37.9% | 19.8% |
| Random | 4.8% | 4.8% |

For this test, Model 1 was retrained with the same recipe so that it had not learned from any of these streams. Its no-chat version had no transcript here, while Opus did. Opus leads this test.

The two tests measure different things, so their scores can't be compared with each other. All scores are in [benchmarks/results.csv](benchmarks/results.csv).

## Why we are dropping chat

Version 1.0 scores much higher with chat, 52.6% against 40.8% at 12 picks per hour. We are still moving away from it:

- **It has to work on any video.** We want the model to handle Twitch streams, YouTube videos and raw recordings equally well, and many of those have no chat at all.
- **Chat is only useful when it is active.** On a stream with a quiet chat, there is little for the model to read.

Chat helps a lot when it is there, but we can't rely on it.

So versions 1.4 and 1.5 focus on finding clips from the recording itself. The scores are lower for now, but the model will work on far more videos.

## Progress without chat

![Model 1 progress by version](assets/model-1-progress.png)

This is a ranking test on 112 practice streams. The model sees a clipped moment and an ordinary one from the same stream, and the score is how often it ranks the clipped one first. Versions 1.1 and 1.2 were chosen using these streams, so their gains here look a little better than they are.

On the 122-stream viewer clip test, version 1.1 landed 26.9% of its picks without chat, up from 19.8%. That is a proven gain.

## Tests and results so far

![Tests and results in December](assets/tests-and-results.png)

From December 17 to 29, 2026 we ran about 670 tests, which gave about 19,000 separate scores. The count of scores after December 24 is an estimate.

## Model 1.4 (in progress)

Model 1.4 is the version after 1.3. The focus is finding clips when there is no chat to read. It is not finished, and its size and design are not shared.

On December 28, 2026 we ran a 1.4 candidate on 294 newly posted clips from 52 streamers. The clips were new to the model, but it had learned from other clips by some of the same streamers. The picks were locked before the clips were opened, and they were scored once.

| No chat | 12 picks per hour | 20 picks per hour |
|---|---|---|
| Model 1.3 (previous version) | 42.2% | 52.7% |
| Model 1.4 candidate | 43.9% | 58.8% |

The main measure, set before the test, was 12 picks per hour. The gain there is 1.7 points, which is too small to count as proven, so this candidate did not pass. The larger gain at 20 picks is a promising sign, not a proven result. These are different clips from the tests above, so the scores can't be compared with version 1.0.

## Model 1.5 (in research and training)

Model 1.5 uses an entirely new approach. Our earlier versions hit a plateau, and we are building a new system to get past it.

The infrastructure is being built now, and research, auditing and testing are ongoing, along with early training runs. We are not sharing how it works, and there are no scores yet.

It is evaluated on Benchmark V2, our new in-house test.

### What changed from Benchmark V1 to V2

| | V1 | V2 |
|---|---|---|
| Size | Separate tests, such as the 213 and 294 clip tests above | 829 posted clips across 595 hours in one benchmark |
| What it scores | Clips found at 12 picks per hour | The same score, plus how high the clips are ranked |
| Smallest gain it can reliably see | About 10 points on a 170-clip test | About 4 points |
| When a version counts as better | Judged on one score | One score must be clearly up, and neither clearly down |
| Safeguards | Rules set before each test | Every file is locked, so changed predictions are refused |

V2 keeps the V1 score unchanged, so older results still line up. Its clips come from our earlier tests, and we use it to compare versions while we build them.

## Limits

- Version 1.0 is clearly weaker without chat.
- It has only been tested on the livestreams described above.

## License

All rights reserved. You may quote the scores and share the graph with a link to this repo.
