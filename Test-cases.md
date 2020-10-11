note: test cases are maintained in the Tests top-level folder

1. SAM Defender 'engine anomaly' - loading new register values while Sync is enabled.  Details in thread here: https://www.worldofsam.org/forum/2018-08-09/1082
   * See test case "defendr"

2. Fred 59 - "SPACE DEMO" - spacebar triggers an audio sample, this uses an uncommon approach involving toggling the Sync bit, which requires an accurate emulation
   * See test case "FRED59 syn" (and also launch FRED59.dsk into Sim Coupe and launch Space Demo and press space)

3. Bug report in sync/amplitude behaviour reported by Anton Javorcek - see thread https://www.facebook.com/groups/20486797963/?post_id=10157255453867964 - which gave rise to commit 63f9ce60 .  The fix for this caused some subsequent issues (including https://www.facebook.com/groups/20486797963/?post_id=10158468357627964 ) as well as breaking #2 .  We need a clearly tested example.
   * See test cases "sync test" and "synctest 2"

4. Suspected bug in ENV handling with A0 (external) clocking.  (12Oct2020).  I suspect that the real SAA1099 chip doesn't care what address is written to the address register, so long as A0 is pulsed, but the current SAASOUND implementation triggers the ENV0 when only 24 is written to address register, and ENV1 when only 25 is written to address register.  (meaning, if a different register has been selected, I believe a real SAA1099 would still clock the envs whenever A0 is pulsed, unlike SAASOUND).  To be tested.
   * See test case "EnvExt_bug"

5. Various comments in CSAAEnv::SetEnvControl alluding to the fact that exact behaviour is not fully understand.  To be tested
   * NEED TEST CASE SCRIPT

