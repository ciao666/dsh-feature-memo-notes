# Feature quick reference · 功能速查

English | [中文](README.zh.md)

A local-first feature-change quick reference for software engineers using DeepSeek Harness (DSH). Click **记忆 / Memo** below the composer, or **存为记忆 / Save as memo** in any sidebar session's `…` menu, and the AI turns that conversation into a shareable business summary. Organize entries by project, group and tags; check duplicates before saving; merge overlapping entries with AI; and keep old notes honest with status, review and a restorable trash.

![Feature quick reference: grouped entries, drag preview and AI merge draft](assets/preview.png)

![Feature quick reference panel with demo data: status strip, sticky tag bar, status badges, AI-tag markers and inline status actions](assets/screenshot-panel.png)

<sub>The panel image uses synthetic demo data to illustrate the real layout.</sub>

## Install

From npm (after release):

```sh
dsh plugin --profile web add dsh-feature-memo-notes
```

From GitHub:

```sh
dsh plugin --profile web add github:ciao666/dsh-feature-memo-notes
```

From a local checkout:

```sh
dsh plugin --profile web add file:C:/path/to/dsh-feature-memo-notes
```

Requires DSH `^0.3.0-rc.5 || ^0.4.0-rc.1` (tested on `0.3.0-rc.5` and `0.4.0-rc.1`). After installing, refresh the DSH page or restart DSH if the client plugin is not visible yet.

## 30-second tour

1. Open a conversation and click **记忆 / Memo** in the composer dock — or hover any session in the sidebar and click **存为记忆 / Save as memo** in its `…` menu. The AI summarizes that session and saves it with `quickref_save`.
2. Open **功能速查 / Feature quick reference** in the sidebar. Search, filter by status or tags, expand entries, and jump back to the original conversation.
3. Drag an entry by its six-dot handle onto a group to organize it, or onto another entry to discuss a merge with AI. Keyboard drag: focus the handle, press Enter/Space, choose with ↑/↓, confirm with Enter, cancel with Esc.

## What it does

### Capture and summarize

- **Two capture entry points**: **记忆 / Memo** below the composer captures the current session; **存为记忆 / Save as memo** in any session row's `…` menu captures that session directly (even without switching to it first) and opens the session once submitted. Both share the same summarization flow and call `quickref_save` to save name, project, key rules (up to three sentences by default), reason (one sentence), date and tags.
- **Duplicate check before saving**: `quickref_find_similar` scores overlapping names, projects and tags; the agent asks whether to merge or save separately before writing.
- **Editable summary preferences**: **规则设置 / Rules** lets you edit topic/rule preferences that are attached to the capture prompt. `quickref_set_preference` updates one topic or removes it with an empty rule.

### Organize and find

- **Structured panel**: browse, filter by project or date, sort, expand, edit and delete entries, and open the original conversation(s).
- **Sticky status strip**: **全部 / 待复核 / 生效 / 待验证 / 已失效 / 已归档** with live counts.
- **Tag filtering**: a counted tag bar (most used first, horizontally scrollable). Click a pill to include, click again to exclude (struck through), a third click clears it; with two or more included tags an **AND / OR** toggle appears. The search box matches names, projects, rules, reasons and tags.
- **Tag autocomplete**: the entry form suggests existing tags as you type, lists popular tags for one-click add, and completes on Enter.
- **Drag to organize**: hold the six-dot handle and drop onto a group header, inside a group, or onto the **未分组 / Ungrouped** area. Groups can be created, renamed, collapsed and deleted; deleting a group moves entries back to Ungrouped and never deletes them.
- **AI-assisted merge**: drop one entry onto another to ask the current session's AI to analyze both records and draft a merged result. Continue refining in chat; only after you confirm does the agent call `quickref_merge_entries`, which preserves both conversation links. The manual merge preview includes a line-level diff and rolls back on write failure.

### Lifecycle and trust

