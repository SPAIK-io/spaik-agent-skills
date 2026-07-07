---
name: folder-cleanup
description: Systematically clean up any folder — remove duplicates, categorize files, build a subfolder structure, and run a final verification. Use when asked to clean up, organize, or declutter a directory (downloads, desktop, project folders).
---

# Folder Cleanup

A systematic workflow to clean up any folder: delete, organize, structure. Replace `<TARGET_DIR>` with the folder you are cleaning.

## When to Use

- "Clean up my downloads"
- "Organize this folder"
- "Cleanup [folder]"
- "Declutter [folder]"

## Workflow

### Phase 0: Inventory

Map out the folder before asking anything:

```bash
# Overview: total items, size
ls -la <TARGET_DIR>/ | head -5
echo "Total files: $(ls -1 <TARGET_DIR>/ | wc -l)"
du -sh <TARGET_DIR>/

# Count file types
ls -1 <TARGET_DIR>/ | sed 's/.*\.//' | sort | uniq -c | sort -rn | head -20

# Recent and old files
ls -1t <TARGET_DIR>/ | grep -v '^\.' | head -60
ls -1t <TARGET_DIR>/ | grep -v '^\.' | tail -60

# Existing subfolders
ls -1d <TARGET_DIR>/*/  2>/dev/null
```

### Phase 1: Interview (MANDATORY)

Ask the user these questions **before** you start. Tailor the questions to what you found in Phase 0, and cite concrete examples from the inventory.

**Deleting:**
- Remove duplicates (older versions)? Name examples you found.
- Which file types can go? (screenshots, installers, extracted zips, old exports)
- Any specific categories that can go? (personal docs, temporary files)

**Organizing:**
- Is there an existing folder structure to keep or revise?
- Subfolders per category? Per client/project? Per date?
- Any naming conventions to follow?

**Wait for the answers before proceeding.**

### Phase 2: Delete

Delete per category, always with `rm -v` for transparency. Track progress with a checklist.

**Order:**
1. Duplicates (keep the newest version)
2. File types approved for deletion
3. Categories approved for deletion

**Rules:**
- Always use `rm -v` (verbose) so the user sees what disappears
- Delete per category in separate commands, never everything at once
- After each batch: briefly confirm what was removed
- **Never `rm -rf` on a folder without showing its contents first**

```bash
# Example: duplicates
cd <TARGET_DIR>
echo "=== DELETING: DUPLICATES ==="
rm -v "file (1).pdf"
rm -v "file - copy.docx"

# Example: file type
echo "=== DELETING: SCREENSHOTS ==="
rm -v Screenshot\ *.png

# Example: zips where the extracted folder already exists
echo "=== DELETING: REDUNDANT ZIPS ==="
rm -v archive.zip  # folder archive/ already exists
```

### Phase 3: Build the structure

Create the folder structure in one go with `mkdir -p`:

```bash
cd <TARGET_DIR>
mkdir -p Category_A/{Sub1,Sub2}
mkdir -p Category_B/{Sub1,Sub2}
echo "Folder structure created"
```

**Principles:**
- Use clear, descriptive names (no abbreviations)
- Number prefixes (01_, 02_) only when sort order matters
- Subfolders for > 5 related files
- Maximum 2 levels deep (folder/subfolder)

If there is an existing structure: move the contents into the new folders, then remove the empty old folders with `rmdir`.

### Phase 4: Sort

Move files into the right folders:

```bash
cd <TARGET_DIR>
echo "=== CATEGORY: Name ==="
mv "file1.pdf" Category_A/Sub1/
mv "file2.docx" Category_A/Sub2/
```

**Rules:**
- Sort per logical group (all files for project X in one batch)
- Use `echo` headers per group for readability
- After each batch, check whether loose files remain:

```bash
ls -1 <TARGET_DIR>/ | grep -v '^\.' | grep -v '^[A-Z0-9]'
```

### Phase 5: Final verification

Present a complete overview of the result:

```bash
cd <TARGET_DIR>
echo "=== FINAL STRUCTURE ==="
echo "Total size: $(du -sh . 2>/dev/null | cut -f1)"
echo ""
for d in */; do
  count=$(find "$d" -type f 2>/dev/null | wc -l)
  size=$(du -sh "$d" 2>/dev/null | cut -f1)
  echo "$d - $count files, $size"
  for sd in "$d"*/; do
    if [ -d "$sd" ]; then
      sc=$(find "$sd" -type f 2>/dev/null | wc -l)
      echo "   $sd - $sc files"
    fi
  done
  echo ""
done

# Verify: no loose files left in root
echo "Loose files in root: $(ls -1 | grep -v '^\.' | grep -v '^[0-9A-Z]' | wc -l)"
```

Present a summary to the user:
- What was deleted (per category + count)
- How much space was freed (before/after)
- The new structure as a table
- Confirmation: 0 loose files in root

## Anti-patterns

- **Never** delete files without explicit user approval
- **Never** `rm -rf` on a folder without showing its contents first
- **Never** do everything in one pass — work per category
- **Never** delete silently — always `rm -v`
- **Never** assume a file is unimportant — when in doubt, ask
