---
title: CV Interview Extension Map
tags: [interview, embedded, b2, index]
status: to-review
---

# CV Interview Extension Map

This package extends [[00_Interview_Map]] and the two existing OOP notes. It was prepared from your supplied CV and the actual headings of the existing notes. It is a study plan and answer bank, not a certification of your experience or an exhaustive list of every possible interview question.

## Coverage decisions

- Existing notes 01–13 and both OOP notes cover foundation topics; they are not replaced.
- New notes 14–36 expand the CV claims, and note 37 is an evidence workbook.
- Technical answers are general engineering knowledge; examples marked CV-backed repeat only the facts in the CV. Repository access for Sagittarius Engine returned an error, so implementation details are not verified.
- CAN and some advanced topics are study extensions, not claimed project experience. Standards editions, client-specific requirements, exact tools, measurements and outcomes need confirmation.

## Study map

| Note | Priority | Questions | Status |
|---|---|---:|---|
| [[14_Advanced_C_and_Modern_CPP|Advanced C and Modern CPP]] | high | 13 | To review |
| [[15_STM32_and_ARM_Cortex_M|STM32 and ARM Cortex M]] | high | 8 | To review |
| [[16_FreeRTOS_and_Real_Time|FreeRTOS and Real Time]] | high | 9 | To review |
| [[17_Linker_Scripts_and_Firmware_Memory|Linker Scripts and Firmware Memory]] | high | 6 | To review |
| [[18_PIC_Assembly_and_Firmware_Migration|PIC Assembly and Firmware Migration]] | high | 5 | To review |
| [[19_Embedded_Communication_and_Control|Embedded Communication and Control]] | medium | 5 | To review |
| [[20_Concurrency_and_Async_Advanced|Concurrency and Async Advanced]] | high | 8 | To review |
| [[21_Embedded_Linux_Diagnostics|Embedded Linux Diagnostics]] | high | 6 | To review |
| [[22_Android_ADB_and_Automotive_Diagnostics|Android ADB and Automotive Diagnostics]] | high | 5 | To review |
| [[23_Python_Lua_and_PowerShell|Python Lua and PowerShell]] | high | 9 | To review |
| [[24_Software_Architecture_and_SOLID|Software Architecture and SOLID]] | high | 9 | To review |
| [[25_Event_Driven_Runtime_Design|Event Driven Runtime Design]] | high | 7 | To review |
| [[26_Qt_PySide6_and_QML|Qt PySide6 and QML]] | high | 6 | To review |
| [[27_TouchGFX_and_Embedded_HMI|TouchGFX and Embedded HMI]] | high | 5 | To review |
| [[28_MISRA_Testing_and_Safety_Mindset|MISRA Testing and Safety Mindset]] | high | 8 | To review |
| [[29_GCC_GDB_CMake_and_Build_Debugging|GCC GDB CMake and Build Debugging]] | high | 6 | To review |
| [[30_Git_Gerrit_CI_and_Automation|Git Gerrit CI and Automation]] | high | 6 | To review |
| [[31_Runtime_Diagnostics_and_Observability|Runtime Diagnostics and Observability]] | high | 6 | To review |
| [[32_AI_Assisted_Engineering|AI Assisted Engineering]] | high | 4 | To review |
| [[33_Professional_Experience_Deep_Dive|Professional Experience Deep Dive]] | high | 7 | To review |
| [[34_Behavioral_and_Engineering_Judgment|Behavioral and Engineering Judgment]] | high | 8 | To review |
| [[35_HR_Interview_and_Career_Story|HR Interview and Career Story]] | high | 9 | To review |
| [[36_Coding_Interview_and_System_Design_Practice|Coding Interview and System Design Practice]] | medium | 5 | To review |
| [[37_CV_Evidence_Workbook|CV Evidence Workbook]] | high | Personal evidence | To fill |

## CV-to-note traceability

| CV claim | Prepare with |
|---|---|
| C/C++, OOP, STL, memory | Existing OOP notes, 01–07, 14 |
| STM32, PIC, HAL/LL, FreeRTOS, linker scripts | 15–19, 27 |
| Linux and Android, target defects, ADB, DLT | 08–12, 21–22, 31 |
| Python, Lua, PowerShell, asyncio | 20, 23, 25 |
| Clean Architecture, modular/event-driven, DI | 24–25 |
| Qt, PySide6/QML, TouchGFX | 26–27 |
| MISRA, testing, static analysis, AI | 28, 30, 32 |
| GCC, GDB, CMake, Git, Gerrit, CI | 29–30 |
| SystemView, Perfetto, OpenTelemetry | 31, 37 |
| Personal project, module ownership, international collaboration | 25, 33–35, 37 |
| Systems thinking, judgment, problem-solving | 34, 36, 37 |
| Education and English | 35, 37; prepare actual transition and language examples |

## Recommended order

1. Fill [[37_CV_Evidence_Workbook]] first; a definition cannot replace a real project story.
2. Review [[33_Professional_Experience_Deep_Dive]], [[34_Behavioral_and_Engineering_Judgment]] and [[35_HR_Interview_and_Career_Story]].
3. Practice firmware/RTOS/linker notes 15–18; then architecture, async and diagnostics notes 20, 24–25, 31.
4. Review remaining topics and the earlier foundation pack.
5. Do [[36_Coding_Interview_and_System_Design_Practice]] under a time limit. Speak while solving.

## Speaking pattern (B2)

Definition → how it works → when to use it → one trade-off. For project questions use STAR + reflection. Keep an initial answer around 30–60 seconds, and expand only if asked. Do not memorize false experience.

## References for further verification

- GNU ld: https://sourceware.org/binutils/docs/ld.html
- Qt QObject: https://doc.qt.io/qt-6/qobject.html
- OpenTelemetry signals: https://opentelemetry.io/docs/concepts/signals/
- Other useful primary documentation to consult with your actual tool versions: FreeRTOS, STM32F469 reference manual, PIC device datasheet, Python, Lua, Android, TouchGFX, CMake, MISRA project rules. Not all version-specific details were independently checked.
