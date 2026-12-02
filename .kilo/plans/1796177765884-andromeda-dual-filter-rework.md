# Andromeda-Style Dual Filter Rework

## Goal
Rework the S-116 dual filter section so it behaves/functions like the Alesis Andromeda A6 filter architecture: VCF1 = Oberheim SEM 12 dB SVF (simultaneous LP/BP/HP), VCF2 = Moog 904A ladder 24 dB LP (self-oscillating), with an `F2 INPUT` selector (MIX/NOTCH/BP), a 5-tap `POST-VCF MIX`, a selectable `PRE-FILTER` direct tap, and VCF2 cutoff link/offset to VCF1.

## Decisions (resolved with user)
- Full Andromeda parity, including the F1/F2 topology swap (F1 becomes SEM 12 dB, F2 becomes ladder 24 dB).
- UI: in-panel sub-tabs (`FILTER` / `MIX`) inside the existing 516-wide filter panel; no canvas rearrangement.
- Preset/parameter compatibility may break; no migration needed.
- `PRE-FILTER` source = VCO1 Sine / VCO2 Sine / Ring Mod; add a ring modulator + level.
- F2 link = toggle + semitone offset (±24 st); when linked, F2 cutoff = F1 cutoff × 2^(offset/12), then F2 env/key/FM applied.
- Per-filter modulation reuses the existing 16-slot matrix + AUX env + LFO1; add audio-rate FM depth (DCO1→F1, DCO2→F2). No new per-filter slot UI.
- Pre-VCF mixer: add ring mod level only; no filter feedback / external input.
- Remove the dedicated Roland HPF knob (no Andromeda equivalent); HP is available via F1 HP post-mix tap and F1 HP mode.

## Target Signal Flow (per voice)
1. Pre-VCF mix: `DCO1 + DCO2 + Sub + Noise + RingMod*ringLevel`.
2. F1 (SEM SVF) always fed by pre-mix; produces LP/BP/HP simultaneously.
3. F2 input select:
   - `MIX` → pre-mix (parallel)
   - `NOTCH` → F1 LP + F1 HP
   - `BP` → F1 BP
4. F2 (ladder LP) processes its selected input.
5. Post-VCF mix: `F1LP*postF1LP + F1BP*postF1BP + F1HP*postF1HP + F2LP*postF2LP + preTap*postPre`.
6. VCA/pan as today.

## Parameter Changes (`Source/PluginProcessor.cpp`, `Source/PluginProcessor.h`)
Remove: `hpfCutoff`, `filterRouting`, `filterBalance`, `f2Mode`.
Keep IDs with new meaning: `lpfCutoff`/`lpfRes`/`envMod` → F1 (SEM); `f2Cutoff`/`f2Res`/`f2EnvDepth`/`f2KeyTrack` → F2 (ladder).
Add:
- `f1Mode` (Choice: Lowpass/Bandpass/Highpass)
- `f1KeyTrack` (0..1, default 0.5) — also fixes the currently-dead F1 KEY knob
- `f1FmDepth`, `f2FmDepth` (0..1)
- `f2Input` (Choice: MIX/NOTCH/BP)
- `f2Link` (bool), `f2Offset` (±24 st)
- `postF1LP`, `postF1BP`, `postF1HP`, `postF2LP`, `postPre` (0..1)
- `preSource` (Choice: VCO1 Sine/VCO2 Sine/Ring)
- `ringLevel` (0..1)

Update `TimbrePatch` fields, `getVal`/`setVal` blocks (~lines 343-377, 438-449), XML create/load attribute lists (~832-842, 1035-1045), and `pLocks` snapshot (~1265-1272).

## Lock Enum (`Source/DSP/SequencerEngine.h`)
Add `Lock_F1Mode`, `Lock_F1KeyTrack`, `Lock_F1FmDepth`, `Lock_F2FmDepth`, `Lock_F2Input`, `Lock_F2Link`, `Lock_F2Offset`, `Lock_PostF1LP/BP/HP`, `Lock_PostF2LP`, `Lock_PostPre`, `Lock_PreSource`, `Lock_RingLevel` before `Lock_ParamCount`; remove `Lock_HPFCutoff`/`Lock_FilterBalance` usage. Update `pLocks` and `currentPLockValues` sizing (auto via `Lock_ParamCount`).

