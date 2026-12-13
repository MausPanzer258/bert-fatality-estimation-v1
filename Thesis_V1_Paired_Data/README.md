# Local inputs (not distributed)

The experiment notebooks require the exact original local `paired_no_note.csv` and `paired_note_enhanced.csv` used for the ten completed runs, in this directory. They are intentionally absent. Do not substitute a newer ACLED export or a stricter cleaning variant and claim identical reproduction. Do not commit these files, row-level predictions, trained checkpoints, or embedding caches.

The included split assignment contains row positions and partition names only, with no event identifiers, features, notes or target labels. The original row order is essential. It was extracted unchanged from the archived preflight package.

Split assignment SHA-256: `0582473b5f0835d443a8bffc4950edc77aab17d651c9c44c62decf845dfb820d`

Base columns: `event_date`, `event_type`, `sub_event_type`, `actor1`, `actor2`, `fatalities`, `latitude`, `longitude`. The note-enhanced input adds `notes_cleaned_final`.

Source: Armed Conflict Location & Event Data (ACLED), https://acleddata.com/. Access and use are subject to applicable license terms and permissions. Verify authorization before sharing data, reproducing model training, or releasing derived artifacts.
