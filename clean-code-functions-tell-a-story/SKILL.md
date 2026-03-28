---
name: clean-code-functions-tell-a-story
description: Functions should do one thing. Test with two methods -- cannot divide into sections, cannot extract with a meaningful non-restatement name.
---

# Clean Code: Functions Should Do One Thing

## When to use this skill

Use when writing or reviewing functions. Apply whenever a function has multiple responsibilities, can be divided into labeled sections, or contains extractable logic with a meaningful non-restatement name.

## Core Principle

A function doing multiple things has multiple reasons to change, multiple reasons to break, multiple types of tests to write, and multiple ways to confuse the next developer who reads it. A function that does one thing has one reason to change, one focused test, one clear purpose -- it becomes a building block you can trust.

---

## Two Tests: Is My Function Doing One Thing?

### Test 1: The Sections Test

A function doing one thing cannot be divided into sections. If you can label chunks of your code with different names, each chunk is a separate responsibility.

### Test 2: The Extraction Test

A function is doing more than one thing if you can extract another function from it with a name that is not merely a restatement of its implementation.

---

## Anti-Pattern / Bad Examples

### Function with extractable logic

```js
async function uploadFile(file, userId) {
  const filePath =
    buildFilePath(file, userId);

  if (file.size > MAX_SINGLE_UPLOAD_SIZE) {
    const uploadId =
      await Storage.initMultipartUpload(filePath);
    await uploadAllParts(file, uploadId);
    await Storage.completeMultipartUpload(uploadId);
    return {
      path: filePath,
      method: 'multipart'
    };
  }

  await Storage.upload(filePath, file.buffer);
  return { path: filePath, method: 'single' };
}
```

**Problem:** These lines handle the low-level details of multi-part uploading. That's a separate concept we can extract and name meaningfully -- proving the function is doing more than one thing.

---

## Good Pattern / Good Examples

### After extracting the separate concept

```js
function uploadFile(file, userId) {
  const filePath = buildFilePath(file, userId);

  if (file.size > MAX_SINGLE_UPLOAD_SIZE) {
    return uploadFileInParts(file, filePath);
  }

  return uploadFileAsSinglePart(file, filePath);
}
```

**Benefit:** Now the function reads more clearly -- it makes a decision and delegates the details.

### Applying the Extraction Test: Can we extract further?

If we pull out the remaining logic, what would we call it?

```js
function uploadFile(file, userId) {
  const filePath = buildFilePath(file, userId);

  return uploadBasedOnSize(file, filePath);
}
```

`uploadBasedOnSize` -- that's just restating what the code already does. The extraction test fails. This function is now doing exactly one thing.

---

## Key Takeaways

- A function doing multiple things has multiple reasons to change, break, and confuse
- A function doing one thing has one reason to change, one focused test, one clear purpose
- **Sections Test:** If you can label chunks with different names, each is a separate responsibility
- **Extraction Test:** If you can extract a function with a meaningful non-restatement name, the original does too much
- When the only name you can give an extraction is a restatement of the implementation, the function is doing one thing
- A function that does one thing becomes a building block you can trust

## Source

Extracted from @s4.codes Instagram Reel on Clean Code principles (Functions Do One Thing), based on Robert C. Martin's "Clean Code" Chapter 3.
