# Reps · What happens after the last set?

A lifter finishes a workout in a gym with bad reception, locks the phone and heads home. What has the app actually saved?

I designed Reps so the lifter can finish a workout without waiting for a network request. SwiftData holds the workout on the phone. Firestore syncs the history across devices, and a TypeScript function handles sharing with other lifters. Each step can succeed or fail independently.

## One tap, two writes

The Lock Screen control is a Live Activity. When its App Intent runs, the workout screen might no longer be open. I tie each set completion to a workout, a set and the version of the button the lifter saw. A late tap can’t complete the next set. If the weight changed in the app, Reps asks the lifter to review it.

I save the set locally before advancing the counter. Then I save the timing information needed to recover after a restart. Those writes can fail independently.

| What happens | What the lifter sees |
| --- | --- |
| The set fails to save | The counter stays put. Rest hasn’t started. It’s safe to retry. |
| The set saves, but the timer backup fails | The set counts. Reps asks the lifter to check the timer. |
| The same button action arrives ten seconds later | The next set stays untouched. The original rest deadline holds. |

The middle case is why the error message matters. “Try again” would ask the lifter to repeat a save that already succeeded.

## A workout can sync without becoming a post

For a strength workout, I save the completed session, new personal records and a pending sharing request in one local write. A second finish attempt leaves the original result alone.

Now suppose the lifter turns sharing off while the phone is uploading that workout.

```mermaid
sequenceDiagram
    participant Phone as Reps on iPhone
    participant History as Account history
    participant Feed as Workout feed
    Phone->>Phone: Finish workout offline
    Phone->>History: Upload when connected
    History-->>Phone: Upload succeeds
    Phone->>Phone: Recheck account and sharing preference
    alt Sharing turned off during upload
        Note over Phone,Feed: History saved. No feed post.
    else Sharing still enabled
        Phone->>Feed: Publish to the selected audience
    end
```

I recheck the account and sharing preference after the upload finishes. If the lifter turned sharing off, their history still syncs and the feed stays untouched. If sharing is still on, I use the workout’s ID as the post ID. A retry after a lost response targets the same post.

## When the first page changes during sync

Reps also syncs longer histories, including nutrition entries. Imagine uploading the first 200 records, then deleting an entry near the top of the list. Asking for the next 200 by offset skips a record that just moved onto page one.

I take a snapshot of the record IDs before the first upload and fetch up to 200 records at a time from that list. New entries wait for the next pass. If someone edits an entry during upload, the response only clears the pending change if the data still matches what went out.

The tradeoff is memory. The ID list grows with the history, but the app can load the full records in small batches.

## How I checked it

I ran 109 local Swift tests covering workout logging, recovery, personal records and sharing. Separate SwiftData checks used simulated uploads and up to 10,000 synthetic records.

One test cancels a 401-record sync after the first 200. I check the IDs on retry. All 201 remaining records have to arrive, and none of the first 200 can appear twice.

## Screenshots

A preview of Reps 1.2.2 with sample data. The same 185 lb bench press appears in the workout log and on the personal records board.

<p align="center">
  <a href="./assets/reps/iphone-workout.webp"><img src="./assets/reps/iphone-workout.webp" width="24%" alt="Logging 185 lb for six reps on the bench press, with two of four sets complete"></a>
  <a href="./assets/reps/iphone-records.webp"><img src="./assets/reps/iphone-records.webp" width="24%" alt="Personal records for bench press, incline press, barbell row and lat pulldown"></a>
  <a href="./assets/reps/iphone-home.webp"><img src="./assets/reps/iphone-home.webp" width="24%" alt="Home with a Prime score of 86 and the scheduled Push workout"></a>
  <a href="./assets/reps/iphone-training.webp"><img src="./assets/reps/iphone-training.webp" width="24%" alt="Training planner with scheduled workouts and saved templates"></a>
</p>

<p align="center">
  <a href="./assets/reps/iphone-timer.webp"><img src="./assets/reps/iphone-timer.webp" width="24%" alt="A two-minute rest timer counting down between sets"></a>
  <a href="./assets/reps/iphone-history.webp"><img src="./assets/reps/iphone-history.webp" width="24%" alt="Workout history with filters, training volume and personal records"></a>
  <a href="./assets/reps/iphone-prime.webp"><img src="./assets/reps/iphone-prime.webp" width="24%" alt="Fourteen days of Prime scores with a daily bar chart"></a>
  <a href="./assets/reps/iphone-journal.webp"><img src="./assets/reps/iphone-journal.webp" width="24%" alt="Food journal with calories, protein, carbs and fat for the day"></a>
</p>

<details>
<summary>View the iPad screenshots</summary>

Reps runs in an iPhone compatibility window on iPad.

<p align="center">
  <a href="./assets/reps/ipad-workout.webp"><img src="./assets/reps/ipad-workout.webp" width="24%" alt="Logging 185 lb for six reps on the bench press, with two of four sets complete"></a>
  <a href="./assets/reps/ipad-records.webp"><img src="./assets/reps/ipad-records.webp" width="24%" alt="Personal records for bench press, incline press, barbell row and lat pulldown"></a>
  <a href="./assets/reps/ipad-home.webp"><img src="./assets/reps/ipad-home.webp" width="24%" alt="Home with a Prime score of 86 and the scheduled Push workout"></a>
  <a href="./assets/reps/ipad-training.webp"><img src="./assets/reps/ipad-training.webp" width="24%" alt="Training planner with scheduled workouts and saved templates"></a>
</p>

<p align="center">
  <a href="./assets/reps/ipad-timer.webp"><img src="./assets/reps/ipad-timer.webp" width="24%" alt="A two-minute rest timer counting down between sets"></a>
  <a href="./assets/reps/ipad-history.webp"><img src="./assets/reps/ipad-history.webp" width="24%" alt="Workout history with filters, training volume and personal records"></a>
  <a href="./assets/reps/ipad-prime.webp"><img src="./assets/reps/ipad-prime.webp" width="24%" alt="Fourteen days of Prime scores with a daily bar chart"></a>
  <a href="./assets/reps/ipad-journal.webp"><img src="./assets/reps/ipad-journal.webp" width="24%" alt="Food journal with calories, protein, carbs and fat for the day"></a>
</p>

</details>
