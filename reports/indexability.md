# Indexability Audit

- Site: `https://trowel.id`
- Date: 2026-12-10
- Near-duplicate cutoff: 0.75
- Scope: tracked `.html` files (repo is source of truth)

## Summary

| Metric | Count |
|---|---:|
| Pages | 5 |
| WORTHY | 3 |
| FIX-FIRST | 1 |
| NOT-INDEXABLE | 1 |
| Hard failures | 1 |

## Per-page

| URL | Score | Verdict | Failing checks |
|---|---:|---|---|
| `/` | 73 | NOT-INDEXABLE | canonical, sitemap, title, meta_description, structured_data |
| `/finishing-trowel/` | 82 | WORTHY | sitemap, title, meta_description, structured_data |
| `/floor-hardener/` | 82 | WORTHY | sitemap, title, meta_description, structured_data |
| `/kontak-kami/` | 78 | FIX-FIRST | sitemap, word_count, title, meta_description, structured_data |
| `/tentang-kami/` | 82 | WORTHY | sitemap, title, meta_description, structured_data |
