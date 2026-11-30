---
title: "Notes on Virtual Memory and Page Tables"
date: 2026-12-01
draft: true
---

This is a draft template post so you can preview how blog posts and code blocks look when running `npm run dev` (`hugo server -D`). Set `draft: false` when you're ready to publish a real post.

## Walking a 4-level page table

On x86-64, a 48-bit virtual address is split into four 9-bit indices plus a 12-bit page offset:

```c
static inline uint64_t pte_addr(uint64_t entry) {
    return entry & 0x000ffffffffff000ULL;
}
```

> Keep posts concise, concrete, and focused on what you actually built or measured.
