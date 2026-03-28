---
name: clean-code-extract-small-functions
description: Functions should be small -- ideally 5-10 lines. Extract logic into well-named helpers. Blocks inside if/else/while should be one line long.
---

# Clean Code: Extract Small Functions

## When to use this skill

Use when writing or refactoring functions. Apply whenever a function exceeds 10 lines, contains nested logic, or requires explanation to understand. If you need to explain what a function does, it's too long.

## Core Principle

The first rule of functions is that they should be small. The second rule? They should be smaller than that. Reading functions shouldn't feel like a mental workout. Blocks inside if, else, while, and so on should be one line long -- through a function call.

---

## Anti-Pattern / Bad Examples

### Long function with buried logic

```js
function uploadFile(file, userId) {
  const filePath =
    "uploads/" + userId + "/" + file.name;

  if (file.size > MAX_SINGLE_UPLOAD_SIZE) {
    const totalChunks =
      Math.ceil(file.size / CHUNK_SIZE);
    const uploadId =
      Storage.initMultipartUpload(filePath);

    for (let i = 0; i < totalChunks; i++) {
      const start = i * CHUNK_SIZE;
      const end =
        Math.min(start + CHUNK_SIZE, file.size);
      const chunk = file.buffer.slice(start, end);
      Storage.uploadPart(uploadId, i, chunk);
    }

    Storage.completeMultipartUpload(uploadId);
    return { path: filePath, method: "multipart" };
  } else {
    Storage.upload(filePath, file.buffer);
    return { path: filePath, method: "single" };
  }
}
```

**Problems:**
- Long functions bury your logic under layers of noise
- The more a function tries to do, the harder it is to see what's actually happening
- It uploads a file, splits into chunks if too large, uploads piece by piece, or uploads directly -- too many responsibilities

---

## Good Pattern / Good Examples

### Step 1: Wrap low-level details behind clear function names

Extract `buildFilePath` and `uploadAllParts`:

```js
function uploadFile(file, userId) {
  const filePath = buildFilePath(file, userId);

  if (file.size > MAX_SINGLE_UPLOAD_SIZE) {
    const uploadId =
      Storage.initMultipartUpload(filePath);
    uploadAllParts(file, uploadId);
    Storage.completeMultipartUpload(uploadId);
    return { path: filePath, method: "multipart" };
  } else {
    Storage.upload(filePath, file.buffer);
    return { path: filePath, method: "single" };
  }
}
```

### Step 2: Make blocks one line long through function calls

```js
function uploadFile(file, userId) {
  const filePath = buildFilePath(file, userId);

  if (file.size > MAX_SINGLE_UPLOAD_SIZE) {
    return uploadFileInParts(file, filePath);
  } else {
    return uploadFileAsSinglePart(file, filePath);
  }
}
```

**Benefits:**
- This achieves two things: your functions stay short and the extracted code gets a name that speaks for itself
- Your reader understands what the code does without getting bogged down in how it does it
- The function no longer demands effort -- it simply tells a story

---

## Key Takeaways

- The first rule of functions: they should be small. The second rule: they should be smaller than that
- Long functions bury logic under layers of noise
- Wrap low-level details behind clear function names
- Blocks inside if, else, while should be one line long -- through a function call
- Extracted code gets a name that speaks for itself
- Readers understand what the code does without getting bogged down in how it does it
- A good function simply tells a story

## Source

Extracted from @s4.codes Instagram Reel on Clean Code principles (Extract Small Functions), based on Robert C. Martin's "Clean Code" Chapter 3.
