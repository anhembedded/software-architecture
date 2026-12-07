---
title: "Linker Scripts and Firmware Memory"
tags: [interview, embedded, b2]
priority: high
status: to-review
---

# Linker Scripts and Firmware Memory

[[00_CV_Interview_Extension_Map|Extension index]] · [[01_Memory_and_Storage]] · [[07_CPP_Build_and_Toolchain]]

> [!tip] Practice
> Say the spoken answer in your own words first. Open the technical note only for a follow-up. Aim for 30–60 seconds per answer. These are study answers, not claims of personal experience.

## 1. What is a linker script?

**Spoken answer**

A linker script tells the linker how to arrange code and data in the target memory. In embedded systems it lets us place sections in Flash, RAM or special memory regions. It also defines symbols that startup code can use.

> [!note]- Technical notes and follow-up
> GNU ld `MEMORY` defines regions; `SECTIONS` maps input sections to output sections. Reference: https://sourceware.org/binutils/docs/ld.html

## 2. What is the difference between VMA and LMA?

**Spoken answer**

The VMA is the address where a section is used at runtime. The LMA is the address where its initial contents are stored or loaded from. For initialized variables, the values may be stored in Flash but copied to RAM at startup.

> [!note]- Technical notes and follow-up
> GNU ld `AT` or `AT>` sets LMA; `LOADADDR()` retrieves it. Reference: https://sourceware.org/binutils/docs/ld/Output-Section-LMA.html

## 3. How do you place a buffer in a specific memory region?

**Spoken answer**

I define the target memory region in the linker script and create an output section for the buffer. I mark the buffer with the matching section attribute and verify the final address in the map file.

> [!note]- Technical notes and follow-up
> Example: `__attribute__((section(".framebuffer")))` with `.framebuffer (NOLOAD) : { *(.framebuffer*) } > RAM2` if RAM2 exists. NOLOAD does not initialize contents. Check alignment, startup clearing and DMA access.

## 4. What is a linker map file?

**Spoken answer**

A map file shows how symbols and sections are placed in memory. I use it to investigate memory usage, unexpected code growth and whether important buffers are located correctly.

> [!note]- Technical notes and follow-up
> Generate with GNU ld `-Map=firmware.map` or driver `-Wl,-Map=firmware.map`. Use `size`, `nm`, `readelf` and `objdump` for additional evidence.

## 5. What does KEEP do in a linker script?

**Spoken answer**

KEEP tells the linker not to remove matching input sections during section garbage collection. This is useful for sections that are needed by hardware or startup code but have no normal code reference.

> [!note]- Technical notes and follow-up
> Example: `KEEP(*(.isr_vector))`. Compiler `used` and linker retention are not always equivalent. Check section GC and linker output.

## 6. How would you debug RAM or Flash overflow?

**Spoken answer**

I inspect the map file to find large sections and symbols. Then I check whether buffers can be reduced, reused or placed in a suitable region. I verify the fix using a new build and runtime checks.

> [!note]- Technical notes and follow-up
> Use linker region limits and ASSERT where appropriate. Runtime stack/heap growth may not be fully visible in section sizes. Confirm actual board memory and framebuffer size.

## Active recall

- [ ] What is a linker script?
- [ ] What is the difference between VMA and LMA?
- [ ] How do you place a buffer in a specific memory region?
- [ ] What is a linker map file?
- [ ] What does KEEP do in a linker script?
- [ ] How would you debug RAM or Flash overflow?

**Practice:** Explain one trade-off and give a real example from your work only if you can verify it.