- **Lifecycle status**: every entry has a real `status` field — **Active / Pending / Expired / Archived** — shown as a badge and selectable in the edit form. Expand an entry to mark it in one click (Still valid / Pending / Expired / Archive). **Needs review** collects pending entries plus active/pending entries not confirmed by a person for over 90 days. Manual status changes stamp `verifiedAt`; AI-saved records stay unconfirmed until reviewed.
- **Trash with restore**: deleting moves an entry to **Trash** (`⋯ → 回收站 / Trash`). Restore one, permanently delete one, or empty the trash. Trashed entries are excluded from search, tag counts, duplicate checks, merges and backups.
- **Tag provenance**: each tag records its source — `ai` (shown as a dashed ✦ chip) or `manual` (legacy tags and bulk-added tags count as manual). Renaming or merging tags carries the source; a manual source always wins. AI saves only own their new tags, so hand-curated tags are protected.
- **Editable auto-tagging rules**: **规则设置 / Rules** has an enable switch, an editable rule text (up to 2000 characters) and **恢复默认规则 / Restore default rules**. Each section has **✦ 和 AI 讨论 / Discuss with AI** to negotiate changes in the current conversation; nothing is written until you confirm (`quickref_set_tag_rules` or Save in the panel). Both rule sets are included in JSON backups and affect only future entries.

### Manage, share and back up

- **Batch edit**: toggle **批量管理 / Batch edit** to show checkboxes; add or remove tags, move to a group, or set the status of selected entries. Multi-record writes roll back together on failure.
- **Tag management**: **管理标签 / Manage tags** lists every tag with its count; rename inline (renaming to an existing tag merges synonyms) or delete a tag from all entries (two-step confirm; entries are never deleted).
- **Share**: copy a single summary, all filtered entries as Markdown, or a short recent-overview digest (top five entries, one line each). Markdown includes each entry's status.
- **Visible screenshots**: attach local images (compressed and stored locally, up to 6 per entry) or `file://` image URLs in the edit form; thumbnails render directly on the card and open full-size on click. Agents can also call `quickref_attach_images` to add screenshots to an existing entry.
- **Back up**: export/import JSON backups including groups, entries, summary preferences and auto-tagging rules; duplicates are skipped on import.
- **First-run spotlight tour**: a four-step guided walkthrough on first open — tag filtering, one-click capture (Memo / Save as memo), drag & AI merge, and batch/backup/rules — replayable from **新手引导 / Guided tour**. Completion state is persisted in the local storage domain.

## Tools registered for the agent

`quickref_save`, `quickref_find_similar`, `quickref_list_tags`, `quickref_get_rules`, `quickref_set_preference`, `quickref_set_tag_rules`, `quickref_merge_entries`, `quickref_attach_images`.

## Privacy and limitations

- Entries, summary preferences (`@quickref/preferences`) and auto-tagging rules (`@quickref/tagRules`) live in the local DSH storage domain `quickref_88432619` (JSON on this machine).
- The plugin code makes no network requests, runs no shell commands, reads no workspace files and touches no credentials.
- It does not inject anything into the system prompt. AI capture (Memo or Save as memo), AI merge and rule discussions use the target session's model through DSH and consume a conversation turn.
- Uninstalling removes only the plugin UI and tools; saved entries remain in the storage domain and older record shapes are normalized on read.
- AI merge and rule discussions require an active conversation session; without one the panel falls back to a manual merge preview and manual rule editing.
- Editable rules only affect future captures/auto-tagging; existing tags are not rewritten. There is no bulk AI re-tagging action.
- JSON backups exclude Trash. Emptying Trash or permanently deleting an entry cannot be undone.

## Compatibility

Declares `engines.dsh: ^0.3.0-rc.5 || ^0.4.0-rc.1`; verified on DSH `0.3.0-rc.5` and `0.4.0-rc.1` (Windows desktop).

## License

MIT © 2026 田兴捷
