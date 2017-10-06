* Procedure on adding new apps
  * The community version will load private apps automatically
  * For public apps, shall we pre-load?
  * To make new app showing up, empty history (Safari)
* Separate BWA index with BWA align
  * Avoid indexing every time
  * The index app need to save index files into a folder
  * Make it completely reproducible (so not using genome services?)
* Not combining BWA, Picard, and samtools
  * Reproducible from any steps
* Avoid using folders as input
  * Avoid guessing with file names (e.g. pair ends)
  * Unless its the index where the extensions are automatically created