Sand to Silicon 3D 1.0.0
========================

Tessel: a design for a desk-sized machine, about the size of a large 3D printer (800 x 620 x 820 mm), that turns bare
2 inch silicon wafers into simple working RISC-V chips. And Mote: the RISC-V chip it is designed to make.
The app shows every one of Tessel's 252 parts in 3D, every one of its 89 assembly steps in order (each part flies into
place), the 41-step recipe for making Mote with a cross-section of the chip after every step, the chip itself, a Lab of
calculators and the safety guidance.

Files
-----
Sand-to-Silicon-3D-1.0.0.html    The app: open it in any browser, works offline.
Sand-to-Silicon-3D-1.0.0.apk     The same app for Android (app.sandtosilicon.tessel, its own signing key, so it installs
                                 beside your other apps). If your phone saves it as .bin, rename it to .apk (Bin Renamer
                                 does this).
sand-to-silicon_1.0.0_all.deb    Debian, Ubuntu and Raspberry Pi OS: sudo apt install ./sand-to-silicon_1.0.0_all.deb,
                                 then run sand-to-silicon (it opens the app in your browser).
SHOPPING-LIST.txt                Every part and screw: what to buy, what to make, rough prices (also saveable from the app
                                 as .txt or .csv).
ASSEMBLY-GUIDE.txt               All 89 steps as text.
PROCESS-RECIPE.txt               The 41 process steps with temperatures, times, gases and checks.
SAFETY.txt                       Emergencies, hazards, protective gear, the safety parts, rules to check in Australia.
Mote-chip-1.0.0.zip              The chip: its design (Amaranth HDL and Verilog), the reference model, the tests, the gate
                                 netlist. See README-MOTE.txt inside.
TEST-REPORT.txt                  What was checked, and what was not.
sand-to-silicon-3d-1.0.0-source.tar.gz   Everything that builds the app and the data.

The app's tabs
--------------
Build     The 18 modules in build order; open any step: the 3D view shows what is built so far (and, if you like, the rest
          of the machine faintly around it), the new parts fly in, with the tools, the screws, torques, checks and cautions.
Machine   The finished machine: turn it, pull the modules apart, see through it, hide modules, tap any part.
Parts     Every part with a 3D close-up, what it is, how to get it, rough price and the step that fits it. The shopping list.
Process   Making Mote, step by step, with the cross-section of one CMOS inverter after each step (as a drawing or in 3D).
Chip      Mote: how it works, its pads and die, gate counts, how many chips a wafer gives, and a simulator that runs five
          demo programs exactly as the real design does.
Lab       Oxide growth (with the colour the wafer turns), doping depth, lithography resolution and time, transistor
          threshold and speed, yield, gas budget, and the one-socket power scheduler.
Safety    What to do in an emergency, the hazards, the protective gear, every safety part, Australian rules to check.

How Tessel makes a chip
-----------------------
Process: 4 um metal-gate CMOS (the way the first CMOS chips, the RCA 4000 series, were made) with two aluminium layers,
9 masks, about 41 hours for one wafer; the furnace boat takes four wafers, so a batch of four takes about three days.
Stations on the deck, served by one wafer arm under a HEPA roof:
  load port (10-wafer cassette) - coater and hotplate - wet cell (cleans, develop, lift-off, ultrasonic bath)
  - maskless DLP lithography (405 nm, 5x objective, 1.5 um per mirror, camera alignment in red light)
  - vertical tube furnace to 1200 C (dry and steam oxidation, drive-ins, anneals) - plasma cell (oxygen and fluoroform)
  - metal cell (high-vacuum aluminium evaporation) - probe station (tests every die, measures films, scribes the wafer).
In the base: the gas cabinet, the chemical drawer, the electronics, the turbo and scroll pumps, and the exhaust scrubber.

The gases, in small cylinders
-----------------------------
A ventilated, locked steel cabinet in the base holds five small cylinders instead of full-size ones:
  nitrogen and oxygen in 2 L aluminium cylinders (about 400 L of gas each, a few runs),
  argon, fluoroform (CHF3) and forming gas (5 % hydrogen in nitrogen, cannot burn in air) in lecture bottles.
