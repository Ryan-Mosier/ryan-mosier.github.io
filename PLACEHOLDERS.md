# Portfolio content inventory

Visible pending content is tagged with `data-placeholder` in the HTML. An item can have more than one placement. After adding and testing the replacement at each placement, remove the markers and the corresponding row.

| ID | Priority | Page or placement | Expected replacement | How to replace | Status |
| --- | --- | --- | --- | --- | --- |
| CONTACT-01 | Optional | Homepage contact and shared footer | Ryan’s verified LinkedIn URL | Add the link to the contact section and all footers if desired. | Omitted pending URL |
| CAP-01 | High | Homepage card and capstone lead figure | `assets/images/capstone/optical-setup.webp` or controller PCB photo | Use a team- and sponsor-approved image in both placements. Describe what it shows in the alt text and caption. | Figure pending |
| CAP-02 | High | Capstone controller section | `assets/images/capstone/system-architecture.webp` | Insert an approved high-level diagram and caption the control and feedback flow. | Figure pending |
| CAP-03 | High | Capstone feedback and acquisition | Approved proof-of-concept data and current acquisition status | Add the approved figure and explain the test conditions and what the result establishes. Confirm the current dark-start status. | Results pending |
| CAP-04 | Optional | Capstone resources | Approved presentation, report, or public firmware URL | Link only material cleared by the team and sponsor. Store an approved PDF in `assets/documents/reports/`. | Resources pending |
| B4-01 | High | Homepage card and Instrument Droid lead figure | `assets/images/instrument-droid/board-render.webp` | Replace both slots with the actual Altium 3D render. | Figure pending |
| B4-02 | High | Instrument Droid load control, measurement and layout | Verified schematic, architecture diagram, or stackup under `assets/images/instrument-droid/` | Insert the verified figure and caption the relevant paths or layer roles. | Figure pending |
| B4-03 | High | Instrument Droid status and planned validation | Confirmed fabrication, assembly, bring-up and test status, plus available photos and plots | Update the status on the homepage, index and detail page. Add photos and measurements as available. | Status and measurements pending |
| B4-04 | Optional | Instrument Droid resources | `assets/documents/reports/instrument-droid.pdf` | Link the completed, reviewed report after approval. | Report pending |
| B3-01 | High | Homepage card and Golden Arduino lead figure | `assets/images/golden-arduino/assembled-board.webp` | Replace both slots with a genuine photo of the assembled custom board. | Figure pending |
| B3-02 | High | Golden Arduino design and bring-up | Actual schematic and layout figures under `assets/images/golden-arduino/` | Add the exported figures with captions identifying features relevant to the measurements. | Figures pending |
| B3-03 | High | Golden Arduino measurements | Selected scope captures under `assets/images/golden-arduino/` | Add captures labeled with switching condition, probe point, and board. | Captures pending |
| B3-04 | High | Golden Arduino downloadable report | Reviewed revision of `assets/documents/reports/golden-arduino.pdf` | Replace the schematic and PCB layout placeholders on page 2, then update the linked PDF at the same path. | Current report linked, two figures pending |
| RV-01 | High | RV32IMA lead figure | `assets/images/rv32ima/processor-datapath.webp` | Add the actual processor diagram or screenshot. Distinguish implemented modules from planned logic in the caption. | Figure pending |
| RV-02 | High | RV32IMA current state | Confirmed module status, testbench evidence, and relevant waveforms or benchmark results | Update the progress text and add verified examples with enough context to interpret them. | Status and evidence pending |
| RV-03 | Optional | RV32IMA resources | Public repository or approved RTL excerpts | Link the verified repository or add reviewed excerpts with context. | Resources pending |
| FPGA-03 | Optional | FPGA accelerator resources | Public repository or approved RTL excerpts | Link the verified repository or add reviewed excerpts. | Report linked, source pending |
| GPU-03 | Optional | GPU study resources | Approved presentation or public analysis code | Link the approved slides, scripts, or verified repository. | Report linked, other resources pending |

The supplied one-page résumé is installed at `assets/documents/resume.pdf`. Review that copy for public release before publishing.
