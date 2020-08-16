1. SAM Defender 'engine anomaly' - loading new register values while Sync is enabled.  Details in thread here: https://www.worldofsam.org/forum/2018-08-09/1082
   * NEED TEST CASE SCRIPT FOR SIMCOUPE

2. Fred 59 - "SPACE DEMO" - spacebar triggers an audio sample, this uses an uncommon approach involving toggling the Sync bit, which requires an accurate emulation
   * NEED TEST CASE SCRIPT FOR SIMCOUPE

3. Bug report in sync/amplitude behaviour reported by Anton Javorcek - see thread https://www.facebook.com/groups/20486797963/?post_id=10157255453867964 - which gave rise to commit 63f9ce60 .  The fix for this caused some subsequent issues (including https://www.facebook.com/groups/20486797963/?post_id=10158468357627964 ) as well as breaking #2 .  We need a clearly tested example.
   * NEED TEST CASE SCRIPT FOR SIMCOUPE