Each has a regulator, a pressure transducer (the screen shows runs left and spots slow leaks), an excess-flow valve, a
normally closed shut-off valve, a mass flow controller and a point-of-use filter, with oxygen and hydrogen sensors in the
cabinet. Tessel needs no hydrofluoric acid and none of the deadly fab gases (silane, phosphine, diborane): dopants come
from spin-on glasses, every oxide is etched in fluoroform plasma, and aluminium is patterned by lift-off.

What is new (marked Experimental in the app where it matters)
-------------------------------------------------------------
- All-dry patterning without HF, two-layer lift-off aluminium and spin-on dopants in one small box.
- A sealed mini-fab: the HEPA roof and one arm mean the room does not have to be a clean room.
- A maskless stepper with grey-level edges (edge steps of about 0.2 um).
- Process control built in: reflectometer, four-point probe, laser endpoint on the etcher.
- A RISC-V small enough for a garage process: Mote moves one bit at a time and keeps its registers in a cheap SPI memory.
- The tester is the memory: on the probe station a microcontroller pretends to be Mote's SRAM.
- Smart small cylinders, a one-socket (2.3 kW) load scheduler, a cold drawer for resists and dopants.

Mote
----
A complete RV32E RISC-V processor (16 registers, 32-bit), bit-serial, about 10,200 transistors (1,781 gates and 143
flip-flops after synthesis), one external 128 KB SPI SRAM, 12 pads, 5 V, about 1,900 instructions a second at 1 MHz.
Estimated die 5.9 x 5.9 mm, 32 dies on a 2 inch wafer. Two documented choices keep it small: a 24-bit program counter
(programs live in the low 16 MB) and registers held in the SRAM at addresses 4 to 63.

Can it really work?
-------------------
Proven elsewhere: metal-gate CMOS at this size, maskless DLP lithography, spin-on dopants, small tube furnaces and
evaporated aluminium have all made working transistors and small chips outside big fabs (university "hacker fabs";
Sam Zeloof's 1,200-transistor garage chip).
Proven here, in simulation: Mote's design runs real RISC-V programs exactly like the reference model, as the design and
as its synthesised gates.
Hard: about 10,000 transistors is about eight times the biggest garage chip so far. At 5 killer defects per square
centimetre about 1 die in 5 works; at 10, almost none. Expect to run the test chip several times and tune every recipe
before a working Mote.
Not done yet: Mote's mask layout (placing and wiring every cell) is not drawn, and Tessel has not been built. Parts,
sizes and costs are a careful design, not a tested machine. The rough cost is about AUD 82,000 new; used vacuum parts,
stages and RF generators often cost a third of new.

Safety and the law
------------------
Tessel combines compressed gases, toxic and flammable chemicals, 1150 C heat, high vacuum, 13.56 MHz RF power and mains
electricity. Read SAFETY.txt (or the Safety tab) before building or running any part of it. In short: exhaust outdoors,
sensors and interlocks working, a licensed electrician for the mains wiring, cylinders handled as your supplier and
AS 4332 describe, chemicals stored and disposed of as your state's rules require (never down the drain), and check with
your council, landlord and insurer. This is general guidance, not legal advice.

Install
-------
Android: install Sand-to-Silicon-3D-1.0.0.apk (rename .bin to .apk first if needed).
Desktop: open Sand-to-Silicon-3D-1.0.0.html in a modern browser, or install the .deb.
It works offline. Your build progress is kept on the device.

Source
------
sand-to-silicon-3d-1.0.0-source.tar.gz: build/machine.py (every part, the bill of materials and the steps),
build/process.py (the recipe and its models), build/chip.py (Mote's numbers), build/content.py (safety text), chip/
(the Mote design and tests), src/ (the app), android/ and build/make_deb.py (packaging), tools/uitest.js (the test).
three.js is not in the archive: npm pack three@0.170.0 && mkdir -p vendor && tar xzf three-0.170.0.tgz -C vendor,
then pip install amaranth amaranth-yosys yowasp-yosys, then python3 build/release.py OUTDIR 1.0.0.
