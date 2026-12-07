---
title: "Qt PySide6 and QML"
tags: [interview, embedded, b2]
priority: high
status: to-review
---

# Qt PySide6 and QML

[[00_CV_Interview_Extension_Map|Extension index]] · [[20_Concurrency_and_Async_Advanced]]

> [!tip] Practice
> Say the spoken answer in your own words first. Open the technical note only for a follow-up. Aim for 30–60 seconds per answer. These are study answers, not claims of personal experience.

## 1. What are Qt, PySide6 and QML?

**Spoken answer**

Qt is a framework for building cross-platform applications. PySide6 provides Python bindings for Qt 6. QML is a declarative language used to describe user interfaces, often with Qt Quick.

> [!note]- Technical notes and follow-up
> Distinguish Qt Widgets from Qt Quick; Qt Quick is not just a different syntax for QWidget. Explain which parts your dashboard actually uses.

## 2. How do signals and slots work?

**Spoken answer**

A signal announces that something happened, and a slot handles it. This allows objects to communicate without knowing all the details of each other. Connections can also deliver work across threads safely when used correctly.

> [!note]- Technical notes and follow-up
> Direct connections run in the emitting thread; queued connections deliver via receiver event loop. Auto connection behavior depends on the emitting thread and receiver affinity. See https://doc.qt.io/qt-6/qobject.html

## 3. What is thread affinity in Qt?

**Spoken answer**

Thread affinity describes which thread a QObject belongs to. A queued signal is handled in the receiver object's thread, provided it has a running event loop. I keep UI updates in the GUI thread and move long work away from it.

> [!note]- Technical notes and follow-up
> `moveToThread` has parent and ownership restrictions; QThread object usually lives in the creator thread. Worker-object pattern can help. Avoid direct cross-thread GUI access.

## 4. What is the Qt event loop?

**Spoken answer**

The event loop receives and dispatches events such as user input, timers and queued signals. If a long operation blocks it, the UI may stop responding. I move blocking work out of the GUI thread or split it into smaller operations.

> [!note]- Technical notes and follow-up
> Use timers, worker threads or a compatible async integration where appropriate. Avoid relying on `processEvents` as a general fix.

## 5. How do you expose backend data to QML?

**Spoken answer**

I expose a clear interface from the backend using Qt properties, signals and callable methods. QML can bind UI elements to those properties. For lists, a model can provide a structured interface.

> [!note]- Technical notes and follow-up
> Review Q_PROPERTY/Property, NOTIFY signals, slots and QAbstractListModel roles. Update models in their owning thread and notify changes correctly.

## 6. How would you design a monitoring dashboard?

**Spoken answer**

I separate data collection from presentation. I define a model for the data and update the UI at a controlled rate. This prevents heavy telemetry from blocking rendering or making the UI difficult to use.

> [!note]- Technical notes and follow-up
> Consider batching, bounded buffers, sampling and stale-data indications. Actual Sagittarius dashboard architecture and performance are unverified.

## Active recall

- [ ] What are Qt, PySide6 and QML?
- [ ] How do signals and slots work?
- [ ] What is thread affinity in Qt?
- [ ] What is the Qt event loop?
- [ ] How do you expose backend data to QML?
- [ ] How would you design a monitoring dashboard?

**Practice:** Explain one trade-off and give a real example from your work only if you can verify it.
