# Illustrative mobile app — Five Minutes Together

**Idea** — A parent wants one short guided activity after school and an easy way to continue tomorrow. Lean assumes a single shared device and adult operation. Reassess before adding child identities, analytics or syncing.

## Discovery and scope

Hypothesis — time and material requirements help a parent decide whether to start. Observe consenting adults choosing and completing a sample activity without coaching. Record hesitation and wrong prerequisites. If parents cannot tell what they need, revise the preview before expanding the catalog. No interviews or results are claimed.

Vision — turn a spare moment into guided practice. The parent selects today's activity, follows short steps, marks completion and sees the next step on a learning journey. Store only activity IDs and local completion. Exclude accounts, streak pressure, profiles and sharing.

M1 — after interruption, reopening a completed activity must show one completion and the correct next activity, including offline. Allow undo. Device loss can erase progress, which needs owner acceptance.

## Original visual references

Two original text studies for comparison, with no third-party assets.

```text
A   Fold a paper boat           B   Paper and water
    5 min  /  one sheet             1  Fold a boat     Done
    [ Show steps ]                  2  Float it        Next
                                    3  Change the sail
```

A makes preparation visible before action but lacks continuity. B shows sequence but can bury today's action. Use A for entry and a compact, labeled excerpt of B after completion. These sketches establish hierarchy only. Color, type contrast and motion still need rendered evaluation.

Proposed direction — a quiet field notebook for adults. Use a large readable title, plain material list, warm paper surface and a single ink accent. Pair completion text with a mark. Let text wrap and preserve step order at large sizes. Avoid competitive rankings.

## Technical choice and validation

For a one-platform pilot compare native local storage with a shared cross-platform stack and hosted sync. Propose native controls and a local transactional store for offline writes and low operating cost. Revisit for a confirmed second platform or multi-device recovery need.

First slice — bundle one activity, persist completion atomically, reopen offline and verify undo. Next add the journey and recovery from missing content. Capture small and large device views with long titles, large type, loading, no available activity, save failure, retry and success. Check focus, narration, contrast and reduced motion. **Visual QA pending** because no build exists. Resume at parent research and platform confirmation.
