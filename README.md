# Reliability & Predictive Maintenance Prompts

I spent years operating a sewage pumping station in Sakaka, Saudi Arabia. Most of what I know did not come from a manual. It came from listening to pumps at 3 a.m., smelling gas before any alarm, and learning that a screen can show perfect numbers while the station is quietly failing.

This repository is where I turn that field experience into prompts.

## Why this exists

AI tools are good at generic answers. Generic answers do not catch cavitation before the sensors do. Every prompt here starts from something that actually happened on shift: a strainer choked with nylon bags, a pump pulling more current as the water level dropped, a rotten-egg smell in a station with no gas detector.

The goal is simple: make the model reason like an operator who has stood next to the equipment, not like a textbook.

## What is inside

- `prompts/ps201-scada-governance-prompt.md` — a SCADA component prompt built on ISO/IEC 42001, NIST AI RMF, and ISA/IEC 62443, with field-verification rules taken from real incidents.
- More prompts are being added as I write them down from shift notes: alarm rationalization, failure-mode analysis, and predictive maintenance checks.

## Ground rules

- No equipment tags, model numbers, setpoints, or network details. Ever.
- Read-only by default. Nothing here writes to a control system without a human saying so.
- If a prompt claims something, it should trace back to an observation, not an assumption.

## About me

SCADA operator and maintenance supervisor based in Sakaka, with a background spanning military service, project supervision, and critical-infrastructure operations. I build these prompts because the gap between what the HMI shows and what the station is actually doing is where failures hide.

If you operate similar stations, I would genuinely like to hear what your screens fail to tell you.
