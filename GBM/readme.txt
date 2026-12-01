Game Backup Monitor v1.4.6 Readme
https://mikemaximus.github.io/gbm-web/
gamebackupmonitor@gmail.com

December 1, 2026

New in 1.4.6

General:

- Removed duplicated resources for a reduced install size
- The backup confirmation dialog now has the ability to trigger a quick restore of your latest save game backup when a session ends.
	- The confirmation dialog is now "Yes, No, Cancel", Cancel will trigger a quick restore.
	- There is an additional dialog to confirm the restore in case of misclicks.
	- Cancel does nothing if no backup exists.
- Fixed a crash that occured when a game is detected while the language is set to Japanese.

Windows:

- Updated Components
	- 7-Zip 26.02 -> 26.06
	- SQLite 3.53.3 -> 3.54.1

The entire version history of GBM releases is available at http://mikemaximus.github.io/gbm-web/versionhistory.html