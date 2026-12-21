# When an AI video editor should refuse to undo a cut

I built SoftCut, a local MCP server that lets an AI agent assemble a rough cut in CapCut. I wanted to open the project afterward and keep editing the individual shots. That made Undo surprisingly tricky.

Suppose I let the agent trim an interview, then spend twenty minutes tightening the opening by hand. Restoring the backup from before the agent's edit would wipe out my work too.

There are a few reasonable ways to handle that. For example, [mynrd's CapCut MCP server](https://github.com/mynrd/capcut_mcp/blob/493163ebf8c05409b69675f3f7adf0a132251ac4/src/capcut_mcp/draft.py#L1620-L1649) saves a checkpoint when it detects outside edits and proceeds with the undo. I chose a stricter rule for SoftCut. Undo is available only while the project still matches the version SoftCut wrote.

## What a preview covers

SoftCut ties a preview to the project revision, the ordered list of shots and the source files' metadata. Before applying a cut, it takes a project lock and rebuilds the plan. Even swapping two shots invalidates the preview.

## Interrupting a write halfway through

A single cut can update several files. Replacing each file atomically still leaves a window where the timeline and its metadata disagree.

SoftCut saves a snapshot and marks the operation as pending before it starts replacing files. During recovery, it compares each file on disk with the original and proposed versions. If a file matches neither, recovery stops.

One regression test interrupts the write, changes a timeline file outside SoftCut, then runs recovery. The test passes when recovery refuses to proceed **and the newer file is still there, byte for byte**.

## Prior work

I drew on [taiducdangtran/capcut-mcp](https://github.com/taiducdangtran/capcut-mcp) and [drhema/mcp-cut](https://github.com/drhema/mcp-cut) for editing existing Mac drafts, [JmsLdrn/capcut-mcp](https://github.com/JmsLdrn/capcut-mcp) for lock checks and save validation, and [mynrd's format notes](https://github.com/mynrd/capcut_mcp/blob/493163ebf8c05409b69675f3f7adf0a132251ac4/docs/capcut-format.md) for how CapCut represents timeline copies and timing.
