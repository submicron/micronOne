Tips for OpenHAB-specific assets

Keep config snippets small and include a tested full-file under 05-assets/config/.

Name items/pages with the episode slug so people can grep: chartpages_chart, chartpages_persistence etc.

Add a short How to test section in episode-readme.md with exact commands and screenshots.

Version control & backups

Store editable configs and test scripts in a Git repo under Configs/ — tag releases per episode (e.g., ep-01-v1).

Back up final exported assets weekly or after every publish to an offsite backup (S3, Dropbox, Google Drive Archive folder).

Keep at least 2 versions of final video: v1 and master-highquality.

Quick automation ideas (later)

A simple script to populate metadata.json from a form (Google Form → Drive → metadata).

A GitHub Actions workflow to validate config files (linting) and commit to Configs/.

Auto-generate SRT from final narration via speech-to-text and place it to 04-subtitles/.