1. SAM Defender 'engine anomaly' - loading new register values while Sync is enabled.  Details in thread here: https://www.worldofsam.org/forum/2018-08-09/1082
   * NEED TEST CASE SCRIPT FOR SIMCOUPE

2. Fred 59 - "SPACE DEMO" - spacebar triggers an audio sample, this uses an uncommon approach involving toggling the Sync bit, which requires an accurate emulation
   * NEED TEST CASE SCRIPT FOR SIMCOUPE

3. Bug report in sync/amplitude behaviour reported by Anton Javorcek which gave rise to commit 63f9ce60 - does anyone have details/repro?  It's likely that the current 'fix' for #3 broke the behaviour for #2, and #2 is clearly testable, and has been re-fixed, so it's hard to know if #3 is fixed or broken..?
   * NEED TEST CASE SCRIPT FOR SIMCOUPE