## DSP (`Source/DSP/SynthVoice.h`)
1. Swap roles: `SEMFilter2Pole` → F1, `JunoFilter4Pole` → F2. Keep the ladder as F2 (LP only, self-oscillating).
2. Extend `SEMFilter2Pole` with a multi-output `processMulti(input, cutoff, res, sr, outLP, outBP, outHP)` (ZDF SVF; `notch = LP+HP`).
3. Add ring mod: `ring = osc1Sample * osc2Sample`; add `ringLevel` into pre-mix.
4. Replace trailing filter args in `process(...)` with `const FilterSettings& fcfg` (define struct above the class). Compute:
   - `f1ActiveCut = clamp(f1Cut * 2^(env*f1Env*3.4 + lfo*f1Lfo*1.5 + aux*f1Aux*2.5 + keyTrackOct* f1Key + osc1*fcfg.f1Fm*3), 20, sr*0.42)`
   - F2 base cutoff = `f2Link ? f1ActiveCut * 2^(f2Offset/12) : f2Cut`; then `f2ActiveCut = clamp(base * 2^(env*f2Env*3.5 + aux*f2Aux*3 + keyTrackOct*f2Key + osc2*fcfg.f2Fm*3), 20, sr*0.42)`
   - F2 input per `f2Input`; post-mix per taps; pre-tap per `preSource` (sine via `sin(2π*phase)` from `osc1/osc2.getPhase()`, ring via `ring`).
5. Keep VCA/pan/anti-click unchanged.

## Processor Wiring (`Source/PluginProcessor.cpp`)
- Build a `FilterSettings` per part per block from patch + pLock values (alongside `finalF2Cut_A/B` etc.).
- Update both `voice.process(...)` call sites (~2102-2134) to pass `fcfg`.
- Remove `finalHpfCut`/`finalFBal`/`f2Mode` plumbing; add new finals.

## Editor (`Source/PluginEditor.h`, `Source/PluginEditor.cpp`, `Source/S116EditorLayout.inc`)
1. Add members: `filtFilterTabButton`, `filtMixTabButton`, `int activeFilterTab`; new sliders/labels/combos/buttons listed above. Remove `f1HPFSlider`, `filterRoutingButton`, `filterBalanceSlider`, `f2ModeComboBox` (and their setup/attach/bindLock/sync lines).
2. Add `setActiveFilterTab(int)` mirroring `setActiveEnvelope` (radio group e.g. 2002), toggling control visibility.
3. `S116EditorLayout.inc` filter block: add a tab-button row at top; lay out `FILTER` controls (F1 cutoff/res/mode/env/key/fm; F2 cutoff/res/env/key/fm; F2 input; link; offset) and `MIX` controls (5 post taps; pre-source; ring level); set visibility from `activeFilterTab`.
4. Wire new controls with `setupRotaryKnob`/`setupComboBox`/`setupButton`, `attachSlider`/`attachComboBox`/`attachButton`, and `bindLock`; add new locks to `syncSlider`/step-update.
5. Update `drawSectionPanel` title string (~line 1880) to Andromeda terminology (e.g. `ANDROMEDA DUAL VCF MATRIX (SEM 12dB + LADDER 24dB)`); remove stale HPF/balance labels.

## Defaults (new init)
F1: cutoff 3000, res 0, mode LP, env 0, key 0.5, fm 0. F2: cutoff 3000, res 0, env 0, key 0, link off, offset 0, input MIX, fm 0. Post: F1LP 1.0, others 0. Pre-source VCO1 sine, ring 0.

## Risks
- Self-oscillation/loudness: ladder F2 at high res can self-oscillate; keep post-tap default 0 and rely on VCA.
- Notch mode uses F1 LP+HP sum; ensure no gain doubling (scale ~0.707).
- Removing params changes APVTS state layout; acceptable per user, but verify no stale-parameter crashes.
- `process()` is already heavily parameterized; the `FilterSettings` struct is required to keep it maintainable.

## Validation
- `cmake -B build -DCMAKE_BUILD_TYPE=Release && cmake --build build --config Release --parallel`.
- Run the built plugin (standalone) and the editor `runSelfTest` path if available.
- Audition each `F2 INPUT` mode (MIX/NOTCH/BP) and each post tap; verify F2 link/offset tracking; verify ring mod and pre-source; verify no crackle at high resonance.
- Save/load a preset and a sequencer pattern with filter locks; confirm new params persist.

## Out of Scope
- Filter feedback / external audio input.
- 3 dedicated per-filter modulation slots (covered by global matrix).
- Preset migration from the old filter layout.