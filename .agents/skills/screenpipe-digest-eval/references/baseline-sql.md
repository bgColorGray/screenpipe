# Baseline SQL

Use these queries when you need ground-truth sampling during digest evaluation.

## Basic Volume Baseline

```bash
sqlite3 ~/.screenpipe/db.sqlite "
WITH win AS (SELECT datetime('now','-24 hours') AS s)
SELECT
  (SELECT COUNT(*) FROM frames WHERE datetime(timestamp) >= (SELECT s FROM win)) AS frames,
  (SELECT COUNT(*) FROM ocr_text o JOIN frames f ON f.id=o.frame_id WHERE datetime(f.timestamp) >= (SELECT s FROM win)) AS ocr,
  (SELECT COUNT(*) FROM audio_transcriptions WHERE datetime(timestamp) >= (SELECT s FROM win)) AS audio;
"
```

## Top Apps Baseline

```bash
sqlite3 -header -column ~/.screenpipe/db.sqlite "
SELECT COALESCE(app_name,'(unknown)') AS app, COUNT(*) AS frames
FROM frames
WHERE datetime(timestamp) >= datetime('now','-24 hours')
GROUP BY app
ORDER BY frames DESC
LIMIT 10;
"
```
