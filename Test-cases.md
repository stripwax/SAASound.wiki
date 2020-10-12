note: test cases are maintained in the Tests top-level folder

1. SAM Defender 'engine anomaly' - loading new register values while Sync is enabled.  Details in thread here: https://www.worldofsam.org/forum/2018-08-09/1082
   * See test case "defendr"

2. Fred 59 - "SPACE DEMO" - spacebar triggers an audio sample, this uses an uncommon approach involving toggling the Sync bit, which requires an accurate emulation
   * See test case "FRED59 syn" (and also launch FRED59.dsk into Sim Coupe and launch Space Demo and press space)

3. Bug report in sync/amplitude behaviour reported by Anton Javorcek - see thread https://www.facebook.com/groups/20486797963/?post_id=10157255453867964 - which gave rise to commit 63f9ce60 .  The fix for this caused some subsequent issues (including https://www.facebook.com/groups/20486797963/?post_id=10158468357627964 ) as well as breaking #2 .  We need a clearly tested example.
   * See test cases "sync test" and "synctest 2"

4. Confirmation that SAA1099 requires the address (24 or 25) to be written to the Address register in order to trigger the 'external' clocking of envelope registers.  In other words, the trigger for external clocking for ENV0 is to write 24 to the address register, and the trigger for external clocking for ENV1 is to write 25 to the address register.  (just writing 'any thing' to the address register is not sufficient- a register match is required)
   * See test case "EnvExt_clk"

5. Additional confirmation for 'immediate' changes to ENV0/ENV1 registers.  Specifically, switching 3bit/4bit env resolution while envelope is enabled. Behaviour confirmed.
   * See test case "EnvExt_imm"

6. Various comments in CSAAEnv::SetEnvControl alluding to the fact that exact behaviour is not fully understood.  To be tested.
   * NEED TEST CASE SCRIPT

