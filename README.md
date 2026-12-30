# MarvinOS Materials

MarvinOS Materials simulates crystals and proposes new inorganic materials on the local GPU. It uses machine-learned models that approximate expensive quantum calculations in a fraction of the time.

Status: planning and early development. This is not a released part of MarvinOS.

## What it should do

- **Load structures.** Read common crystal files such as CIF and POSCAR, and include a few well-known example crystals.
- **Relax and evaluate.** Find a lower-energy arrangement of the atoms and report energy, forces, and cell parameters.
- **Run short simulations.** Run molecular dynamics at a chosen temperature and plot energy and temperature over time.
- **Propose new materials.** Generate candidate crystals for a chosen set of elements or a target property such as band gap, bulk modulus, or magnetic density.
- **Screen candidates.** Relax generated candidates and rank them by estimated stability.
- **Show structures.** Display a crystal in 3D and export structures and tables.
- **Record provenance.** Save the model name, version, settings, and seed with every result, and label results as estimates that need confirmation by more accurate methods.

## Software

- [MACE](https://github.com/ACEsuit/mace) with the [MACE-MPA-0](https://github.com/ACEsuit/mace-foundations) model (MIT). The MACE-MP-0 family is also MIT. Most newer MACE models, including OMAT, MATPES, OMOL, and MH, use an academic-only license. Keep an explicit allowlist and never rely on a library default without checking which model it loads.
- [MatterGen](https://github.com/microsoft/mattergen) (MIT) for generation. Check the separate licenses of its reference datasets.
- [MatterSim](https://github.com/microsoft/mattersim) (MIT code), which MatterGen's evaluation uses. Confirm the license of its checkpoints.
- ASE for reading structures and driving simulations.

MACE and MatterGen may need separate Python environments. Avoid optional NVIDIA acceleration libraries with restrictive licenses.

Scope is limited to inorganic crystalline materials. Do not add biological molecules, proteins, or drug and toxin design.

## First milestone

A command-line tool that relaxes a known crystal with MACE-MPA-0 and generates a handful of candidates with MatterGen, with measured time and GPU memory.

## Later

- A GNOME window for setting up runs, browsing candidates, and viewing structures.

## Expected needs from other repositories

- MarvinOS-AIFS: a low-priority GPU lease for long jobs and a way to free GPU memory.

## Working boundaries

- Work only on files inside this repository, `MarvinOS-Materials`, and only on its `future` branch.
- Do not create, switch to, merge into, or push to any other branch.
- You may read other MarvinOS repositories to learn their interfaces. Do not edit, build, test, or commit in them. This includes their `AGENTS.md` files, so the note-passing habit used by older MarvinOS repositories does not apply here.
- If you need a change in another repository or another branch, tell the project owner. Say which repository, what change is needed, and why. Do not make the change yourself.

See [AGENTS.md](AGENTS.md) for the full development rules.

## License

MarvinOS-authored code is licensed under AGPLv3. See [LICENSE](LICENSE) and [AS-IS.txt](AS-IS.txt). Third-party software, models, and data keep their own licenses.
