# mos-6502

The MOS 6502 CPU, cycle-stepped with a pin-level bus, as a Rust crate you can
use on its own.

| Crate | Registry |
|---|---|
| [`emu198x-mos-6502`](https://github.com/emu198x/mos-6502/tree/main/crates/emu198x-mos-6502) | [crates.io](https://crates.io/crates/emu198x-mos-6502) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. The Commodore, Atari, Acorn, Nintendo and Oric
machines use it, and so does [Play198x](https://play198x.github.io/) for
`.sid` playback.

## What it models

The 8-bit CPU behind the Commodore 64, the NES, the BBC Micro, the Atari 800
and much else. It is stepped one cycle at a time rather than one instruction
at a time, so bus activity lands on the cycle the hardware would drive it.

- **Instructions:** the documented set and the NMOS illegal opcodes,
  including the unstable ones.
- **Pins:** address, data and read/write, plus SYNC, IRQ, NMI, RDY and SO.
  Interrupt sampling and the NMI edge detector run every cycle.
- **Variants:** the NMOS 6502 and 6510, the NES's 2A03 (decimal mode off),
  and a CMOS variant for the 65C12 in the BBC Master.

The core owns no bus. The caller supplies memory each cycle, which lets the
same CPU serve machines whose memory maps differ completely.

`Variant` has two values. `Nmos` covers the 6502, the 6510 and the 2A03.
`Cmos` is the 65SC02 instruction set as in the 65C12: the CMOS additions,
defined NOPs for the old illegal opcodes, no page bug in `JMP (abs)`, valid
flags in decimal mode, and D cleared on every interrupt. It has no Rockwell
bit instructions. The crate does not separate the 6502 from the 6510, and
does not separate silicon batches except for the unstable-opcode constants
named below. I have not checked other revisions.

## Using it

```rust
use emu198x_mos_6502::M6502;

let mut mem = [0u8; 65536];
mem[0x8000] = 0xA9; // LDA #$42
mem[0x8001] = 0x42;
mem[0x8002] = 0xEA; // NOP

let mut cpu = M6502::new(); // M6502::new_2a03() selects the NES part
cpu.regs.pc = 0x8000;
cpu.addr = 0x8000;
cpu.rw = true;
cpu.sync = true;
cpu.data_in = mem[0x8000];

for _ in 0..4 {
    // The caller serves the bus each cycle.
    if cpu.rw {
        cpu.data_in = mem[cpu.addr as usize];
    } else {
        mem[cpu.addr as usize] = cpu.data;
    }
    cpu.tick();
}
assert_eq!(cpu.regs.a, 0x42);
```

The [API documentation](https://docs.rs/emu198x-mos-6502) is on docs.rs.

## How it is checked

Each row is a test target in
[`tests/`](https://github.com/emu198x/mos-6502/tree/main/crates/emu198x-mos-6502/tests).
Most of these tests are `#[ignore]`d because they need a suite that is not stored in
this repository.

| Area | Checked against |
|---|---|
| Per-cycle bus activity and final state of every NMOS opcode ([`single_step_tests.rs`](https://github.com/emu198x/mos-6502/blob/main/crates/emu198x-mos-6502/tests/single_step_tests.rs)) | Tom Harte's single-step corpus |
| CMOS core, cycle by cycle ([`single_step_tests_65c12.rs`](https://github.com/emu198x/mos-6502/blob/main/crates/emu198x-mos-6502/tests/single_step_tests_65c12.rs)) | Tom Harte's Synertek 65C02 set, with the waivers listed under Uncertainties |
| Instruction behaviour ([`dormann_tests.rs`](https://github.com/emu198x/mos-6502/blob/main/crates/emu198x-mos-6502/tests/dormann_tests.rs)) | Klaus Dormann's 6502 functional test |
| Interrupts and decimal arithmetic ([`dormann_programmes.rs`](https://github.com/emu198x/mos-6502/blob/main/crates/emu198x-mos-6502/tests/dormann_programmes.rs)) | Klaus Dormann's interrupt test and Bruce Clark's decimal test |
| CPU subset ([`lorenz_tests.rs`](https://github.com/emu198x/mos-6502/blob/main/crates/emu198x-mos-6502/tests/lorenz_tests.rs)) | Wolfgang Lorenz's C64 suite, run with a C64 KERNAL ROM |
| Implied-mode opcodes ([`blargg_01_implied_crc.rs`](https://github.com/emu198x/mos-6502/blob/main/crates/emu198x-mos-6502/tests/blargg_01_implied_crc.rs)) | blargg's `01-implied` CRC; a diagnostic, see Uncertainties |

Source comments also name VICE, Mesen2 and the blargg NES tests as the
references for the unstable opcodes. The issue
[emu198x#2515](https://github.com/emu198x/emu198x/issues/2515) records a
nightly CI run of this repository in which the Dormann, Lorenz and
single-step jobs passed.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Amos-6502),
where this chip's issues carry the `chip:mos-6502` label. This list was last
checked against it on 10 December 2026.

No accuracy bugs are open against this chip.

## Uncertainties

These are places where I don't know that the crate is right.

- **The unstable opcodes.** LXA and ANE depend on a constant that varies with
  the silicon batch. The NMOS 6502 and 6510 use `$EE`, which VICE, the
  Lorenz `lxab` case and Tom Harte's vectors agree on. The 2A03 uses `$FF`
  for LXA, following Mesen2 and blargg's tests. For ANE on the 2A03 the source
  says no test in the repository pins the value, and the `$FF` follows LXA
  by analogy
  ([`src/lib.rs`](https://github.com/emu198x/mos-6502/blob/main/crates/emu198x-mos-6502/src/lib.rs), near lines 90-103).
- **JAM opcodes.** The core parks the address bus after a JAM. Tom Harte's
  vectors have it cycling the interrupt vectors. The test waives the per-cycle
  bus check for these opcodes and keeps the final-state check
  ([`single_step_tests.rs`](https://github.com/emu198x/mos-6502/blob/main/crates/emu198x-mos-6502/tests/single_step_tests.rs), near line 40).
- **The 65C12 suite is for a different part.** Tom Harte's Synertek 65C02 set
  includes Rockwell bit instructions, `WAI` and `STP`, which the 65C12 lacks,
  and `$5C` takes four cycles there against eight in MAME and b-em. One cycle
  address of decimal-mode `ADC #` and `SBC #` is waived, because the set reads
  a fixed address that no other source has
  ([`single_step_tests_65c12.rs`](https://github.com/emu198x/mos-6502/blob/main/crates/emu198x-mos-6502/tests/single_step_tests_65c12.rs)).
- **The blargg 01-implied check does not pass.** The test header, dated 1 June
  2026, says 18 of 20 official implied opcodes did not match the expected CRC,
  that the implementations look equivalent to Mesen2's, and that the fault is
  "almost certainly" in the port of blargg's framework. I have not re-run it,
  so I don't know whether the CPU or the harness is wrong
  ([`blargg_01_implied_crc.rs`](https://github.com/emu198x/mos-6502/blob/main/crates/emu198x-mos-6502/tests/blargg_01_implied_crc.rs)).
- **BRK and NMI together.** One Dormann test, which exposes the documented NMOS
  BRK/NMI collision, is `#[ignore]`d with that reason
  ([`dormann_programmes.rs`](https://github.com/emu198x/mos-6502/blob/main/crates/emu198x-mos-6502/tests/dormann_programmes.rs), near line 275).

## Not modelled

- **Rockwell bit instructions on the CMOS variant.** The variant is the
  65SC02 set, as in the BBC Master's 65C12
  ([`src/lib.rs`](https://github.com/emu198x/mos-6502/blob/main/crates/emu198x-mos-6502/src/lib.rs), the `Variant` documentation).

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which chip is at fault before filing.

The most useful reports name the CPU model and revision, include the
program or register sequence, and say what real hardware does and how you
know: a datasheet page, a recording, or a test from a suite.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/mos-6502/blob/main/crates/emu198x-mos-6502/CHANGELOG.md). Releases go
through release-plz: merging its release pull request tags the crate and
publishes it.

Licensed GPL-2.0-or-later.
